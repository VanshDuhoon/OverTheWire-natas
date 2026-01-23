## Level 1: Bypassing Right-Click
### Objective: 
View source code when right-click is disabled.

### Constraint:
A JavaScript popup blocks the context menu.

### Method: 
Used keyboard shortcut Ctrl + U (or view-source: in URL) to view the source.

### Findings: 
Password found in comments again.

---

## Level 2: Insecure Directory Listing

### Objective: 
Find a hidden file not linked on the main page.

### Observation: 
The page loads an image from files/pixel.png.

### Method: 
Navigated to the /files/ directory manually.

### Vulnerability: 
The server allowed listing all files in the directory.

### Result: 
Found users.txt containing the password.

---

## Level 3: Robots.txt Leak

### Objective: 
Find a secret folder hidden from search engines.

### Method: 
Checked http://natas3.natas.labs.overthewire.org/robots.txt.

### Findings: 
The file contained Disallow: /s3cr3t/.

### Action: 
Navigated to /s3cr3t/ and found users.txt.

---

## Level 4: HTTP Referer Spoofing

### Objective: 
Trick the server into thinking we are visiting from Natas 5.

### Concept: 
The server checks the Referer header to authorize access.

### Tool: 
Used curl to manipulate HTTP headers.

### Command:

```bash

# -u for authentication, --referer to spoof the source
curl -u natas4:<PASSWORD> [http://natas4.natas.labs.overthewire.org/index.php](http://natas4.natas.labs.overthewire.org/index.php) --referer "[http://natas5.natas.labs.overthewire.org/](http://natas5.natas.labs.overthewire.org/)"
```
---

## Level 5: Cookie Manipulation

### Objective: 
Bypass authentication by modifying browser cookies.

### Observation: 
Access denied saying "You are not logged in".

### Method: 
Inspected cookies using Developer Tools (F12).

### Vulnerability: 
Found a cookie loggedin=0.

### Action: 
Changed the cookie value to loggedin=1 and refreshed.

### Alternative (Terminal):

```bash

curl -u natas5:<PASSWORD> [http://natas5.natas.labs.overthewire.org/index.php](http://natas5.natas.labs.overthewire.org/index.php) --cookie "loggedin=1"
```

##  Level 6: Server-Side Includes
### Objective:
Retrieve a secret stored in a separate backend file.
### Observation:
The source code contains `include "includes/secret.inc";`.
### Vulnerability:
The path to the included file is visible and accessible via the browser.
### Method:
Manually navigated to the file path to read its raw content.
### URL Path: 
```text
/includes/secret.inc
```
### Result:
Found the variable $secret containing the required string to pass the login check.

---

## Level 7: Local File Inclusion (LFI)
### Objective:
exploit a vulnerable input parameter to read the password file.

### Observation: 
The website uses index.php?page=home to load content.

### Vulnerability: 
LFI (Local File Inclusion). The server does not validate the file path input, allowing access to system files.

### Target File: 
/etc/natas_webpass/natas8 (Standard OverTheWire password location).

### Payload (URL):

Plaintext
[http://natas7.natas.labs.overthewire.org/index.php?page=/etc/natas_webpass/natas8](http://natas7.natas.labs.overthewire.org/index.php?page=/etc/natas_webpass/natas8)
### Result: 
The server displayed the contents of the password file on the page.

---

## Level 8: Reverse Engineering (Encoding)
### Objective: 
Decrypt an encoded secret string found in the source code.

### Analysis: 
The PHP code used a specific encoding sequence:

base64_encode()

strrev() (Reverse string)

bin2hex()

### Method: 
Created a Python script to reverse these operations in order: hex2bin -> reverse -> base64_decode.

Script: Used natas8_decoder.py (see repository files) to retrieve the original secret.

---

## Level 9: Command Injection
### Objective: 
Inject a shell command into a search utility to read the password file.

### Vulnerability: 
The application uses passthru("grep -i $key dictionary.txt") without sanitizing the $key input.

### Concept: 
Using the semicolon ; operator to terminate the grep command and execute a new command.

### Payload:

```bash
; cat /etc/natas_webpass/natas10
``` 
### Result: 
The server executed the injected cat command and printed the password for Level 10.