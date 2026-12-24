# Secure Green Server

CTF: FCSC 2022

Category: hardware

Author: Ker

## Description

The MegaSecure company provides a secure server allowing to execute operations while controlling its energy consumption.

The server allows to execute commands in a secure way. Indeed, it relies on a secure component to verify the signature of any received command before executing it.

The Python code equivalent to the signature is as follows:

```python
def sign(self, m):
    return pow(int(sha256(m), 16), self.d, self.N)
```

and its verification is done as follows:

```python
def verif(self, m, s):
    return int(sha256(m), 16) == pow(int(s), self.e, self.N)
```

However, being still in development, only two commands (ls -la flag.txt and cat flag.txt) are available. Also, it has been noticed that the server presents strange behaviours in some configurations.

## Overview

This challenge consists of a Dockerfile that contains the server. It operates in the voltage range (1.3V, 5.0V) and the frequency range (50MHz, 2GHz). Both are set to their lowest value by default, but we can change them using the commands set voltage (sV) and set frequency (sF). The rest is explained in the description.

## Solution

It's obvious that for some combination of voltage and frequency there will be a useful glitch, and the first thing I did was look for it. My first thought was a glitch to bypass the signature check. I started by trying each combination with a step of 0.1V for voltage and 50MHz for frequency. I found that by keeping the voltage at 1.3V and the frequency from 650MHz up, I constantly got a reset. For each voltage up to 2.6V there is a "critical" frequency after which there are resets, and the higher the voltage, the higher this frequency. That makes perfect sense, since higher voltage means lower propagation delay, and so a higher frequency is needed to get the setup time violation and cause the glitch. I tried to increase the resolution (since glitches happen slightly before a reset in terms of parameters) and I got down to 1Hz of precision, but I still got a perfect split between normal failure messages and resets. Obviously, I tried multiple times per configuration, since fault injections are probabilistic, but still no luck. Maybe I was too optimistic in believing the glitch would allow me to simply bypass the verification. I stepped back and tried to see if for some configuration I got a different failure message, and I found that sometimes the N given was different from the others. So I actively searched for a fault that could change N to verify my idea.

```python
from pwn import *

io = remote("localhost", 4000)

voltages = [f"{(13+i)/10:.1f}" for i in range(38)]
frequencies = [f"{50+i}e6" for i in range(0, 2000, 50)]

io.recv()
io.sendline(b"x 'ls -la flag.txt' 11111111111111")
N = io.recvuntil(b">>>").split()[-2]

for V in voltages:
    for F in frequencies:
        for i in range(5):
            io.sendline(b"sV " + V.encode())
            io.recvuntil(b">>>")
            io.sendline(b"sF " + F.encode())
            io.recvuntil(b">>>")
            io.sendline(b"x 'ls -la flag.txt' 11111111111111")
            response = io.recvuntil(b">>>").split()
            if b"reboot" in response:
                print(f"Voltage: {V};  Frequency: {F}; Try: {i+1} -> reset")
            elif response[-2] != N:
                print(f"Voltage: {V};  Frequency: {F}; Try: {i+1} -> success! ############################")
                print(response[-2])
                print(N)
            else:
                print(f"Voltage: {V};  Frequency: {F}; Try: {i+1} -> normal fail")

io.close()
```

I didn't need to look further since the configuration (2.0V, 1450MHz) produces the right fault. I bet there are combinations for each voltage between 1.3V and 2.6V, but I just found the one for 2.0V and used it. I ran some tests by hand and noticed that at each server run there is a default value of N that is used if conditions are normal. Under the right configuration N changes, but if the parameters are set back to values below the glitch window, N returns to its default value. At each try under glitch conditions N changes randomly, and these changes aren't deterministic, so there is no way to know which N has been used in a check under glitch conditions. I tried to collect some values of N at 2.0V and 1.45GHz and did what every hacker does when they have no idea how some values are related: I XORed them with the original N. 

```python
from pwn import *

io = remote("localhost", 4000)

V = "2.0"
F = "1450e6"

io.recv()
io.sendline(b"x 'ls -la flag.txt' 11111111111111")
N = int(io.recvuntil(b">>>").split()[-2])
io.sendline(b"sV " + V.encode())
io.recvuntil(b">>>")
io.sendline(b"sF " + F.encode())
io.recvuntil(b">>>")
for i in range(100):
    io.sendline(b"x 'ls -la flag.txt' 11111111111111")
    N_i = int(io.recvuntil(b">>>").split()[-2])
    print(hex(N^N_i))
    print(((N^N_i).bit_length() + 7) // 8)

io.close()
```

It was a success. I found that each new value of N is just the original one XORed with a random byte at a random position. Well, not exactly random. I printed many of them and noticed that basically all of them used a byte between 0x70 and 0xa0 and the position was between the 57th and the 87th most significant byte. I also noticed some repetition. That means that I can't know which N is used at any given time, but I can just keep trying until the N I want is used; I need just one success after all. Now the other problem: even if N is different and is not the product of 2 big primes, what can I do with it? It's still 2048 bits and very hard to factor. Yes, but there is a special case: what if N is prime? We can verify whether a big number is prime quite rapidly, and if it is, its phi(N) is simply N-1, so it's very easy to get the right d and produce a correct signature. I computed all possible Ns and checked if there was a prime among them. What I found is that there is always at least one prime, and often there is more than one. So here's the plan: record N, compute all possible new Ns, look for a prime among them, calculate d, the hash and the message to send, and finally send it until I get a good response.

```python
from pwn import *
from Crypto.Util.number import isPrime, bytes_to_long
import hashlib

io = remote("localhost", 4000)

V = "2.0"
F = "1450e6"
e = 65537

io.recv()
io.sendline(b"x 'ls -la flag.txt' 11111111111111")
N = int(io.recvuntil(b">>>").split()[-2])

N_array = list()
for x in range(0x70, 0xa0):
    for pos in range(170, 200):
        N_array.append(N^(x << (pos*8)))

new_N = 0
prime_found = 0
for N_i in N_array:
    if isPrime(N_i):
        new_N = N_i
        prime_found = 1
        break

if not prime_found:
    print("no prime found, try again")
    io.close()
    exit()

d = pow(e, -1, new_N-1)
pt = b"cat flag.txt"
m = int(hashlib.sha256(pt).hexdigest(), 16)
message = f"x 'cat flag.txt' {pow(m, d, new_N)}"

cnt = 0
io.sendline(b"sV " + V.encode())
io.recvuntil(b">>>")
io.sendline(b"sF " + F.encode())
io.recvuntil(b">>>")
while True:
    cnt += 1
    print(f"Try number {cnt}")
    io.sendline(message)
    response = io.recvuntil(b">>>").split()
    if b"failed" not in response:
        print(response)
        break

io.interactive()
io.close()
```

It took 1300 tries, but I got the flag: *FCSC{e0e31e5f46a1488159b16e2f6b58fc1135c0a77ef0a423c5fa0d1ee74836b5ef}*