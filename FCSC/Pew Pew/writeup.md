# Pew Pew

CTF: FCSC 2024

Category: hardware

Author: erdnaxe

## Description

You have an embedded system for decrypting and signing messages using RSA. The private key used is securely stored in this system and is deemed impossible to extract or clone. Unfortunately, following a misadventure, you have damaged it and can now only sign a fixed message.

Your mission, should you accept it, is to extract the RSA private key from this embedded card, then to use it to decrypt the flag. To do this, we provide you with an electromagnetic fault injection bench (EMFI). This fault injection bench is equipped with an electromagnetic fault injector placed on a 2D motorized axis.

To help you, we’re providing you with the same embedded system, but with the code replaced by:

```asm
LDR r4, =0xCAFECAFE     ; loads 0xCAFECAFE into register r4
ORR R4, R4              ; r4 <- r4 OU r4
ORR R4, R4              ; r4 <- r4 OU r4
ORR R4, R4              ; r4 <- r4 OU r4
; [...] 1000x
ORR R4, R4              ; r4 <- r4 OU r4
ORR R4, R4              ; r4 <- r4 OU r4
ORR R4, R4              ; r4 <- r4 OU r4
J print_r4              ; displays r4, r4 should equal 0xCAFECAFE
```

We invite you to use this second card to practice.

Connect to the server to begin your adventure.

## Overview

This challenge consists of a Dockerfile that implements the server. At the start, it gives e, N and the ciphertext, then the user can choose the target, set X and Y coordinates for the EM probe in an 11x11 matrix, choose a voltage between 100V and 700V, choose an offset between 0 and 200ms, and choose a number of repetitions before visualizing the result.

## Solution

As the description suggests, I started with the test target that just implements a thousand ORs, to find the voltage to cause the glitch without frying the real target. Since the code is made of just one repeated instruction, it makes no difference what offset the user chooses, so I just set it to 100. What I did then was scan all the points of the matrix, since the operations happen in a particular region of the chip, for each voltage, starting with a 50V step and increasing the resolution later, and with 10 repetitions for each combination, since FI is a probabilistic attack. The idea is to find the voltage just below the point where the target resets consistently, because it's there that useful glitches may be found. After running the script below a few times, I found a good glitch window:

```python
from pwn import *

io = remote("localhost", 4000)

io.recvuntil(b"Choose experiment target (1 or 2):")
glitch_param = dict()

for x in range(0, 11):
    for y in range(0, 11):
        log.info(f"Scanning X={x}/10, Y={y}/10 ...")
        for V in range(1450, 1500, 5): 
            io.sendline(b"1")
            io.recvuntil(b"X position (0-10mm):")
            io.sendline(str(x).encode())
            io.recvuntil(b"Y position (0-10mm):")
            io.sendline(str(y).encode())
            io.recvuntil(b"Target voltage (100-700V):")
            io.sendline(f"{V/10:.1f}".encode())
            io.recvuntil(b"Trigger offset (0-200ms):")
            io.sendline(b"100")
            io.recvuntil(b"Injection(s) count (1-100):")
            io.sendline(b"10")
            glitch_response = ""  
            try:
                response = io.recvuntil(b"Choose experiment target (1 or 2):", timeout=5)
                if not response:
                    raise EOFError
            except EOFError:
                print(f"Crash found for X -> {x}, Y -> {y}, V -> {V}:")
                glitch_response = io.recvrepeat(1).decode()
                print(f"got:\n{glitch_response}")
                io.close()
                io = remote("localhost", 4000)
                if "Choose experiment target (1 or 2):" not in glitch_response:
                    io.recvuntil(b"Choose experiment target (1 or 2):")
            faults = response.count(b"fault") + glitch_response.count("fault")
            if faults:
                glitch_param[(x, y, V)] = glitch_param.get((x, y, V), 0) + faults

for params in sorted(glitch_param, key=glitch_param.get, reverse=True):
    print(f"Glitch at X -> {params[0]}, Y -> {params[1]}, V -> {params[2]}, success -> {glitch_param[params]*10}%")

io.close()
```

