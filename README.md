# mpmc-sa-1
# SKILL.ASSESMENT
# AVERAGE OF A GIVEN NUMBER
# 8051 Assembly Language Programs for FINDING AVERAGE OF NUMBERS

## AIM

TO WRITE AN ALP TO FIND THE AVERAGE OF GIVEN NUMBERS USING 8051

---

## APPARATUS REQUIRED

* Personal Computer with KEIL uVERSION5


#### Program

```asm
ORG 0000H        ; 
MOV R0, #30H     ; 
MOV R1, #05H     ; 
MOV R2, #00H     ; 

SUM_LOOP:
    MOV A, @R0   ; 
    ADD A, R2    ; 
    MOV R2, A    ; 
    INC R0       ; 
    DJNZ R1, SUM_LOOP  ; 

MOV B, #5        ;
MOV A, R2        ; 
DIV AB           ; 
MOV 40H, A       ;

HERE: SJMP HERE  ;

; Data segment
ORG 0030H
DB 10, 20, 30, 40, 50 ; 
END
```

#### Output Table
![WhatsApp Image 2025-09-26 at 13 32 46_97471177](https://github.com/user-attachments/assets/40d0b38b-d10d-4b9b-a95e-5e914c39adcf)


## RESULT
THUS THE PROGRAM TO FIND AVERAGE OF NUMBER IS DONE
