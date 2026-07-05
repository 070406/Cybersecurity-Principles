# Security Analysis – SARS (Student Academic Record System)

# Task 3.1 – CIA Triad and Attack Classification

## 3.1(a)

| Event | CIA Property Violated | Attack Type | Explanation |
|-------|------------------------|-------------|-------------|
| Student opens **HTTP** website and logs in | **Confidentiality** | Passive Attack | HTTP transmits data in plain text, allowing anyone on the same network to read the username and password. |
| Attacker captures login credentials | **Confidentiality** | Passive Attack | The attacker only listens to network traffic without modifying it. |
| Attacker replays the captured session token | **Integrity** | Replay Attack (also results in Session Hijacking) | The attacker impersonates the legitimate user by reusing the captured session token. |
| Attacker modifies marks in the database | **Integrity** | Active Attack | Unauthorized modification of marks changes the correctness of stored data. |

---

## 3.1(b)

The credential capture is classified as a **Passive Attack**.

### Justification

The attacker only observes and captures network traffic without changing or interrupting the communication between the student and the server. Since no data is modified during interception, it is considered a passive attack.

---

# Task 3.2 – Authentication Design

## 3.2(a) Two-Factor Authentication (2FA)

### Factor 1 (Knowledge Factor)

- Username
- Password

### Factor 2 (Possession Factor)

Time-Based One-Time Password (TOTP) generated using an authenticator application such as Google Authenticator or Microsoft Authenticator.

### Working

1. Student enters username and password.
2. SARS verifies the credentials.
3. The authenticator app generates a six-digit OTP every 30 seconds.
4. Student enters the OTP.
5. Login succeeds only if both the password and OTP are correct.

### Why it is more secure

Even if an attacker steals the student's password, they cannot log in without the student's mobile device that generates the one-time password. Therefore, stealing only one authentication factor is insufficient to impersonate the user.

---

## 3.2(b) Principle of Least Privilege

The administrator has the following permissions:

### Allowed

- Read student records
- Modify enrollment data

### Denied

- Access to financial records
- Modify payroll information
- Delete financial transactions

### Benefit

If the administrator's account is compromised, the attacker can only perform the limited actions assigned to that account. Sensitive financial information remains protected, reducing the impact of the compromise.

---

## 3.2(c) Integrity Checking

### Appropriate Cryptographic Primitive

**Hashing**

Examples:

- SHA-256
- SHA-3

### Why Hashing?

Hashing produces a fixed-size digest of the marks record.

If any value changes—even by one character—the hash changes completely.

Therefore, hashing provides an efficient method to detect unauthorized modifications.

### Why not Symmetric Encryption?

Encryption protects confidentiality by hiding the contents of the record.

It does not directly indicate whether the record has been modified.

### Why not Asymmetric Encryption?

Asymmetric encryption is primarily used for secure communication and digital signatures.

It is slower and unnecessary when the goal is only detecting data modification.

### Applying Hashing to a Marks Record

Suppose the marks record is:

Student ID = 101

Course = CS101

Marks = 89

Compute

Hash = SHA-256("101CS10189")

Store both

- Marks Record
- Hash Value

Later

Compute a new hash from the stored record.

If

New Hash = Stored Hash

then the record has not changed.

Otherwise

the record has been modified.

---

## 3.2(d) Non-Repudiation

### Definition

Integrity only proves that the data has not changed.

Non-repudiation proves who created or signed the data.

The sender cannot later deny creating the data because only the sender possesses the private signing key.

### Why Asymmetric Cryptography?

A normal hash function can be computed by anyone.

Therefore, anyone can generate the same hash.

Digital signatures use asymmetric cryptography.

The sender signs the hash using a private key.

Anyone can verify the signature using the public key.

Only the owner of the private key could have produced that signature.

### SARS Roles

Private Signing Key

Held by:

**University Examination Controller (or Authorized Examination Server)**

Public Verification Key

Held by:

- Student Portal
- University Administrators
- Verification Systems

### Consequence of Private Key Compromise

If the private signing key is leaked,

an attacker can create fake marks records with valid signatures.

Students and administrators would incorrectly believe those records are authentic.

Therefore, the private signing key must be stored securely using hardware security modules (HSMs) or similarly protected key-management systems.

---

# Task 3.3 – RSA Cryptography

## 3.3(a) Key Generation

Given

p = 5

q = 11

### Step 1

n = p × q

= 5 × 11

= 55

---

### Step 2

φ(n)

= (p − 1)(q − 1)

= (5 − 1)(11 − 1)

= 4 × 10

= 40

---

### Step 3

Choose public exponent e

Requirements

1 < e < 40

gcd(e,40)=1

Choose

e = 3

Since

gcd(3,40)=1

it is valid.

---

### Step 4

Find private exponent d

Need

d × e ≡ 1 (mod 40)

d × 3 ≡ 1 (mod 40)

Try values

3 × 27 = 81

81 mod 40

= 1

Therefore

d = 27

---

### Keys

Public Key

(e,n)

(3,55)

Private Key

(d,n)

(27,55)

---

## 3.3(b) Encryption

Plaintext

m = 3

Formula

c = m^e mod n

= 3³ mod 55

= 27 mod 55

= 27

Ciphertext

c = 27

---

## 3.3(c) Decryption

Formula

m = c^d mod n

= 27²⁷ mod 55

Using modular exponentiation,

27²⁷ mod 55

= 3

Recovered Plaintext

m = 3

Verification

Original Message = 3

Recovered Message = 3

Therefore,

Encryption and decryption are correct.

---

## 3.3(d)

RSA security depends on the difficulty of factoring the large number **n = p × q** into its two prime factors. Without knowing the prime factors, it is computationally infeasible to calculate φ(n), which is required to compute the private exponent **d**. Although the public key **(e, n)** is known to everyone, deriving **d** efficiently is considered infeasible for sufficiently large values of **n**, making RSA secure in practice.
