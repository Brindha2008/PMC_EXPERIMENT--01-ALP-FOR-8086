# EXPERIMENT--01-ALP-FOR-8086
## Name : BRINDHA A R
## Roll no : 212225040050
## Date of experiment : 1/12/2026





## Aim: To Write and execute ALP on fundamental arithmetic and logical operations
## Components required: 8086  emulator 
## Theory 
Running The Emulator (emu8086) Intro 8086 Microprocessor Emulator, also known as EMU8086, is an emulator of the program 8086 microprocessor. It is developed with a built-in 8086 assembler. This application is able to run programs on both PC desktops and laptops. This tool is primarily designed to copy or emulate hardware. These include the memory of a program, CPU, RAM, input and output devices, and even the display screen. There are instructions to follow when using this emulator. It can be executed into one of the two ways: backward or forward. There are also examples of assembly source code included. With this, it allows the programming of assembly language, reverse engineering, hardware architecture, and creating miniature operating system (OS). The user interface of 8086 Microprocessor Emulator is simple and easy to manage. There are five major buttons with icons and titles included. These are “Load”, “Reload”, “Step Back”, “Single Step”, and “Run”. Above those buttons is the menu that includes “File”, “View”, “Virtual Devices”, “Virtual Drive”, and “Help”. Below the buttons is a series of choices that are usually in numbers and codes. At the leftmost part is an area called “Registers” with an indication of either “H” or “L”. The other side is divided into two, which enables users to manually reset, debug, flag, etc. What is 8086 emulator emu8086 is an emulator of Intel 8086 (AMD compatible) microprocessor with integrated 8086 assembler and tutorials for beginners. Emulator runs programs like the real microprocessor in step-by-step mode. it shows registers, memory, stack, variables and flags.


 ## Running the Emulator :
1.	Download and install emu8086 (www.emu8086.com) It is usually installed in C:\EMU8086 subfolder in the “Windows” directory
2.	  Run  emu8086 icon (on the desktop or in the c:\EMU8086 folder of window) It has green color 
 
 
3.		write the code for the appropriate program for ADDITION,SUBTRACTION, MULTIPLICATION,  DIVISION operations 

4.	 Compile the program and check for the errors 
5.	Run (once there is no syntax error) 

6.	Click OK to see/view the output of your program on the Emulator screen. 


7.	After running the program, another menu screen will be displayed, where you have the option to “View” symbol table,
8.	 


![image](https://user-images.githubusercontent.com/36288975/189273263-d65baae9-4b8f-4723-afb3-c0ffa4052b04.png)











9.	Click on emulate to start emulation 








![image](https://user-images.githubusercontent.com/36288975/189273273-9bb36ec1-e2e8-4892-8d35-37707332bfdc.png)








10.	If no errors are found click on run the program and check the status of various flags in the flags tab as shown below 






![image](https://user-images.githubusercontent.com/36288975/189273277-113a2a33-4a40-4ff8-95a5-ecd3a1f504fe.png)







## Programs for arithmetic operations:

## Addition of 16 bit ALP:

```
MOV AX,1234H
MOV BX,2345H
ADD AX,BX
HLT
```

## OUTPUT:

<img width="1902" height="1012" alt="Screenshot 2026-11-30 150249" src="https://github.com/user-attachments/assets/6039602b-79c4-435e-8cab-d0ddf459a767" />

## Subtraction of 16 bit numbers ALP:

```
MOV AX,5436H
MOV BX,8764H
SUB AX,BX
HLT
```

## OUTPUT:

<img width="1916" height="1016" alt="Screenshot 2026-11-30 150431" src="https://github.com/user-attachments/assets/83dc971f-18c5-4a86-80f7-df85fc3daa65" />

## Multiplication of 16 bit numbers ALP:

```
MOV AX,356CH
MOV BX,467DH
MUL BX
HLT
```

## OUTPUT:

<img width="1912" height="1010" alt="Screenshot 2026-11-30 150533" src="https://github.com/user-attachments/assets/f996907b-e762-475b-8fe6-acb167c474e4" />

## Division of 16 bit numbers ALP:

```
MOV AX,5467H
MOV BX,2345H
DIV BX
HLT
```

## OUTPUT:

<img width="1906" height="1020" alt="Screenshot 2026-11-30 150624" src="https://github.com/user-attachments/assets/60faa26e-ff0d-4d57-94fb-1760504a1a69" />

## Programs for logical operations:

## AND of 16 bit numbers ALP:

```
MOV BX,3527H
MOV CX,2968H
AND BX,CX
RET
```

## OUTPUT:

<img width="1903" height="1017" alt="Screenshot 2026-11-30 150705" src="https://github.com/user-attachments/assets/d996a350-b489-4297-8530-9c43acb11b01" />

## NAND of 16 bit numbers ALP:

```
MOV BX,3527H
MOV CX,2968H
AND BX,CX
NOT BX
RET
```
## OUTPUT:

<img width="1916" height="1023" alt="Screenshot 2026-11-30 150816" src="https://github.com/user-attachments/assets/63305316-2660-490b-8dee-2c3ec863221b" />

## OR of 16 bit numbers ALP:

```
MOV BX,3527H
MOV CX,2968H
OR BX,CX 
RET
```

## OUTPUT:

<img width="1915" height="1017" alt="Screenshot 2026-11-30 150901" src="https://github.com/user-attachments/assets/e5ef707d-cb36-4630-af9e-e0716d543479" />

## NOR of 16 bit numbers ALP:

```
MOV BX,3527H
MOV CX,2968H
OR BX,CX
NOT BX
RET
```

## OUTPUT:
<img width="1912" height="1018" alt="Screenshot 2026-11-30 150944" src="https://github.com/user-attachments/assets/c182f828-ff83-49af-83db-4cd9237b0dad" />

## XOR of 16 bit numbers ALP:

```
MOV BX,3527H
MOV CX,2968H
XOR BX,CX
RET
```

## OUTPUT:
<img width="1900" height="1010" alt="Screenshot 2026-11-30 152614" src="https://github.com/user-attachments/assets/bfb7d941-4617-490e-9ea0-4809cedeaaf8" />

## XNOR of 16 bit numbers ALP:

```
MOV BX,3527H
MOV CX,2968H
XOR BX,CX
NOT BX
RET
```

## OUTPUT:

<img width="1915" height="990" alt="Screenshot 2026-11-30 151027" src="https://github.com/user-attachments/assets/61209761-79cb-4380-b40b-0b75367205f8" />

## NOT of 16 bit numbers ALP:
```
MOV AX,276DH
NOT AX
RET
```

<img width="1193" height="1280" alt="image" src="https://github.com/user-attachments/assets/9edead18-0682-45de-83ba-e78b8409be5a" />
<img width="798" height="1280" alt="image" src="https://github.com/user-attachments/assets/02f9cf5e-1b39-4df6-b5b7-f3657d0a28b3" />
<img width="866" height="1280" alt="image" src="https://github.com/user-attachments/assets/abeb9479-a570-4fe1-af46-8122489969ef" />

<img width="881" height="922" alt="image" src="https://github.com/user-attachments/assets/dd56862f-0b97-46dd-9880-8320a1a5462a" />

## OUTPUT:

<img width="1902" height="1023" alt="Screenshot 2026-11-30 151118" src="https://github.com/user-attachments/assets/961b0633-d5dc-4758-982b-efae8a50b164" />

## Result :
The execution of ALP on fundamental arithmetic and logical operations is successfully completed.
