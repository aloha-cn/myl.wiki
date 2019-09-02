Welcome to the myl wiki!

This is a very simple compiler homework. It uses yacc for grammar analysis but I didn't use lex. It's released with GPL v3 license. Have Fun!!!

# How to build and run

You need having gcc, g++ installed. And you need bison 3.0+ installed. Bison 2.0 won't work.

Go to the directory and run 'make':

$ **make**<br>
gcc -c -o src/main.o -O2 -Wall -I./src src/main.c<br>
gcc -c -o src/isl.o -O2 -Wall -I./src src/isl.c<br>
gcc -c -o src/element.o -O2 -Wall -I./src src/element.c<br>
gcc -c -o src/fileio.o -O2 -Wall -I./src src/fileio.c<br>
gcc -c -o src/stackitem.o -O2 -Wall -I./src src/stackitem.c<br>
g++ -c -o src/funcdefs.o -O2 -Wall -I./src src/funcdefs.cpp<br>
g++ -c -o src/vmachine.o -O2 -Wall -I./src src/vmachine.cpp<br>
yacc -o y.tab.cpp src/gram.y<br>
src/gram.y: warning: 3 shift/reduce conflicts [-Wconflicts-sr]<br>
mv y.tab.cpp src<br>
g++ -c -o src/y.tab.o -O2 -Wall -I./src src/y.tab.cpp<br>
g++  -o isl ./src/main.o ./src/isl.o ./src/element.o ./src/fileio.o ./src/stackitem.o ./src/funcdefs.o ./src/vmachine.o ./src/y.tab.o <br>


Then you can run the program:

$ **./isl examples/in.isl** <br>
a=-1.000000<br>
a=1.000000<br>
b=3445.056396<br>
c=-536870912<br>
d=18<br>
<br>
Primes less than 100:<br>
2<br>
3<br>
5<br>
7<br>
11<br>
13<br>
17<br>
19<br>
23<br>
29<br>
31<br>
37<br>
41<br>
43<br>
47<br>
53<br>
59<br>
61<br>
67<br>
71<br>
73<br>
79<br>
83<br>
89<br>
97<br>
<br>
while loop:<br>
hello<br>
hello<br>
hello<br>
<br>
do/while loop:<br>
i=65536<br>
<br>
switch/case:<br>
Case 3<br>
<br>
string test:<br>
bbbaaaccc<br>
