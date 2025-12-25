## Foundations of Security: Explaining Cryptography, Hashing, MAC, Forward Secrecy, and Non-Repudiation



![Image](https://i.sstatic.net/2yBJf.png)

![Image](https://miro.medium.com/1%2ALNzoE9Z1ocB4e2DQNvw_pA.png)

![Image](https://www.vmware.com/media/blt8c9a8aaca0ffd4ac/blt92d9be476a15225e/66d1d6ca4201aacf41eca545/perfect-forward-secrecy-diagram.png)

![Image](https://www.dottedsign.com/blog/wp-content/uploads/2023/09/Digital-Signature-vs-Electronic-Signature-1-1024x576.png)

---

# Core Security Technologies (Plain English)

## 1️⃣ Hashing (Fingerprinting data)

### What it is

A **hash** turns any data into a **fixed-size fingerprint**.

```
Hello  →  a9f5...9c
Hello! →  7b3e...21
```

### Key properties

* Same input → same hash
* Small change → totally different hash
* Cannot reverse hash to original data

### What problem it solves

✅ Detects **data tampering**

### Used in

* Password storage
* File integrity checks
* Blockchain
* Digital signatures

### Common algorithms

* SHA-256, SHA-3

---

## 2️⃣ Encryption (Keeping data secret)

### What it is

Encryption **locks data** so only someone with the key can read it.

```
Hello → X9$@! → Hello
```

### Two types

#### 🔐 Symmetric encryption

* Same key encrypts & decrypts
* Fast
* Example: **AES**

#### 🔑 Asymmetric encryption

* Public key encrypts
* Private key decrypts
* Example: **RSA, ECC**

### What problem it solves

✅ **Confidentiality**

---

## 3️⃣ MAC (Message Authentication Code)

### What it is

A **shared-secret hash** that proves:

* Message was not changed
* Sender knows the secret

```
Message + Secret → MAC
```

### What MAC guarantees

* ✅ Integrity
* ✅ Authentication
* ❌ Non-repudiation (important!)

### Why?

Because **both sides share the same key**
→ Either side could have created it.

### Used in

* IPsec ESP
* TLS record protection
* API request signing

### Examples

* HMAC-SHA256

---

## 4️⃣ Digital Signatures (Proof of authorship)

### What it is

A **cryptographic signature** created with a **private key**.

```
Message → Hash → Signed with private key
```

### What it guarantees

* ✅ Integrity
* ✅ Authentication
* ✅ **Non-repudiation**

> Non-repudiation = *“I cannot deny I sent this.”*

### Why it works

* Only **one person** has the private key
* Anyone can verify using the public key

### Used in

* HTTPS certificates
* Software signing
* Email signing
* Blockchain transactions

---

## 5️⃣ Key Exchange (Safe secret creation)

### The problem

How do two parties agree on a secret **over the internet**?

### Solution: Diffie-Hellman (DH / ECDH)

* Both sides exchange public values
* Math creates same secret on both sides
* Eavesdropper can’t derive it

### Used in

* TLS
* IPsec (IKE)
* SSH

---

## 6️⃣ Forward Secrecy (Damage control)

### What it means

> **If today’s key is stolen, yesterday’s data is still safe**

### How it works

* Uses **ephemeral Diffie-Hellman**
* New key for every session
* Old keys are destroyed

### Without Forward Secrecy ❌

* One leaked key = all past traffic exposed

### With Forward Secrecy ✅

* Leak affects **only one session**

---

## 7️⃣ Authentication vs Authorization (often confused)

| Term           | Meaning                     |
| -------------- | --------------------------- |
| Authentication | Who are you?                |
| Authorization  | What are you allowed to do? |

---

## 8️⃣ Putting it ALL together (real systems)

### Example: HTTPS / IPsec / SSH

```
Diffie-Hellman   → shared secret
Hash             → integrity
MAC              → authenticated packets
Encryption       → confidentiality
Digital Signature→ identity & non-repudiation
Forward Secrecy  → past safety
```

---

## One-page mental model (very important)

| Goal               | Technology         |
| ------------------ | ------------------ |
| Confidentiality    | Encryption         |
| Integrity          | Hash / MAC         |
| Authentication     | MAC / Signatures   |
| Non-repudiation    | Digital signatures |
| Secure key sharing | Diffie-Hellman     |
| Past data safety   | Forward secrecy    |

---

## Ultra-short summary (exam / interview ready)

> **Cryptography provides primitives like hashing, encryption, MACs, and signatures.
> Protocols combine them to deliver confidentiality, integrity, authentication, non-repudiation, and forward secrecy.**

If you want next, I can:

* Map these **directly to IPsec / TLS packets**
* Explain **why MAC ≠ signature**
* Show **how attackers break systems when one primitive is missing**
* Create a **single diagram covering everything**
