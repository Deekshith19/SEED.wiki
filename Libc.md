# 2. Environment Setup

##2.2 Turning OFF Counter Measures 

### Disabling Address Space Randomization
![image](https://github.com/Deekshith19/SEED/assets/56424454/f3b4c555-684b-42af-9fd4-7f4ff381828b)

### Configuring /bin/sh 
![image](https://github.com/Deekshith19/SEED/assets/56424454/d2774944-2d53-40c2-9e22-023fd7cfc5b8)

## 2.3 Compiling the Program
![image](https://github.com/Deekshith19/SEED/assets/56424454/50982132-8b80-484b-82a1-90978dd8d9fb)


# 3.Lab Tasks

##3.1 Finding out the Addresses of libc Functions
![image](https://github.com/Deekshith19/SEED/assets/56424454/8993b6b3-f1aa-45e8-9666-5fb82e7349a2)


## 3.2 Putting the Shell String in the Memory

Creating a new environment variable called MYSHELL and exporting /bin/sh in it.
![image](https://github.com/Deekshith19/SEED/assets/56424454/f5338ee7-715d-432a-9389-cae01d2335a2)

C program called prtenv.c get the address of the MYSHELL variable to pass it as an argument to system().
![image](https://github.com/Deekshith19/SEED/assets/56424454/39976c41-4c8d-4fb7-83c1-8f57fc8395d8)
![image](https://github.com/Deekshith19/SEED/assets/56424454/8c624eb1-d86d-44fc-91a9-72afea60def3)
![image](https://github.com/Deekshith19/SEED/assets/56424454/d0fcd86d-dc60-4d9f-9407-3cc90165c2ab)


## 3.3 Launching the Attack
Compiled and created new debuggable binary file called retlib_dbg for gdb debugging
![image](https://github.com/Deekshith19/SEED/assets/56424454/87ad5e8b-d21c-4f35-8f3f-41abe583b944)
![image](https://github.com/Deekshith19/SEED/assets/56424454/905e7db3-bd40-44cc-8262-bd2f9ff9d8b2)

Now we got the position of EBP frame pointer;24, now add that to exploit.py

The address of the system() = 0xf7e12420

The address of the exit() = 0xf7e04f80

The address of the /bin/sh = 0xffffd44f
![image](https://github.com/Deekshith19/SEED/assets/56424454/7a7b8e1b-35cb-47cd-b50a-a811b097b83f)

![image](https://github.com/Deekshith19/SEED/assets/56424454/a4a889e8-becf-48af-a3f3-410bc20accfb)

After launching the attack, we got the root shell.

### Attack variation 1: Is the exit() function really necessary? Please try your attack without including
the address of this function in badfile. Run your attack again, report and explain your observations.

Here I commented exit.
![image](https://github.com/Deekshith19/SEED/assets/56424454/6b8848c6-cd3a-4a61-b070-b466ce2d0386)

![image](https://github.com/Deekshith19/SEED/assets/56424454/46904624-6274-411a-a256-c277b6a1ec42)
But after executing the program, we got a segmentatin faulut error because because the return address of the next program was not available. However since the program is exiting , the exit address is not necessary..

(After this operation, the exit ad/dress is uncommented.)


### Attack variation 2: After your attack is successful, change the file name of retlib to a different name,making sure that the length of the new file name is different. For example, you can change it to
newretlib. Repeat the attack (without changing the content of badfile). Will your attack succeed or
not? If it does not succeed, explain why.

![image](https://github.com/Deekshith19/SEED/assets/56424454/b9de1d45-3f54-4dd0-82f0-70f534db0438)

When the length of the program name is changed, the offsets for the ‘/bin/sh’ calculated and
constructed in the badfile gets changed. Hence when the program tries to move to a particular
instruction it shows command not found.
