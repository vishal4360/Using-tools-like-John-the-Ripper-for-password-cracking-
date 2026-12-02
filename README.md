# Using-tools-like-John-the-Ripper-for-password-cracking
## AIM:
To crack password hashes using John the Ripper in Kali Linux.
## REQUIREMENTS:
- **Operating System:** Kali Linux / Ubuntu / Windows (with JtR binaries)
- **Tools:**
    - John the Ripper (Community/Pro version)
    - Hash generating tools (e.g., openssl, unshadow)
- **Test Data:**
    - /etc/shadow file (Linux hashed passwords)
    - Custom password-protected file (ZIP, RAR, etc.)
## ARCHITECTURE DIAGRAM:
```mermaid
flowchart TD
    A[Password Protected File / Hash] --> B[John the Ripper]
    B --> C[Select Attack Mode: Dictionary or Brute Force]
    C --> D[Load Wordlist / Charset Rules]
    D --> E[Password Cracking Process]
    E --> F[Recovered Passwords]
```
## DESIGN STEPS:
### Step 1: Install John the Ripper
```bash
sudo apt update
sudo apt install john -y
```

### Step 2: Prepare Hash File
- Extract hashes (Linux example):
```
unshadow /etc/passwd /etc/shadow > myhashes.txt
```
- For a ZIP file:
```
zip2john secret.zip > ziphash.txt
```
### Step 3: Run John the Ripper
- Dictionary Attack:
```
john --wordlist=/usr/share/wordlists/rockyou.txt myhashes.txt
```
- Brute Force (Incremental Mode):
```
john --incremental myhashes.txt
```
### Step 4: Show Cracked Passwords
```
john --show myhashes.txt
```
## PROGRAM:
1. **Hash Extraction** – Obtain password hashes from system files or encrypted archives.
2. **Attack Mode Selection** – Choose between dictionary, brute force, or hybrid.
3. **Cracking Phase** – John the Ripper runs through candidate passwords.
4. **Password Recovery** – Successfully cracked passwords are displayed.

## OUTPUT:
Cracked Passwords from Hash File

<img width="942" height="536" alt="image" src="https://github.com/user-attachments/assets/2ba09de1-e9b5-4494-89e3-5495e518b1da" />

Create a txt file


<img width="516" height="328" alt="image" src="https://github.com/user-attachments/assets/e4ac9eac-96eb-457c-93e5-05141848b979" />



<img width="670" height="512" alt="image" src="https://github.com/user-attachments/assets/d007b647-e62a-4bc4-a8f1-af6f56c35a8d" />

Create a Password-Protected ZIP File


<img width="385" height="245" alt="image" src="https://github.com/user-attachments/assets/b678a9fe-100d-46c9-b799-6c11a2c58dfa" />

Open John-The-Ripper Tool


<img width="506" height="295" alt="image" src="https://github.com/user-attachments/assets/08fb8e80-a8d8-44d2-b809-c7722b1d508c" />

<img width="1287" height="221" alt="image" src="https://github.com/user-attachments/assets/39dfdae9-244b-4ee5-8611-0075fb7e3158" />

Generate Hash Using zip2john


<img width="1100" height="69" alt="image" src="https://github.com/user-attachments/assets/dd189566-ce14-41b1-909a-1d432ecbf020" />


cat hash.txt


<img width="1760" height="64" alt="image" src="https://github.com/user-attachments/assets/655f3334-1484-4f0e-abe8-6c0481410d2c" />

<img width="339" height="66" alt="image" src="https://github.com/user-attachments/assets/01cd3f5a-3699-4514-b66f-24898b5c2a42" />


## RESULT:
The password hashes were successfully cracked using John the Ripper.

