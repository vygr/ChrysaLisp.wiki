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
<pre>sudo apt-get install libsdl2-ttf-dev</pre>

This is documented in "README.md" or "docs/Intro.md"

***

# make platforms fails

You are running at the host OS prompt, not in the ChrysaLisp tui prompt.


***

# ./run.sh prints errors and won't stop

<pre>error: XDG_RUNTIME_DIR not set in the environment.
No protocol specified
error: XDG_RUNTIME_DIR not set in the environment.
No protocol specified
error: XDG_RUNTIME_DIR not set in the environment.
No protocol specified
error: XDG_RUNTIME_DIR not set in the environment.
No protocol specified
error: XDG_RUNTIME_DIR not set in the environment.
No protocol specified</pre>

* You are not running the host shell terminal as the same user as the graphical user interface
* Open another host terminal, in the same folder and run './stop.sh' (for linux)
* Switch to the user which owns the graphical user interface


***

# 'Operation not permitted' errors

<pre>$ ./run.sh 
cat: abi: No such file or directory
rm: cannot remove '/tmp//000-001': Operation not permitted
rm: cannot remove '/tmp//000-002': Operation not permitted
rm: cannot remove '/tmp//000-003': Operation not permitted
rm: cannot remove '/tmp//000-004': Operation not permitted
rm: cannot remove '/tmp//000-005': Operation not permitted
... </pre>

This is due to having run './run_tui.sh' as a different user and not cleaned up.
There are files in '/tmp/' owned by the other user.
<pre>sudo rm /tmp/???-???</pre>
(Be careful with this. The files are numbered sequentially '000-001' upwards)


***

# "No such file or directory" errors
<pre>$ ./run.sh 
cat: abi: No such file or directory
funcs.sh: line 54: ./obj/x86_64//Linux/main: No such file or directory
funcs.sh: line 54: ./obj/x86_64//Linux/main: No such file or directory
funcs.sh: line 54: ./obj/x86_64//Linux/main: No such file or directory
funcs.sh: line 54: ./obj/x86_64//Linux/main: No such file or directory</pre>

To be updated