# Lab 02 - Answers

## Part 1

My prediction:
The second cast will fail at run time because
the grade is an Integer, not a String.

What happened:
The original code throws a ClassCastException.
After using generics, the compiler catches
the mistake before running the program.

## Part 3

The compiler cannot find the compareTo method
because T can be any type. Adding Comparable
allows the items to be compared.

## Part 4

My prediction:
I think List<Integer> cannot be passed to
a method that accepts List<Number>.

After the experiment:
Java does not allow it because adding a Double
to a list of Integers would be unsafe.
Using List<? extends Number> solves this problem.
We can read the numbers but cannot add 3.14.