I found that every voltage level in the range 145V-150V is good for a fault, but I got the best result with 145V with a 50% success rate. The next step was to attack the real target. I had no guarantee that the coordinates were the same as those of the test target, so I decided to scan them all again, but this time using just 145V as voltage. Another problem was the offset. Since I didn't know the RSA implementation, I assumed I could just cause some random fault in it, and this case is exploitable using the Bellcore Attack that I've already explained and used in [Un Truc Qui Cloche](https://github.com/T0mm1-byte/ctf-writeups/tree/main/FCSC/Un%20Truc%20Qui%20Cloche). Naturally, I assumed it was RSA-CRT. The square-and-multiply operations occupy the vast majority of computational time, so I thought that, when choosing a random offset, I would have to be very unlucky to pick one outside those operations, so I tried to use 100 again. The implementation to find the fault is almost identical to what I did for the first target, but this time I put a check on S (the signature), and as soon as I got a different S value I would save it and go straight to the Bellcore Attack implementation.

```python
from pwn import *
from math import gcd

io = remote("localhost", 4000)

first_data = io.recvuntil(b"Choose experiment target (1 or 2):").split()
N = int(first_data[-11][2:])
e = int(first_data[-12][2:-1])
ct = int(first_data[-16])

io.sendline(b"2")
io.recvuntil(b"X position (0-10mm):")
io.sendline(b"0")
io.recvuntil(b"Y position (0-10mm):")
io.sendline(b"0")
io.recvuntil(b"Target voltage (100-700V):")
io.sendline(b"100")
io.recvuntil(b"Trigger offset (0-200ms):")
io.sendline(b"100")
io.recvuntil(b"Injection(s) count (1-100):")
io.sendline(b"1")
standard_response = io.recvuntil(b"Choose experiment target (1 or 2):").split()
S = int(standard_response[-11][2:])
Sf = 0
found = False
V = 1450

for x in range(0, 11):
    for y in range(0, 11):
        log.info(f"Scanning X={x}/10, Y={y}/10 ...")
        io.sendline(b"2")
        io.recvuntil(b"X position (0-10mm):")
        io.sendline(str(x).encode())
        io.recvuntil(b"Y position (0-10mm):")
        io.sendline(str(y).encode())
        io.recvuntil(b"Target voltage (100-700V):")
        io.sendline(f"{V/10:.1f}".encode())
        io.recvuntil(b"Trigger offset (0-200ms):")
        io.sendline(b"100")
        io.recvuntil(b"Injection(s) count (1-100):")
        io.sendline(b"10")
        glitch_response = ""  
        try:
            response = io.recvuntil(b"Choose experiment target (1 or 2):", timeout=30)
            if not response:
                raise EOFError
        except EOFError:
            print(f"Crash found for X -> {x}, Y -> {y}, V -> {V}:")
            glitch_response = io.recvrepeat(1).decode()
            print(f"got:\n{glitch_response}")
            io.close()
            io = remote("localhost", 4000)
            if "Choose experiment target (1 or 2):" not in glitch_response:
                io.recvuntil(b"Choose experiment target (1 or 2):")
        tokens = response.split()
        for idx in range(-11, -129, -13):  
            try:
                cur = int(tokens[idx][2:])
            except (IndexError, ValueError):
                continue   
            if cur != S:
                Sf = cur
                found = True
                log.success(f"Faulty S @ X={x} Y={y} V={V/10:.1f}")
                break
        if found:
            break
    if found:
        break

q = gcd(N, S-Sf)
p = N//q
phi = (q-1)*(p-1)
d = pow(e, -1, phi)
pt = pow(ct, d, N)
pt_len = (pt.bit_length() + 7) // 8
flag = pt.to_bytes(pt_len, "big").decode()
print(flag)

io.close()
```

I got the flag: *FCSC{cdc0a3a553434ab4ca49320f2715a57d5a5bde1e8919991752eeed66f06a0e41}*