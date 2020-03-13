### Solve the Actual Problem

Enumerate the takeaways from the problem description, expressed in your own words or shorthand, and double-check them with the interviewer before attempting the problem.

Be vigilant when something seems similar to something you've seen in the past. It is likely to differ in a subtle detail and, more importantly, have a vastly different solution; nonetheless, you will experience a strong tendency to relate it to the problem you've seen in the past and to gravitate toward a similar solution, which will lead to a dead end.

### Visualize the Problem
In an interview setting, we must be as efficient as possible. We don't have time within a 45-minute period to make mistakes we don't have to make. Work through the solution for the problem for representative cases -- visually. Usually, to arrive at the optimal solution for a problem, there is an insight -- a trick -- we must discover that is easy to spot visually and difficult to spot otherwise.

### The Role of the Naive Solution
Implementing the naive algorithm helps to understand the problem as well as the problem domain, which could help with coming up with the optimal solution. It also helps to have a working solution that can be inspected for areas to improve. For example, you can inspect the naive algorithm for where duplicate work is being done and then figure out how to eliminate it in a subsequent iteration of the solution.

But implement the naive solution in pseudocode since it'll be thrown out anyway.

### Pseudocode
Pseudocode is mostly written in prose, but it should contain the actual variables, function calls, branches, and loops. For the function calls, the arguments should be spelled out precisely. For loops, you don't have to spell out exactly how to increment the iteration variables, but the nesting of the loops and what the iteration variables are should be clear. Loop or branch conditions can be written in prose, which punts on having to get the boundary conditions right until you're ready to write actual code.

Pseudocode is useful when working on the recursive, loop, and branch structures without having to worry about little details. Often, these are the cruces of the problem, and once they've been figured out, the remainder of the solution simply fall into place. Pseudocode also gives an idea of what helper functions might be useful to implement.

High-level constructs, such as sliding windows, can just be invoked in prose as opposed to actually being implemented.