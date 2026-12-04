Q1:
CMake is software that basically reads files and makes build files, which another program uses to run the compiler. Running a compiler needs a long and complicated command, and CMake expedites the process, but it doesn't actually compile anything.
Q2:
git add selects files that go into the staging area. git commit saves the changes locally and allows you to give them a message which describes them. git push just uploads the changes to whatever branch you're on.
Q3:
What happened was that 2 branches changed the same lines in the src/game.cpp file, one adding the limited number of attempts and one adding the hints. Git couldn't choose, so they had to be combined to actually be shipped. I fixed it by repositioning, removing or rewriting some lines of code, such as removing the "Try again!" message. I put the attempt check before the hint because I put the attempt check before the hint because on the fifth wrong guess there are no turns left, so the game should say you lose and stop instead of giving a hint you can't use. Then I just finished the merge.
Q4:
I encountered an error with the game.h file that I got stuck on for some time. The main.cpp file includes all the contents of game.h with the command #include "game.h", but game.h is in a different folder than main.cpp, so the compiler can't find it unless you tell it to look in that location. So I added a line that told the compiler to search the include folder for the file.
