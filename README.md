# Integer Expressions using Arithmetic Circuit Homomorphic Encryption
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![GitHub repo size](https://img.shields.io/github/repo-size/Juxwt/IE-ACHE)

> **Historical research project (2020–2021).** The code is kept as it was written.
> It uses **SIDH** for key exchange. In 2021 SIDH was a serious post-quantum
> candidate. It was broken in July 2022 (see [Security status](#security-status)),
> so **do not use this code to protect real data.**

This is an extension of an ongoing research project on Arithmetic Circuit Homomorphic Encryption (ACHE), built on Fast Fully Homomorphic Encryption over the Torus (TFHE). This version adds ASN.1 Basic Encoding Rules (BER) to the messages between machines and computes integer expressions with up to 3 operands. The previous version of the project is <a href="https://github.com/powderfool000/ambitioushomo" target="_blank">here</a>.

### Paper for this work (SIDH)

**<a href="https://ieeexplore.ieee.org/document/9681471" target="_blank">Arithmetic Circuit Homomorphic Encryption Key Pairing Comparisons and Analysis between Elliptic Curve Diffie Hellman and Supersingular Isogeny Diffie Hellman</a>**<br>
Joshua Wen Xin Khoo, Justin Xin Wei Teoh, Chern Nam Yap<br>
*2021 2nd Asia Conference on Computers and Communications (ACCC)*, pp. 138–142. DOI: [10.1109/ACCC54619.2021.00030](https://doi.org/10.1109/ACCC54619.2021.00030)

This paper covers the key-pairing work in this repository: how the ACHE keys are distributed between machines, comparing Elliptic Curve Diffie-Hellman (ECDH) with Supersingular Isogeny Diffie-Hellman (SIDH).

### Earlier papers on the base system

The earlier version of the system was presented at ACCC 2020, in two papers:

- <a href="https://ieeexplore.ieee.org/document/9347898" target="_blank">Applying Basic Encoding Rule (ITU-T X.690) on Integer Expressions using Arithmetic Circuit Homomorphic Encryption</a>
- <a href="https://ieeexplore.ieee.org/document/9347935" target="_blank">Multi-Precision Integer Arithmetic Processing Using Arithmetic Circuit Homomorphic Encryption</a>

---

## Contents
- [How it works](#how-it-works)
- [Key exchange: Dragonfly to SIDH](#key-exchange-dragonfly-to-sidh)
- [Security status](#security-status)
- [Repository layout](#repository-layout)
- [Setup](#setup)
- [Running a calculation](#running-a-calculation)
- [Known issues](#known-issues)

---

## How it works

The system runs on **six machines** (physical or virtual) on one LAN. Each machine has a folder in this repository. The IP addresses are hard-coded in the source.

| Machine | IP | Role |
|---|---|---|
| **Keygen** | `192.168.0.3` | Generates the TFHE keys and hands them out over SIDH-secured channels |
| **Client1/2/3** | `192.168.0.21–23` | Each holds a private integer, encrypts it with TFHE and sends the ciphertext to Cloud |
| **Cloud** | `192.168.0.1` | Computes the expression **on ciphertexts only**. It never sees the inputs or the result |
| **Output** | `192.168.0.4` | The user enters the expression here. It receives the encrypted result and decrypts it |

The idea: Cloud does all the computation, but it only ever holds the TFHE *cloud* (bootstrapping) key. It never holds the *secret* key, so it can't decrypt anything.

### Keys

`Keygen/keygen.c` generates three TFHE key files:

| File | Sent to | Purpose |
|---|---|---|
| `secret.key` | Output, Client1–3 | Encrypt inputs (clients) and decrypt the answer (Output) |
| `cloud.key` | Cloud | Evaluate gates on ciphertexts |
| `nbit.key` | Everyone | Second keyset for multi-precision (n-bit) operations |

Each key file is sent over its own **SIDH key exchange**:

1. Keygen (SIDH "Alice") and the peer (SIDH "Bob") exchange public keys, encoded as BER `DataPublicKey`.
2. Both sides compute the shared secret and hash it with SHA-256, giving a 256-bit AES key.
3. Keygen AES-CBC-encrypts the key file (`*.key.hacklab`) and sends it as BER `DataKey`. The peer decrypts it.

### End-to-end flow

```mermaid
sequenceDiagram
    participant O as Output (.4)
    participant K as Keygen (.3)
    participant C as Clients (.21-.23)
    participant CL as Cloud (.1)

    Note over C: ./process -> values.txt
    Note over O: user enters expression (e.g. A + B - C) and client IPs
    K->>K: ./keygen (TFHE keys)
    O->>K: SIDH, receive secret.key + nbit.key
    C->>K: SIDH, receive secret.key + nbit.key
    CL->>K: SIDH, receive cloud.key + nbit.key
    K->>O: "finished" (port 4380)
    CL->>O: SIDH, receive encrypted postfix expression, opcodes and client IPs (BER DataUserInput)
    CL->>C: connect (port 4381)
    C->>C: ./alice (encrypt values.txt -> cloud.data)
    C->>CL: cloud.data (BER DataFsize + DataContent chunks)
    CL->>CL: ./cloud (homomorphic +, -, x on ciphertexts)
    CL->>O: answer.data (BER DataAnsSize + DataAnswer chunks)
    O->>O: ./verif (decrypt with secret.key, print result)
```

Ports: **4380** is used for everything with Keygen and for Keygen's "finished" message to Output. **4381** is used for Cloud ↔ Clients and Cloud ↔ Output.

### Supported expressions

- Clients are letters (`A`, `B`, `C`) and operators are `+`, `-`, `*`, e.g. `A + B - C`.
  Output converts the expression to postfix before sending it.
- 2–3 operands. (`output_dynamic.py` also prompts for a 4th client, but there are only three client folders.)
- Integer sizes: 32, 64, 128 or 256 bits, chosen when `./process` is run on each client.
- Rejected expressions: one containing both `+` and `*`, and one with two `*`.
- `/` is parsed, but it maps to the same opcode as `*` (`4`). Division isn't implemented.

---

## Key exchange: Dragonfly to SIDH

The earlier version of ACHE authenticated machines with the **Dragonfly Key Exchange** (IETF RFC 7664), which was added in *"Integrate Dragonfly Key Exchange (IETF - RFC 7664) into Arithmetic Circuit Homomorphic Encryption"* (IEEE PRDC 2019). Dragonfly is built on **Elliptic Curve Diffie-Hellman (ECDH)**, so in this project "Dragonfly" and "ECDH" refer to the same baseline.

**Why change it:** TFHE, the encryption ACHE is built on, is lattice-based (Learning With Errors) and considered resistant to quantum computers. ECDH is not: Shor's algorithm breaks it on a large enough quantum computer. That made the key exchange the weak point of an otherwise post-quantum system. In May–June 2021 we replaced ECDH with **Supersingular Isogeny Diffie-Hellman (SIDH)**. It was a non-lattice post-quantum key exchange with one of the smallest key sizes in its class, and it supported perfect forward secrecy. The goal was a "comparable" replacement: similar or smaller key size, similar or lower latency, and similar or lower computation.

- The SIDH code is a Python implementation with optimal strategies and Edwards arithmetic, based on Microsoft Research's [PQCrypto-SIDH](https://github.com/Microsoft/PQCrypto-SIDH) (Costello, Longa, Naehrig).
- Parameters: `eA = 372`, `eB = 239` (the SIDHp751 prime `p = 2^372 · 3^239 − 1`). Smaller toy parameter sets are left in the code as comments.
- `SIDHAliceCleaned.py` and `SIDHBobCleaned.py` at the root are the standalone Alice/Bob reference versions that the per-machine scripts were adapted from.
- **Leftover names:** `Cloud/dragonfly_*.py` and `Client3/dragonfly_*.py` still have their old filenames, but they now contain the same SIDH code as the matching `sidh_*.py` files. The launchers (`*_dynamic*.py`) only call the `sidh_*.py` scripts.
- `declaration.asn` still defines `DataDragonflyVerif` and `DataIntiate` from the Dragonfly version. They aren't used by the SIDH path.

### Results from the paper

The [2021 paper](https://ieeexplore.ieee.org/document/9681471) measured both versions on six VMs (single-core Intel i7, 1 GB RAM, Ubuntu 20.04.2), with each test run at least 5 times:

| Measurement (average) | ECDH, 2 clients | ECDH, 3 clients | SIDH, 2 clients | SIDH, 3 clients |
|---|---|---|---|---|
| Latency per pairing session | 0.94 s | 1.65 s | 1.44 s | 2.29 s |
| Entire HE key distribution | 67.6 s | 77.3 s | 56.5 s | 64.9 s |
| Encrypting the HE and n-bit keys | 9.87 s | 9.52 s | 6.15 s | 6.59 s |
| HE + n-bit key generation | 10.1 s | 9.5 s | 9.8 s | 8.7 s |
| Shared secret size (before hashing) | ~510 bits | ~510 bits | ~1500 bits | ~1500 bits |

Each SIDH pairing session took longer, but the whole key-distribution process finished about 11–13 s faster with SIDH. SIDH used slightly more CPU on Keygen and the clients and less on Cloud. The paper concluded that SIDH was "comparable" to ECDH, apart from its larger shared secret.

---

## Security status

This repository is kept as a **snapshot of research done in 2021**. Since then:

- **SIDH is broken.** In July 2022 Castryck and Decru published an efficient key-recovery attack on SIDH ("An efficient key recovery attack on SIDH"), and other researchers quickly followed with similar attacks. SIKE (the NIST candidate built on SIDH) was withdrawn. Every SIDH exchange in this project should be treated as recoverable by an attacker who records the traffic.
- **The TFHE keys are deterministic.** `Keygen/keygen.c` seeds the random generator with fixed values (`{314, 1592, 657}` and `{314, 1592, 888}`), so every run produces the same keys.
- There is **no authentication** between machines beyond hard-coded IP checks, and the AES-CBC encryption of key files has no integrity check.

That's fine for a research prototype on an isolated lab network, which is what this was built for. It is not fine for anything else.

---

## Repository layout

```
IE-ACHE/
├── Keygen/
│   ├── keygen.c                 TFHE key generation -> secret.key, cloud.key, nbit.key
│   ├── keygen_dynamic.py        Service entry point: runs the two scripts below in a loop
│   ├── sidh_private_keygen.py   SIDH + send secret.key/nbit.key to Output, then the Clients
│   ├── sidh_public_keygen.py    SIDH + send cloud.key/nbit.key to Cloud
│   ├── reset.py                 Deletes generated key/data files
│   └── test.py                  Scratch/test copy of the keygen SIDH script
├── Client1/ Client2/ Client3/   (functionally identical apart from the hard-coded own IP)
│   ├── process.c                Prompts for bit size and an integer -> values.txt
│   ├── alice.c                  TFHE-encrypts values.txt with secret.key -> cloud.data
│   ├── client_dynamic.py        Service (MP):  loop sidh_private_client.py
│   ├── client_dynamic2.py       Service (MP2): loop sidh_cipher_client.py
│   ├── sidh_private_client.py   SIDH with Keygen, receive secret.key/nbit.key
│   └── sidh_cipher_client.py    Wait for Cloud, run ./alice, send cloud.data
├── Cloud/
│   ├── cloud.c                  Homomorphic add/subtract/multiply on ciphertexts -> answer.data
│   ├── cloud_dynamic.py         Service (MP):  loop sidh_public_cloud.py
│   ├── cloud_dynamic2.py        Service (MP2): loop sidh_cipher_cloud.py
│   ├── sidh_public_cloud.py     SIDH with Keygen, receive cloud.key/nbit.key
│   ├── sidh_cipher_cloud.py     SIDH with Output, collect ciphertexts, run ./cloud, send answer
│   └── reset.py
├── Output/
│   ├── output_dynamic.py        Main program: expression input, orchestration, result
│   ├── sidh_private_Output.py   SIDH with Keygen, receive secret.key/nbit.key
│   ├── verif.c                  Decrypts answer.data with secret.key and prints the result
│   └── reset.py
├── */Services/*.service         systemd unit files (MP, MP2)
├── */declaration.asn            ASN.1 message definitions (the Cloud/Output copies add DataUserInput)
├── SIDHAliceCleaned.py          Standalone SIDH reference (Alice)
├── SIDHBobCleaned.py            Standalone SIDH reference (Bob)
├── compile_c.py                 Compiles every */*.c file against TFHE
└── AC058.pdf                    Paper
```

### Committed binaries

The compiled programs in the repository are **macOS x86-64 (Mach-O) executables**. They're kept as they were built during the project:

| Binary | Built from |
|---|---|
| `Keygen/keygen` | `Keygen/keygen.c` |
| `Client{1,2,3}/process` | `Client{1,2,3}/process.c` |
| `Client{1,2,3}/alice` | `Client{1,2,3}/alice.c` |
| `Cloud/cloud` | `Cloud/cloud.c` |
| `Output/verif` | `Output/verif.c` |

They need macOS with TFHE (and Boost, for `process`) installed at the same library paths as the original build machine. On Ubuntu, recompile from the `.c` sources (see [Setup](#setup)); `compile_c.py` writes the Linux builds over them in place.

Most scripts also append timing measurements to `time.txt`, `delay.txt`, `encryptTime.txt`, `sharedkeysize.txt` and `keygenTime.txt`. These were used for the performance evaluation.

---

## Setup

The system was configured and tested on **Ubuntu 20.04 LTS**.

### Dependencies (every machine)

```bash
# Python 3 and pip
sudo apt-get install python3 python3-pip

# Python libraries
pip3 install asn1tools pycryptodomex

# Boost (used by process.c for multi-precision integers)
sudo apt-get install libboost-all-dev
```

[TFHE](https://github.com/tfhe/tfhe):

```bash
cd /
git clone --recurse-submodules --branch=master https://github.com/tfhe/tfhe.git
cd tfhe && mkdir build && cd build
ccmake ../src      # press 'c' to configure, then 'g' to generate
make
sudo make install
```

### Installation

1. **Clone the repository to `/` on every machine.** The service files assume `/IE-ACHE`.
   ```bash
   cd /
   git clone https://github.com/Juxwt/IE-ACHE.git
   cd IE-ACHE
   chmod u+x */*
   ```

2. **Assign the static IPs** from the [table above](#how-it-works). They are hard-coded, so changing them means editing the scripts.

3. **Compile the C programs.** Do this on Linux even though binaries are committed: the committed binaries are macOS builds and won't run on Ubuntu (see [Committed binaries](#committed-binaries)).
   ```bash
   python3 compile_c.py
   ```
   Answer **`yes`** to "Is BOOST Library installed?" (install it first as shown above). The `no` → `linux` path doesn't compile anything; see [Known issues](#known-issues).

   You can also compile by hand, e.g. `g++ Cloud/cloud.c -o Cloud/cloud -ltfhe-spqlios-fma -fopenmp`, and the same without `-fopenmp` for the other files.

4. **Install the systemd services.** Copy each machine's `Services/*.service` to `/etc/systemd/system/`. Edit `User`, `WorkingDirectory` and `ExecStart` if you didn't install at `/IE-ACHE` as root.

   | Machine | Services |
   |---|---|
   | Keygen | `MP` |
   | Client1/2/3 | `MP`, `MP2` |
   | Cloud | `MP`, `MP2` |
   | Output | none (run by hand) |

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now MP        # Keygen
   sudo systemctl enable --now MP MP2    # Clients and Cloud
   ```

---

## Running a calculation

1. **On each Client**, enter that client's number:
   ```bash
   cd /IE-ACHE/Client1     # or Client2 / Client3
   ./process               # choose 32/64/128/256 bits, then enter the integer
   ```
   This writes `values.txt`, which `./alice` encrypts later.

2. **On Output**, start the main program:
   ```bash
   cd /IE-ACHE/Output
   python3 output_dynamic.py
   ```
   Enter an expression such as `A + B - C`, then the IP address of the client behind each letter.

3. The rest runs automatically: key distribution, ciphertext collection, the homomorphic computation, and returning the result. Output prints the decrypted answer from `./verif`.

Output runs its own `reset.py` at the end of each calculation. On Keygen and Cloud, run `reset.py` by hand to clear generated key and data files between runs.

---

## Known issues

These are documented, not fixed, so the code stays as it was in 2021.

- `compile_c.py`: in the "Boost not installed → linux" path, the compile loop is indented under `sys.exit()` and never runs. Answer `yes` to the Boost question (after installing Boost) instead.
- `compile_c.py`: `cloud.c` matches a check that compares against the full path (`Cloud/cloud.c` vs `cloud.c`), so the `-fopenmp` build is never used.
- Committed binaries are macOS builds and are kept for the record. Recompile on Linux ([details](#committed-binaries)).
- IP addresses and ports are hard-coded throughout.
- `output_dynamic.py` prompts for up to 4 clients, but only 3 client folders exist.
- `/` is accepted in expressions but treated as `*`.
- See also [Security status](#security-status).

---

## License

[MIT](LICENSE)
