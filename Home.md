What many test engineers call “flaky” tests, I call non-deterministic.  Any time that you can have the same code give you two different results given the same input, that is non-determinism at work.

Others call this “flakiness” and believe that if one just handles all possible failure scenarios, then tests will no longer sometimes pass, and sometimes fail.  This is incorrect.

The problem is that:
- Not all failures can be handled or retried
- Not all exception types can even be known
- Therefore, a test given the same starting data can pass, fail or skip

For example, if the test requires making a call to another service, and the service is temporarily down, a retry may not work, because it is unknown how long it will take for the system to be back online and giving the proper answer.  If one marks the test method as skipped rather than fail, then how do you account for this in the overall pass/fail of a suite?

Another example might be that due to many systems now only being eventually consistent, one could read a file or database without the most recent update being ready yet.  It may not yield an inconsistent answer, but also not the answer that one expects and thus fail an assertion.

The problem boils down to tests having methods which are not pure, and are not total.  What does that mean?

## Partial vs. Total functions
First, a reminder on the definition of a function (from a mathematical sense).  A function takes an argument of a type from the domain, and returns one (and only one) value from the type of the range.  In math speak, you might say $ f: \real → \real $ . In most programming languages, you might say something like a function that takes an int and returns a str.  A function can never map the same input data value to two or more possible output data values, though it is possible for two different input values, to map to the same output value.

A Total function is a well-behaved function.  There are no values from the input type that don’t have a valid output value.  But there are many partial functions in mathematics.  For example, dividing by 0.

For programming languages, the same thing happens whenever you declare a raises or throws in your method and you do not specify this exception type as a possible “return” value.  Exceptions seemed like a good idea, except, they really aren’t.  The problem is that they are just a little bit better than `goto` programming.

This Exception handling is problematic.  Firstly, it is not always clear that the exception type is a possible “return” type of a function.  Java tried to do this with checked exceptions, and while in principle it seemed like a good idea at the time, turned into a nightmare, with many programmers just returning Error types (which are runtime errors) instead of Exceptions.

And even if you wrap every single method that can throw an exception around a catch, is it possible to actually handle the exception? I can hear some say, “you just need to handle any function exceptions and it’s just as good”

Well, no, it’s not.  Because fundamentally, you may have captured an exception, there’s no way to guarantee you can handle it (eg, retries), and therefore it’s possible to still get two results for the same input.  In other words, given the exact same starting data, a test can either give you a pass, skip or fail even if you capture every single possible exception that can be thrown because it’s impossible to guarantee a way to handle the exception (see the Halting Problem or Kurt Godel’s Incompleteness Theorem if you do not believe me)

## Pure vs. Non-pure Functions

A pure function relies solely on the inputs to determine an output, and it can neither affect, nor be affected by the outside world.  It can there do no IO or rely on IO to do something within the body of the function.  For example, it can not:

- Read or write to a file
- Send or receive data from a socket (eg a database)
- Read or write to a pipe (including stdout/stdin/stderr)
- Get or set environment variables

All IO operations are inherently fallible and unreliable.  A file might have a file lock, incorrect permissions, be missing, or be corrupted.  Sending and receiving socket and pipe data is similarly problematic.  Environment variables are global and thus can be modified by other processes.

Therefore, pure functions can not do any kind of IO operation in their body.  They simply map or transform data from the input to a data type belonging to the output data type.

However, unless you are writing Haskell, Idris or Agda, you’re probably writing in a language that neither enforces, or even has a way to declare non-pure methods.

In effect, non-pure functions are a good source of partial functions because they often throw exceptions of some kind.  They are also possible to defy the rule that given the same input value, you could get two or more output values (eg, anything with a random generator like a UUID).

## The real problem
The real problem is that we are using the result of a single test to determine the pass/fail of a service.

Since any program doing IO is inherently fallible without a known way to handle errors, we need to account for the possibility that sometimes tests given the exact same starting state will yield different results.  Relying on a single execution will give an incorrect estimation.

This means that we need to do a statistical analysis, or possibly machine learning (which heavily relies on statistical analysis) to determine whether or not a test suite was actually good or not.

If you accept the fact that tests that do any kind of IO are not, and can be deterministic, then tests become probabilistic instead.  If you can not accept this statement as truth, then you are asserting that:

- It is always possible to handle IO error AND…
- Yield the same return value

But #1 is impossible, because there is no way to guarantee this.  It is in fact, an undecidable problem, and the same problem as the famous Halting Problem in computer science (which states that it is impossible for a programming running, to absolutely know with certainty that it will terminate, since any valid program can contain a loop or recursion which will never hit its terminating case).

There is no escaping the fact that in any non-pure, partial function, you can get different results. Catching errors is not the problem…handling them is.  Making the test skipped is not really a solution either, because it’s still a different output given the same input.

Once you accept as fact that non-pure partial functions are non-deterministic, you have to turn to probability and statistics to judge their worth.  As an analogy, take flipping a coin as a test, and the test is that you do this 100 times.  Do you expect every single run to yield 50 heads and 50 tails?  You should not.  Perhaps 55/45, or maybe even 60/40 is possible.  But what are the odds that you would see 30/70?  At what point do you start to worry that maybe you’ve got a loaded coin?

## The solution
We therefore need a way to calculate these odds and have some kind of threshold at which we determine the actual pass/fail result. By aggregating results as the sample space of test results, we will have a better grasp than relying on a single execution of a suite.

This methodology gives us several important benefits:

- We can see which methods are always passing
    - If they are, they should only be run in smoke suites
- See which methods always skip
    - Is it a test logic problem, or an unreliable dependency?
- See which methods fail sometimes
    - As above, is it a test problem, an unreliable dependency, or unreliable SUT?
- It gives us more historical insight over time (histogram)

In order to use statistical analysis, we first need to gather the data.  This methodology does have some important ramifications:

- The more samples, the more accurate the data
- This can get costly with some tests
- Ideally, we should capture all the state that the test is using