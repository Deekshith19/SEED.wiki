# Environment Setup

## Turning Off Countermeasures

### Address Space Randomization
![image](https://github.com/Deekshith19/SEED/assets/56424454/0e91c38f-bd6a-4fef-96cf-1cffeebe4a6b)

### Configuring /bin/sh
![image](https://github.com/Deekshith19/SEED/assets/56424454/172e809f-baea-4456-b257-6e2701efd4bb)


# Task 1

## The C version of Shellcode

![Screenshot from 2023-11-05 21-42-10](https://github.com/Deekshith19/SEED/assets/56424454/54867f27-81ef-40ce-a615-47c093e11a14)

![image](https://github.com/Deekshith19/SEED/assets/56424454/bad391e2-66d3-4a2c-81f5-77bd5d46bed0)
![image](https://github.com/Deekshith19/SEED/assets/56424454/a62ec398-c252-45d9-8f70-1e81a47df481)

## Task:Invoking the Shellcode

![image](https://github.com/Deekshith19/SEED/assets/56424454/1ef7874a-45ef-4885-880e-046746170c78)
![image](https://github.com/Deekshith19/SEED/assets/56424454/e2580b06-6e2d-477a-8b05-d9d000c87aa7)
64 bit version of shell code is loaded


# Task 2: Understanding Vulnerable Program
![image](https://github.com/Deekshith19/SEED/assets/56424454/a1730b69-c44c-4158-a168-a95012a5c538)
![image](https://github.com/Deekshith19/SEED/assets/56424454/b0a8f2a8-dc01-4760-b175-19ba9a28c40c)
![image](https://github.com/Deekshith19/SEED/assets/56424454/eda0f300-9a34-4d03-becb-3142a36b4d8e)
•	The program "stack.c" is compiled with stack protection disabled and made executable from the stack.
•	The program is executed, but it doesn't receive any input  and exits normally.
•	The program permissions are changed to be owned by root and set as Set-UID.
•	When the program is executed again, it still doesn't receive any input.
•	Can’t exploited the buffer overflow vulnerability in the program, so it currently doesn't perform any unauthorized actions.


# Task 3: Launching Attack on 32-bit Program

![image](https://github.com/Deekshith19/SEED/assets/56424454/fa30a2c9-7e17-402e-8d75-23ed7001ca52)
![image](https://github.com/Deekshith19/SEED/assets/56424454/2abc19ce-1250-451e-8759-4b8715fa9b86)
![image](https://github.com/Deekshith19/SEED/assets/56424454/13a031f7-a531-40bb-828c-2e88a2add9ac)
![image](https://github.com/Deekshith19/SEED/assets/56424454/035da848-fdb7-47fc-a483-43f529cf91ca)
First we have to find  out the difference b/w ebp and buffer using  the debugger .That value was 108 . this offset value we can the difference b/w the return address and the beginning of the buffer ie  108 +4 = 112 (that is where return address). The value of the return address Should help us to jump into nop region b/w the shellcode and the return address.so we fill that space with nops and we will be able to arrive at our shell code.so the return should be a value which is greater than ebp . 

•	The goal was to execute "stack-L1" with the "badfile" as input. 
•	The buffer overflow vulnerability in "stack-L1" is expected to overwrite the return address with the address of the shellcode in the "badfile." 
•	This should lead to the execution of the shellcode, giving you a root shell.
•	After running  "stack-L1" with the "badfile" as input, it appears that the exploit was successful.  gained root privileges, as indicated by the "id" command output


# Task4: Launching attack without knowing buffer size

New Python program exploit.py
![image](https://github.com/Deekshith19/SEED/assets/56424454/f37c22c6-5a65-4107-881e-b68b049cd363)
![image](https://github.com/Deekshith19/SEED/assets/56424454/30f1822e-89f8-4049-b95b-f7e979a88c81)


# Task 5

![![image](https://github.com/Deekshith19/SEED/assets/56424454/20d59a1b-cf86-44df-9d5d-bce6b63a8f05)

![image](https://github.com/Deekshith19/SEED/assets/56424454/4ed5fefa-5850-4746-b67a-200d9e615563)

some changes are made to exploit.py

![image](https://github.com/Deekshith19/SEED/assets/56424454/272fe126-130b-4c11-a2d1-99cd2de37e51)

Here I have put the start value as 100 and return address rbp

# Tasks 7: Defeating dash’s Countermeasure

Configuring dash shell

The dash shell in the Ubuntu OS drops privileges when it detects that the effective UID does not equal
to the real UID.
Linking to dash
![image](https://github.com/Deekshith19/SEED/assets/56424454/208ae9f1-91ec-4d15-9350-07855114654d)

Ran the shellcode a32.out with and without the setuid(0) systemcall
![image](https://github.com/Deekshith19/SEED/assets/56424454/0237dc22-ed5e-44f9-b6fc-9de61fc0113b)

Only the setuid version was able to get root acess.
Now repeating the level 1 attack using updated shellcode

![image](https://github.com/Deekshith19/SEED/assets/56424454/fe423759-31a5-4274-bcd3-25a1640845d5)

Repeating the level 1 steps, we can see that root shell access was gained
![image](https://github.com/Deekshith19/SEED/assets/56424454/1fdaf72e-d5fb-42a4-af4c-5ed2a6db09bd)

# Task 8: Defeating Address Randomization

On 32-bit Linux machines, stacks only have 19 bits of entropy, which means the stack base address
can have 2^19 = 524; 288 possibilities. This number is not that high and can be exhausted easily with
the brute-force approach.

First we set va_space to 2

![image](https://github.com/Deekshith19/SEED/assets/56424454/f40bdba0-966d-4ce8-b955-130446a033bf)

![image](https://github.com/Deekshith19/SEED/assets/56424454/6432dd17-f2aa-48c9-bbdd-d6bdb62ad8ad)

Now we run the bruteforce.sh, it runs repeatedly. After 1 minute and 4 seconds I finally succeeded to find the address and was able to get the root shell access
![image](https://github.com/Deekshith19/SEED/assets/56424454/e4904058-5206-4d86-a65d-36d984f8c9bd)



# Tasks 9: a) Experimenting with Other Countermeasures

In this task we will be running the program with the stack guard on.
Repeating level 1 task with stack guard off
![image](https://github.com/Deekshith19/SEED/assets/56424454/7efe2106-91f9-4e32-b810-9f49d3185d0f)

Now compiling the stack.c without the -fno-stack-protector flag and trying it again

![image](https://github.com/Deekshith19/SEED/assets/56424454/503ea536-d79b-4508-99ce-f23c31e64d15)

Since the stack guard protection was turned on, we got this error.

# Task 9.b: Turn on the Non-executable Stack Protection

After removing the ‘ -z execstack ’ command from the make file, the make was ran again and a32.out
and a64.out was generated.

![image](https://github.com/Deekshith19/SEED/assets/56424454/599d118a-797d-4ecd-8c55-bc1d12e49867)

The -z execstack option is often used when testing buffer overflow exploits, especially if you need to
execute shellcode on the stack