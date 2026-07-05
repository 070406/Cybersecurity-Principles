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

RSA security depends on the difficulty of factoring the large number **n = p × q** into its two prime factors. Without knowing the prime factors, it is computationally infeasible to calculate φ(n), which is required to compute the private 



# Task 3.4 – Diffie-Hellman Key Exchange

Given:

Prime (p) = 23

Primitive Root (α) = 5

---

## Task 3.4(a)

Alice chooses

Private Key

a = 6

Compute

A = αᵃ mod p

= 5⁶ mod 23

5² = 25 ≡ 2 (mod 23)

5⁴ = 2² = 4 (mod 23)

5⁶ = 5⁴ × 5²

= 4 × 2

= 8 (mod 23)

Therefore,

Alice's Public Key

A = 8

---

## Task 3.4(b)

Bob chooses

Private Key

b = 15

Compute

B = 5¹⁵ mod 23

Using repeated squaring:

5² = 25 ≡ 2 (mod 23)

5⁴ = 2² = 4

5⁸ = 4² = 16

5¹⁵ = 5⁸ × 5⁴ × 5² × 5¹

= 16 × 4 × 2 × 5

= 640

640 mod 23

23 × 27 = 621

640 − 621

= 19

Therefore,

Bob's Public Key

B = 19

---

## Task 3.4(c)

### Alice Computes Shared Key

K = Bᵃ mod p

= 19⁶ mod 23

19²

= 361

361 mod 23

= 16

19⁴

= 16²

= 256

256 mod 23

= 3

19⁶

= 19⁴ × 19²

= 3 × 16

= 48

48 mod 23

= 2

Therefore,

Alice computes

K = 2

---

### Bob Computes Shared Key

K = Aᵇ mod p

= 8¹⁵ mod 23

8² = 64 ≡ 18 (mod 23)

8⁴ = 18² = 324 ≡ 2 (mod 23)

8⁸ = 2² = 4 (mod 23)

8¹⁵

= 8⁸ × 8⁴ × 8² × 8¹

= 4 × 2 × 18 × 8

= 1152

1152 mod 23

23 × 50 = 1150

1152 − 1150

= 2

Therefore,

Bob computes

K = 2

---

### Verification

Alice's Shared Key = 2

Bob's Shared Key = 2

Therefore,

Shared Secret Key

K = 2

---

## Task 3.4(d)

An attacker can observe:

- p
- α
- A
- B

However, the attacker cannot easily compute the shared secret because doing so requires solving the **Discrete Logarithm Problem**, which is computationally difficult for large prime numbers.

When Diffie-Hellman is used without authentication, it is vulnerable to a **Man-in-the-Middle (MITM) Attack**. An attacker can establish separate keys with Alice and Bob and relay messages, making both parties believe they are communicating securely with each other.

---

# Task 3.5 – TLS, Firewalls, and OS Hardening

## Task 3.5(a)

### TLS Handshake

### Step 1 – Client Hello

The browser sends:

- Supported TLS versions
- Supported cipher suites
- Random number
- Server Name (SNI)

---

### Step 2 – Server Hello

The server sends:

- Selected TLS version
- Selected cipher suite
- Server certificate
- Server random number
- Public key information

The browser verifies the certificate using a trusted Certificate Authority (CA).

---

### Step 3 – Key Exchange

The client and server perform key exchange (typically using ECDHE in TLS 1.3) to derive a shared session key.

Both sides independently compute the same symmetric encryption key.

---

### Step 4 – Finished Messages

The client and server exchange encrypted "Finished" messages.

This confirms:

- Successful authentication
- Successful key exchange
- Secure communication channel established

At the end of the handshake:

- Both parties share the same symmetric session key.
- All subsequent communication is encrypted.

---

## Task 3.5(b)

### Hardware Firewall

Ports Allowed

- Port 80 (HTTP)
- Port 443 (HTTPS)

### Attack Prevented

The firewall blocks unauthorized incoming connections on other ports such as SSH (22), FTP (21), or database ports (3306, 5432), reducing the attack surface and helping prevent unauthorized remote access or exploitation of services that should not be exposed.

---

### Network IDS

An IDS can detect suspicious behavior that passes through allowed ports.

Example:

A SQL Injection attack sent through HTTPS (port 443).

The firewall allows HTTPS traffic because the port is permitted.

The IDS analyzes traffic patterns and alerts administrators about malicious payloads.

---

## Task 3.5(c)

### Four Linux OS Hardening Steps

### 1. Install Security Updates

Action:

Run

sudo apt update

sudo apt upgrade

This installs the latest security patches.

---

### 2. Disable Unnecessary Services

Action:

Disable services such as:

- FTP
- Telnet
- Unused web servers

Example:

sudo systemctl disable telnet

This reduces the attack surface.

---

### 3. Disable Direct Root Login

Action:

Edit

/etc/ssh/sshd_config

Set

PermitRootLogin no

Restart SSH.

This prevents attackers from logging in directly as root.

---

### 4. Configure Firewall

Action:

Enable UFW

Allow only:

- 80
- 443

Example

sudo ufw allow 80

sudo ufw allow 443

sudo ufw enable

This blocks unauthorized network access.

---

## Task 3.5(d)

### Difference 1 – Handshake Round Trips

TLS 1.2 generally requires two round trips to complete the handshake.

TLS 1.3 usually completes the handshake in one round trip.

Benefit:

Connection establishment is faster, reducing latency and improving user experience.

---

### Difference 2 – Forward Secrecy

TLS 1.3 requires ephemeral key exchange (such as ECDHE), providing forward secrecy by default.

TLS 1.2 allowed older key exchange methods, such as static RSA, which did not always provide forward secrecy.

Benefit:

Even if the server's long-term private key is compromised in the future, previously recorded encrypted sessions remain confidential because each session used a unique ephemeral key.

---

# Conclusion

Using HTTPS with TLS 1.3, Two-Factor Authentication, hashing for integrity, digital signatures for non-repudiation, firewalls, intrusion detection systems, Linux OS hardening, RSA encryption, and authenticated Diffie-Hellman key exchange significantly improves the security of SARS.

These measures protect:

- Confidentiality
- Integrity
- Availability
- Authentication
- Non-Repudiation

and provide secure communication between students and the university server.exponent **d**. Although the public key **(e, n)** is known to everyone, deriving **d** efficiently is considered infeasible for sufficiently large values of **n**, making RSA secure in practice.
