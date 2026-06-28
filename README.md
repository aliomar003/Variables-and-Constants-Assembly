# Variables and Constants in Assembly Language

## Objective

Create an Assembly language program that uses initialized and uninitialized variables.

---

# Flowchart

```text
        Start
           │
           ▼
 Declare var1 = 10
 Declare var2 = 15
 Declare result
           │
           ▼
 Load var1 into EAX
           │
           ▼
 Add var2 to EAX
           │
           ▼
 Store EAX into result
           │
           ▼
 Exit Program
```

---

# Challenges Encountered

One challenge was understanding the difference between initialized and uninitialized variables. Initialized variables are placed in the `.data` section because they already have values, while uninitialized variables are placed in the `.bss` section because memory is only reserved for them. Another challenge was learning how to use CPU registers to perform arithmetic operations before storing the result in memory.

---

# Assembly Source Code

```asm
section .text
        global _start

_start:

        ; Load var1 into eax
        mov eax, [var1]

        ; Add var2
        add eax, [var2]

        ; Store result
        mov [result], eax

        ; Exit program
        mov eax, 1
        int 0x80

segment .bss
        result resd 1

segment .data
        var1 dd 10
        var2 dd 15
```

---

# Expected Result

* `var1 = 10`
* `var2 = 15`
* `result = 25`

The program produces no output on the screen. After running the program, use **gdb** and watch the variable `result`. It should contain the value **25**.

---

# Compiling and Running

Assemble:

```bash
nasm -f elf32 variables.asm -o variables.o
```

Link:

```bash
ld -m elf_i386 variables.o -o variables
```

Run:

```bash
./variables
```

Debug with gdb:

```bash
gdb ./variables
```

Useful gdb commands:

```gdb
break _start
run
watch result
continue
print result
```

The value of `result` should be **25**.
