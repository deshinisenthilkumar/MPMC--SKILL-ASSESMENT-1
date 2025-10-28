# MPMC-SKILL-ASSESMENT-1

# AIM

# Write an assembly language program in 8051 to search for a given number in an array of N elements and display whether the number is found or not found.

# APPARATUS REQUIRED

* Personal Computer
* Software Keil µVision

# THEORY
   The 8051 microcontroller can perform array search operations using a simple comparison technique.
   Each element of the array is compared sequentially with the given number. If a match is found, the microcontroller indicates it by turning ON the LED (or setting a port HIGH).
   If the number is not found after checking all elements, the port remains LOW to indicate “NOT FOUND.”
   This demonstrates data comparison and branching using instructions like CJNE, DJNZ, and SJMP.

# ALGORITHM

1.Start the program.

2.Initialize DPTR with the starting address of the array.

3.Load the number of elements (N) into register R0.

4.Load the number to be searched into accumulator A (and store in R1).

5.Compare each element of the array with the number to be searched using CJNE.

6.If a match is found, jump to the label FOUND and display result.

7.If not matched, increment DPTR to check the next element.

8.Continue until all elements are checked.

9.If no match is found, jump to NOT_FOUND and display result.

10.Stop the program.

# PROGRAM
```
ORG 0000H

ARRAY_ADDR     EQU 30H      
ARRAY_SIZE     EQU 08H       
NUMBER_TO_FIND EQU 07H   
RESULT_ADDR    EQU 40H     

MAIN:
40    MOV R0, #ARRAY_ADDR     
    MOV R1, #ARRAY_SIZE      

SEARCH_LOOP:
    MOV A, @R0               
    CJNE A, #NUMBER_TO_FIND, NEXT  

    MOV A, #0FFH             
    MOV 40H, A            
    SJMP DONE                
NEXT:
    INC R0                  
    DJNZ R1, SEARCH_LOOP     


    MOV A, #00H              
    MOV 40H, A

DONE:
    SJMP $

END
```
# OUTPUT

<img width="1670" height="577" alt="Screenshot 2025-10-28 214952" src="https://github.com/user-attachments/assets/3f4b395a-013c-47b5-bbe1-e547e3d2311e" />

# RESULT
The assembly language program was executed successfully. When the number 07H was searched in the given array (01H, 02H, 03H, 04H, 05H, 06H, 07H, 08H), the result stored at memory location 40H = FFH, which indicates that the number is FOUND in the array
