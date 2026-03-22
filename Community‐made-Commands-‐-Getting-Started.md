> . . . <br> _Under the MCHJ COMMS Act VIII Part 1, states: Do not distribute this system anywhere else as it is a private property to the Marshall military and government._

According to the lore, this OS is supposed to be private and non-open source. But hey, for the sake of allowing contributions to be made, let's just ignore that message and pretend nothing will happen, alright? Okay!<br>

# Getting Started

COMMSDOS is open to all users to add their own commands, enabling a broader command library so that the OS doesn't feel too bland. You can add things like a built-in text editor, minigames, or even a command to play Bad Apple. To get started, you need to write the script inside `extras.py`:

### The structure

```
import os
import sys
import subprocess
import time
import datetime
import multiprocessing
from playsound3 import playsound
from random import randint
from tabulate import tabulate
from os import walk
```
These imports were taken from the original `sysbat.py` file; these are not really necessary, but they could help you in some cases. Feel free to import any other packages.<br><br>

```
# System modules
def sys_load(d, s):
    spinner_chars = ['/', '-', '\\', '|']
    start_time = time.time()
    i = 0
    while time.time() - start_time < d:
        sys.stdout.write('\r>' + s + spinner_chars[i % len(spinner_chars)] + ' ')
        sys.stdout.flush()
        time.sleep(0.1)
        i += 1
    sys.stdout.write("\n")
    sys.stdout.flush()

def terminalinp(command):
    global termsuccess
    try:
        result = subprocess.run(
            command, 
            capture_output=True, 
            text=True, 
            shell=True,
            check=True
        )
        termsuccess = True
        return result.stdout
    except subprocess.CalledProcessError as e:
        print(f">{e.stderr}")
        termsuccess = False
```
The module `sys_load` prints an animated fake loading speeder to give some kind of feedback to the user. It take 2 arguments: 'd' is the load time, and 's' is the message that you want to display, like "Applying module updates...".<br><br>

### Writing the command script

Starting at line 127 (after the koi module), you can write your script there. You can remove the koi module (from line 42 to 126) if you'd like, or make some improvements to it. Even so, the koi module itself is in an unfinished state, so please give me some time twt.<br>

After you've finished writing your module's script, add its call command in `cmdaddons` and leave a new line after it. You can open the file in Notepad or any IDE's.<br><br>

### Adding the command inside the main OS file

```
elif cmdsplit[0] in cmdaddons:
    #addpoint
```
After line 1510 (one that contains the code shown above) in `sysbat.py` or line 1450 in `test.py`, you can now integrate the call command by typing this first:
```
if cmdsplit[0] == <call-command>:
```
Then add `extras.` before typing your module name, eg: `extras.mymodule()`<br>

Aaand you're all set! Make sure to test it out first if you plan to publish it.