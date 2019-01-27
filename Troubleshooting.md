# 'make' error SDL.h not found

If running "make" in the root gives the following error ...
<pre><font color="#729FCF"><b>~/ChrysaLisp</b></font>$ make
echo x86_64 &gt; arch
echo Linux &gt; platform
unzip -nq snapshot.zip
cc -c -nostdlib -fno-exceptions \
			-I/usr/include/SDL2/ \
			-o obj/Linux/x86_64/main.o main.c
<b>main.c:8:10:</b> <font color="#EF2929"><b>fatal error: </b></font>SDL_ttf.h: No such file or directory
 #include <font color="#EF2929"><b>&lt;SDL_ttf.h&gt;</b></font>
          <font color="#EF2929"><b>^~~~~~~~~~~</b></font>
compilation terminated.
Makefile:23: recipe for target &apos;obj/Linux/x86_64/main.o&apos; failed
make: *** [obj/Linux/x86_64/main.o] Error 1
</pre>

Then this dependency needs to be installed
<pre>sudo apt-get install libsdl2-ttf-dev</dev>

This is documented in 'README.md"