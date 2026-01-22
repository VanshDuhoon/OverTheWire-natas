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