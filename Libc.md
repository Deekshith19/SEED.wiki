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
![image](https://github.com/Deekshith19/SEED/assets/56424454/854247f8-0c12-4479-ae63-707cd59b380c)

## 3.3 Launching the Attack
Compiled and created new debuggable binary file called retlib_dbg for gdb debugging
![image](https://github.com/Deekshith19/SEED/assets/56424454/87ad5e8b-d21c-4f35-8f3f-41abe583b944)
![image](https://github.com/Deekshith19/SEED/assets/56424454/905e7db3-bd40-44cc-8262-bd2f9ff9d8b2)

Now we got the position of EBP frame pointer;24, now add that to exploit.py

The address of the system() = 0xf7e12420

The address of the exit() = 0xf7e04f80

The address of the /bin/sh = 0xfffd3fb

![image](https://github.com/Deekshith19/SEED/assets/56424454/6132c1e6-5eea-4f1b-aa1f-c0599ae5dee5)





