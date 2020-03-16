### Prioritization
On choosing practice problems
* Xiaohan Zeng: "Go for the hard ones. After those all the rest become easy." [Source](https://medium.com/@XiaohanZeng/i-interviewed-at-five-top-companies-in-silicon-valley-in-five-days-and-luckily-got-five-job-offers-25178cf74e0f)

### Solve the Actual Problem

Enumerate the takeaways from the problem description, expressed in your own words or shorthand, and double-check them with the interviewer before attempting the problem.

Be vigilant when something seems similar to something you've seen in the past. It is likely to differ in a subtle detail and, more importantly, have a vastly different solution; nonetheless, you will experience a strong tendency to relate it to the problem you've seen in the past and to gravitate toward a similar solution, which will lead to a dead end.

### Visualize the Problem
In an interview setting, we must be as efficient as possible. We don't have time within a 45-minute period to make mistakes we don't have to make. Work through the solution for the problem for representative cases -- visually. Usually, to arrive at the optimal solution for a problem, there is an insight -- a trick -- we must discover that is easy to spot visually but difficult to spot otherwise.

### The Role of the Naive Solution
Implementing the naive algorithm helps to understand the problem as well as the problem domain, which could help with coming up with the optimal solution. It also helps to have a working solution that can be inspected for areas that can be improved. For example, you can inspect the naive algorithm for where duplicate work is being done and then figure out how to eliminate it in a subsequent iteration of the solution.

Implement the naive solution in pseudocode since it'll be thrown out anyway.

### Pseudocode
Pseudocode is mostly written in prose, but it should contain the actual variables, function calls, branches, and loops. For the function calls, the arguments should be spelled out precisely. For loops, you don't have to spell out exactly how to increment the iteration variables, but the nesting of the loops and what the iteration variables are should be clear. Loop or branch conditions can be written in prose, which avoids having to get the boundary conditions right until you're ready to write actual code.

Pseudocode can be used to work out the high-level structure of the solution, which includes the recursive, loop, and branch structures, while sidestepping the friction of working out low-level implementation details, which often simply fall into place anyway once the high-level structure has been figured out. Pseudocode also gives an idea of what helper functions would be, well, helpful to have.

High-level constructs, such as sliding windows, can just be invoked in prose without actually being implemented.

### Courage
When all you have is a half-baked idea, take a leap of faith and pursue it until it works out or fails. If it fails, do it again. It takes courage to solve problems.

Richard Hamming on Claude Shannon:

> One of the characteristics of successful scientists is having courage. Once you get your courage up and believe that you can do important problems, then you can. If you think you can't, almost surely you are not going to. Courage is one of the things that Shannon had supremely. You have only to think of his major theorem. He wants to create a method of coding, but he doesn't know what to do so he makes a random code. Then he is stuck. And then he asks the impossible question, ``What would the average random code do?'' He then proves that the average code is arbitrarily good, and that therefore there must be at least one good code. Who but a man of infinite courage could have dared to think those thoughts? That is the characteristic of great scientists; they have courage. They will go forward under incredible circumstances; they think and continue to think.

Paul Graham in [How to Be An Expert in a Changing World](http://www.paulgraham.com/ecw.html):
> The way to come up with new ideas is not to try explicitly to, but to try to solve problems and simply not discount weird hunches you have in the process.