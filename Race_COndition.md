# 2.Environment Setup

## 2.1 Turning Off Countermeasures

![image](https://github.com/Deekshith19/SEED/assets/56424454/fdfb8ac8-fd64-47a3-a923-58e0108026ce)

#  3 Task 1: Choosing Our Target

Adding  'test:U6aMy0wojraho:0:0:test:/root:/bin/bash' in '/etc/passwd' file as superuser for password less entry to user test as root.

![image](https://github.com/Deekshith19/SEED/assets/56424454/feeec8f5-6b12-4d59-bcbe-f58ecc5588f2)

# 4 Task 2: Launching the Race Condition Attack

## 4.1 Task 2.A: Simulating a Slow Machine

Adding sleep(10) between access and fopen() and then compiled it and Setuid.

![image](https://github.com/Deekshith19/SEED/assets/56424454/c7137295-39af-4fbd-bdb8-4066ac9cbb2c)
![image](https://github.com/Deekshith19/SEED/assets/56424454/b1f470cf-eccc-41ec-913d-44d14d5b47af)

Creating a user owned sample file 'samplefile' and making a link to /tmp/XYZ

![image](https://github.com/Deekshith19/SEED/assets/56424454/e0eec8d5-1b17-42fe-bf5d-5f308d99bd23)

Executing the vulnerable program

![image](https://github.com/Deekshith19/SEED/assets/56424454/6cc7e6c4-0d05-4d6a-87c4-387fb857416d)

When executing, we link /etc/passwd to /tmp/etc

![image](https://github.com/Deekshith19/SEED/assets/56424454/348d1293-41a6-4b22-b496-fbf8cf2ecb81)

After the execution the user 'test' will be added to /etc/passwd wit root privileges

![image](https://github.com/Deekshith19/SEED/assets/56424454/2feb4dd3-0fd0-4979-ac90-eefefc716dd3)


## 4.2 Task 2.B: The Real Attack

Changing the value in target.sh to test user value.

![image](https://github.com/Deekshith19/SEED/assets/56424454/eaec53a3-da67-4908-9494-26f4dedfd568)

Defining the program attack_race.c

![image](https://github.com/Deekshith19/SEED/assets/56424454/0d8a1c09-2125-4343-9279-b97235af551a)

The attack_race.c is compiled to attack and sleep(10) is removed from vulp.c and it is compiled and setuid

Linking 
![image](https://github.com/Deekshith19/SEED/assets/56424454/0377cfe9-375b-464a-9e67-86deec3b14ef)

Simultaneously running target_process.sh and attack.c
![image](https://github.com/Deekshith19/SEED/assets/56424454/267d0ac9-3c98-4d8d-985e-ca9ca187f16a)
![image](https://github.com/Deekshith19/SEED/assets/56424454/6745ac25-5d8e-4ea6-ac45-3bb120c582fa)

But No permission is keep showing in the terminal when target

It is because /tmp/XYZ is automatically turned to root owned when target_process.sh is runned.
![image](https://github.com/Deekshith19/SEED/assets/56424454/5fbcb987-2cd1-435b-9033-0e2bd2b07051)

## 4.3 Task 2.C: An Improved Attack Method

Defining new_attack.c

![image](https://github.com/Deekshith19/SEED/assets/56424454/2ea06e18-3a1f-423b-bade-a7786915dda0)
 
Compiled this program

When the target_process.sh and new_attack got ran at a time , then we get the output the passwd file has been changed.

![image](https://github.com/Deekshith19/SEED/assets/56424454/d8e8ea6a-1c06-4917-9ac8-4206021f980c)
![image](https://github.com/Deekshith19/SEED/assets/56424454/8b103684-923e-4e09-afb6-cd72a1ba2053)


Now the user test is added to /etc/passwd

![image](https://github.com/Deekshith19/SEED/assets/56424454/b7cff092-fdda-46ac-b89b-b0d9d79703bb)

 
# 5 Task 3: Countermeasures

## 5.1Task 3.A: Applying the Principle of Least Privilege

new_vulp.c
![image](https://github.com/Deekshith19/SEED/assets/56424454/81d36f8e-9136-40b7-9701-395947c74b1d)


Compiled new_vulp.c and tried to run traget_pocess.sh along with attack

![image](https://github.com/Deekshith19/SEED/assets/56424454/e9a42396-00e0-4186-b4b9-c05b56db5298)

![image](https://github.com/Deekshith19/SEED/assets/56424454/ee4be684-312a-4267-88c3-595d2d7d53e8)
![image](https://github.com/Deekshith19/SEED/assets/56424454/45705793-5eee-428c-81a2-156aec5b9fec)

Since now the access, fopen and fwrite system calls do not have permission to write to root owned /etc/passwd file, the attack failed showing the No Permission message.

## 5.2 Task 3.B: Using Ubuntu’s Built-in Scheme

Enabled ubuntu’s built in protection mechanism
“sudo sysctl -w fs.protected_symlinks=1”

![image](https://github.com/Deekshith19/SEED/assets/56424454/400794b0-0e89-47f3-902f-eccf38abb4f2)

Launched the attack agaim

![image](https://github.com/Deekshith19/SEED/assets/56424454/66bc8369-be46-4690-b987-4ee0e23d6cfd)

Symbolic Link Protection only allows fopen system call, when the owner of the Symbolic Link match for
either the follower or the directory owner



