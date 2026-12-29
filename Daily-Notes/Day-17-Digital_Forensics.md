# Day 17 — Digital Forensics

### Objectives:
- Understand how a computer really identifies a file, and why a file can appear "broken"
- Repair a corrupted file by hand and open it
- Read the hidden information a file remembers about itself
- Uncover and extract data secretly hidden inside a file
### Commands


---
### What I learned
- **Digital forensics** is the art of examining a file to look for possible evidence and determine what happened.

- When attackers want to hide the contents of a file, the simplest thing to do is to **corrupt** it.
- A corrupted file refuses to open and seems like junk.

- There are several ways that an attacker can corrupt a file:
  - Tampering with the bytes deep inside it
  - Damaging the *magic bytes* at the start (most common)

#### Files
- Names and extensions are just labels
- Tools read the very first few bytes of the file, which contain a hidden signature called **magic bytes or file signature**.
- Every file begins with its own unique file signature. This helps investigators identify a file regardless of what its label says.

| File Type |	Magic Bytes (Hex)	| Readable Marker |
| ... | ... | ... |
| JPEG image |	FF D8 FF |	JFIF / Exif |
| PNG image	| 89 50 4E 47 |	PNG |
| PDF document	| 25 50 44 46 |	%PDF |
| ZIP archive |	50 4B 03 04	| PK |


 
-----
### Things to revisit
- 
