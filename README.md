# inet3101module6

Problem Statement
This assignment had two parts using GNU coreutils source code. For ls.c, I had to make ls default to long format output (so it behaves like ls -l even when you don’t type -l). For whoami.c, I had to change the output so it prints You are: <username> instead of only the username.

2. Describe the Solution
  At first, I accidentally started with the wrong ls.c/whoami.c file (I was looking at the GitHub/master version instead of the coreutils 9.7 source that the build script downloads). After I realized that, I switched to the correct files inside build/coreutils-9.7/src/.
  For ls.c, I updated the default format selection so when no format option is given, it sets the format to long_format. That makes plain ls print permissions, owner/group, size, date, and the filename automatically. For whoami.c, I replaced the line that printed just the username with a printf that prints You are: and then the username.

3. Pros and Cons
  Pros: The changes were small and easy to track, and the output matches exactly what the assignment asked for.
  Cons: Since this is coreutils, you have to rebuild the binaries after editing, and the first build on Mac can take a while depending on what tools are installed.


