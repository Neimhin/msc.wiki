Lecturer: Ciaran McGoldrick

[[Assignment 1|Scalable Computing: Assignment 1]]

**Amdahl's Law**: If something is not perfectly parallel, then in the limit the serial component will become the limiting factor. $\frac{1}{(1-p) + p / s}$

**Gustafson's Law**: [wikipedia](https://en.wikipedia.org/wiki/Gustafson%27s_law#Derivation)

**IPC**: Instructions per cycle, may be more than the CPU's cycles per second.

**Dennard Scaling**: Power use of chips roughly in proportion with the area.

# Project 1
I have generated 100 captchas, trained a new model, and classified using that model, (it was clearly too little training because it always predicted the same 5 characters).
I had to edit the ImageSequence class because it was giving errors during training. The problem was that it would exhaust all the files and then fail to find a new one. I decided to replenish all the files after each iteration, so not all files will be used in an epoch, but there most of them will.