<img width="1919" height="1005" alt="688856657-12417201-7df4-4764-b573-ba9c39077032" src="https://github.com/user-attachments/assets/09ebb53d-ee92-4cd5-b6c4-dfc07a0d03df" /># EXPERIMENT--01-ALP-FOR-8086
### Name : VIMALRAJ B
### Register Number : 212224230304
### Date of experiment : 03.12.2026

## Aim: 
To Write and execute ALP on fundamental arithmetic and logical operations
## Components required: 
8086  emulator 
## Theory 
Running The Emulator (emu8086) Intro 8086 Microprocessor Emulator, also known as EMU8086, is an emulator of the program 8086 microprocessor. It is developed with a built-in 8086 assembler. This application is able to run programs on both PC desktops and laptops. This tool is primarily designed to copy or emulate hardware. These include the memory of a program, CPU, RAM, input and output devices, and even the display screen. There are instructions to follow when using this emulator. It can be executed into one of the two ways: backward or forward. There are also examples of assembly source code included. With this, it allows the programming of assembly language, reverse engineering, hardware architecture, and creating miniature operating system (OS). The user interface of 8086 Microprocessor Emulator is simple and easy to manage. There are five major buttons with icons and titles included. These are “Load”, “Reload”, “Step Back”, “Single Step”, and “Run”. Above those buttons is the menu that includes “File”, “View”, “Virtual Devices”, “Virtual Drive”, and “Help”. Below the buttons is a series of choices that are usually in numbers and codes. At the leftmost part is an area called “Registers” with an indication of either “H” or “L”. The other side is divided into two, which enables users to manually reset, debug, flag, etc. What is 8086 emulator emu8086 is an emulator of Intel 8086 (AMD compatible) microprocessor with integrated 8086 assembler and tutorials for beginners. Emulator runs programs like the real microprocessor in step-by-step mode. it shows registers, memory, stack, variables and flags.


 ## Running the Emulator :
1.	Download and install emu8086 (www.emu8086.com) It is usually installed in C:\EMU8086 subfolder in the “Windows” directory
2.	  Run  emu8086 icon (on the desktop or in the c:\EMU8086 folder of window) It has green color 
 
 
3.	write the code for the appropriate program for ADDITION,SUBTRACTION, MULTIPLICATION,  DIVISION operations 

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



### Programs for arithmetic  operations

### Addition  of 16 bit ALP 
```
MOV AX,1234H
MOV BX,2345H
ADD AX,BX
HLT
```


## Output  
 <img width="1919" height="1009" alt="688845145-915eae7c-06be-4847-b4c0-3f5591e2a116" src="https://github.com/user-attachments/assets/7fa9a3e3-8397-4f58-9e26-831a7d1586a2" />

## Subtraction   of 16 bit numbers  ALP 
 ```
MOV AX,5436H
MOV BX,8764H
SUB AX,BX
HLT
```
## Output  
<img width="1919" height="1013" alt="688845520-5a769bcf-18bb-4abe-b37e-044febdfcb1b" src="https://github.com/user-attachments/assets/dcf0945d-ea68-4b24-8f10-ddbdba5c0e90" />

## Multiplication alp 
```
MOV AX,356CH
MOV BX,467DH
MUL BX
HLT
```
 ## Output 
 <img width="1919" height="1008" alt="688846049-98352b24-cd02-430c-b3bf-81339577964d" src="https://github.com/user-attachments/assets/6ce16cb8-4627-49c6-ab5d-ad3072790f58" />



## Division alp 
```
MOV AX,5467H
MOV BX,2345H
DIV BX
HLT
```
## Output  
<img width="1919" height="1010" alt="688846198-4454b8ec-1401-4f3f-8919-11baecef5ed8" src="https://github.com/user-attachments/assets/3fcdaa40-624f-4e73-9cf4-de8e14c35a73" />

### Programs for logical  operations

### AND 16 bit numbers ALP
```
MOV BX,3527H
MOV CX,2968H
AND BX,CX
RET
```
### Output : 
<img width="1919" height="1005" alt="688856657-12417201-7df4-4764-b573-ba9c39077032" src="https://github.com/user-attachments/assets/8a2a9d53-191e-40a6-8afc-f2fbb2cdb0b0" />

### NAND 16 bit numbers ALP
```
MOV BX,3527H
MOV CX,2968H
AND BX,CX
NOT BX
RET
```
### Output :
<img width="1919" height="1003" alt="688860152-ee76129d-50dd-45bc-84d6-4823ba996fdb" src="https://github.com/user-attachments/assets/e87aa675-641e-4e8c-bf69-5f1c09dd0d28" />

### OR 16 bit numbers ALP
```
MOV BX,3527H
MOV CX,2968H
OR BX,CX 
RET
```

### Output :
<img width="1919" height="1005" alt="688858976-9b820121-5bd5-42d2-ae11-17a32e1f5e03" src="https://github.com/user-attachments/assets/5dfbf5a8-c0ab-4695-b902-a2e02883737f" />

### NOR 16 bit numbers ALP 
```
MOV BX,3527H
MOV CX,2968H
OR BX,CX
NOT BX
RET
```

### Output :
<img width="1919" height="1008" alt="688862277-4e41636e-a569-4934-a13e-c209812f3172" src="https://github.com/user-attachments/assets/c831185a-d0d4-49e5-9195-1b480095675b" />

### XOR 16 bit numbers ALP
```
MOV BX,3527H
MOV CX,2968H
XOR BX,CX
RET
```
### Output : 
<img width="1919" height="1012" alt="688864014-5d4c1156-86c7-4d9c-b029-946bbd5d6527" src="https://github.com/user-attachments/assets/80687210-59d5-42b8-93dc-c8672f97564e" />

### XNOR 16 bit numbers ALP
```
MOV BX,3527H
MOV CX,2968H
XOR BX,CX
NOT BX
RET
```

### Output :
<img width="1919" height="1010" alt="688865222-b5b44581-1c62-47b3-a743-43e80882dfb1" src="https://github.com/user-attachments/assets/b13fb69e-144f-4a9c-94ba-46bb51c6a950" />


### NOT 16 bit numbers ALP
```
MOV AX,276DH
NOT AX
RET
```
### Output :
<img width="1919" height="1010" alt="688865222-b5b44581-1c62-47b3-a743-43e80882dfb1" src="https://github.com/user-attachments/assets/6300d020-fc01-405b-ba74-c4ed726c8f13" />

## Result :
 








