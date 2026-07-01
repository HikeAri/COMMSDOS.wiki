Essential Module 1
# System path and password data reader

When you first set up your COMMSDOS, the file `commsdos-dirpath-install` helps you create the 3 necessary files for COMMSDOS to operate as intended. The 3 files mentioned include: `syspath` contains the COMMSDOS directory, `raw-syspath` contains the same thing as before but this one replaces the forward slash with backslash, and `pw-store` stores your login password which you can edit anytime you want.<br>
Below is the full code:

```
sys_lock = True
os.system('cls')
while sys_lock == True:
    try:
        with open('bootpath', 'r') as bootfilesdir:
            bootpath = bootfilesdir.read()
            bootfilesdir.close()
        with open(f'{bootpath}/syspath', 'r') as pathfile:
            syspath = pathfile.read()
            pathfile.close()
        with open(f'{bootpath}/raw-syspath', 'r') as rwpathfile:
            raw_syspath = rwpathfile.read()
            rwpathfile.close()
        with open(f'{bootpath}/pw-store', 'r') as pwfile:
            pw_store = pwfile.read()
            pwfile.close()
        sys_lock = False
    except:
        print("FATAL ERROR: [F402] Necessary files are absent in the drive. Please contact system administrators immediately.")
        input("Press ENTER to initiate system restart.")
```
Initially, the system locks you from giving any command prompts by creating a variable `sys_lock` and setting it to the value `True`. Then, the terminal will clear all the text from the BIOS startup sequence.<br><br>

The file data reader is put in a while loop; when the condition of `sys_lock` is still set to `True`, it will continue looping until the condition is changed. When one or more of the 3 files are missing, the system will go to the `except` block and go into a lockdown mode.

```
    except:
        print("FATAL ERROR: [F402] Necessary files are absent in the drive. Please contact system administrators immediately.")
        input("Press ENTER to initiate system restart.")
```
The lockdown mode makes the system print-looping the "FATAL ERROR: [402]" text, and users are given the initiative to fix/retrieve the 3 files before restarting the system. When all the 3 files are available and in their normal state, the system will continue to boot normally after pressing 'Enter'.<br><br>

```
    try:
        with open('bootpath', 'r') as bootfilesdir:
            bootpath = bootfilesdir.read()
            bootfilesdir.close()
```
The `bootpath` file which was configured during the dirpath-install phase, contains the directory path of the 3 files. The system will read and store the path into a variable for the other file reader code blocks to recognise the path of the 3 files.

```
        with open(f'{bootpath}/syspath', 'r') as pathfile:
            syspath = pathfile.read()
            pathfile.close()
        with open(f'{bootpath}/raw-syspath', 'r') as rwpathfile:
            raw_syspath = rwpathfile.read()
            rwpathfile.close()
        with open(f'{bootpath}/pw-store', 'r') as pwfile:
            pw_store = pwfile.read()
            pwfile.close()
        sys_lock = False
```
As you can see above, the `bootpath` variable stored earlier is used in `f'{bootpath}/...'`. All the data from `syspath`, `raw-syspath`, and `pw-store` is stored in their respective variables.<br><br>
After all the processes are done, the value of `sys_lock` will be set to `False`, allowing the OS to boot normally, and users can now input their password.


<br><br><br>
Essential Module 2
# Variables that store unmodifiable files/dirs

These variables serve to protect important system files and directories that cannot be edited or deleted. They can be found in the code (code line refers to the `sysbat.py` file):

` sysdir = ["floppy_disks", "dos_storage_dir", "ct_signalcatch", "act_ipfetch", "catalyst_pcie", "encmsg_temp"] ` - line 42 <br>
` sysdata = ["dosinfo_model", "dosinfo_user", "ota_size.txt", "ota_sv.txt", "sysver", "sysbat.py", "test.py", "userdir_par", "enctempfile"] ` - line 43 <br>

You can find these being used inside the system command modules for `rmdir`, `rmf` and `renf`. Below are the sample lines from the modules:<br><br>
for the `rmdir` system command:
```
if dirname in sysdir:
    print(">Cannot delete system directories.")
```

for the `renf` system command:
```
if oldfname in sysdata:
    print(">Cannot rename system files.")
```

<br><br><br>
Essential Module 3
# System shutdown

Before shutting down the system, COMMSDOS needs to make sure that all modules are stopped so that the system loop will break. Below is the module that does exactly what was mentioned earlier:
```
def sys_shutdown():
    global sys_pass
    global sys_on
    global breakall
    sys_pass = False
    sys_on = False
    breakall = True
```

As for the command to shut down the system, you can do it either in the login sequence where you input your password or in the main command prompt. To initiate system shutdown, users must input `term:uintfc.tmx --std`.
```
elif cmdsplit[0] == "term:uintfc.tmx" and cmdsplit[1] == "--std":
    sys_load(4, "Terminating all processes... ")
    print(">Shutting down COMMSDOS...")
    time.sleep(2)
    clear_terminal()
    sys_shutdown()
    break
```
The `sys_load` line prints out a fake spinner for 4 seconds, then the system prints out a message followed by the initiation of the `sys_shutdown()` module.


<br><br><br>
Essential Module 4
# Windows CMD terminal input & output

Aa