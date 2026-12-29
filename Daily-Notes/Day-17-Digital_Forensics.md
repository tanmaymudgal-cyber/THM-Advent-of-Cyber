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

<ins>File Types:</ins>
  - JPEG Image:
    - Magic bytes: FF D8 FF
    - Readable Marker: JFIF / Exif
  - PNG Image:
    - Magic bytes: 89 50 4E 47
    - Readable Marker: PNG
  - PDF Document:
    - Magic bytes: 25 50 44 46
    - Readable Marker: %PDF
  - ZIP Archive:
    - Magic bytes: 504B 03 04
    - Readable Marker: PK

- Attackers damage the magic bytes to make every program fail to recognise it and refuse to run it, even though the data is perfectly intact inside it.
- Investigators restore the signature and find what the file really is.


<ins>2 ways to identify the file:</ins>
  1. Sometimes the attackers only damage a part of the signature and a few of the original magic bytes survive. They can be matched and identified as the file type.
  2. If the attacker wipes the whole signature, the file can be identified using the readable marker. The full signature can then be restored.

<ins>**Commands**</ins>
1. **file suspect_file** -> returns the type of the file after inspecting its contents.
   - Output *data* means that the file has been tampered with and the type is not clearly recognisable
2. **xxd suspect_file | head -2** -> displays a file as raw hexadecimal on the left and any readable text on the right.
  - Used by investigators to inspect the contents of the file byte by byte.
3. **hexedit file_suspect** -> A hex editor that allows viewing and direct editing of the individual bytes of a file.
  - Investigators use it to inspect and reconstruct the files.



#### Metadata
- A file carries a lot of hidden info about itself called **metadata**, which simply means data about data.
- Eg: For pictures, it can include the exact time, device and even the location at which it was captured.
- For photos, the metadata is stored in a standard called **EXIF** (Exchange Image File Format), which the cameras and phones write to automatically.

- To read the metadata, there exists a standard investigative tool called **exiftool**.
  - It reads and displays the hidden metadata inside a file and is used to establish timelines and even place a suspect at a scene.
  - <ins>Syntax:</ins>
    - **exiftool photo.jpg**
    - Asking for a specific field:
      - **-DateTimeOriginal, -GPSPosition**
      - Most of the maps won't accept the output format of the location. To get a ready-to-paste output, use **-c " %.6f "**
   

#### Hidden Data
- Every file is a long stream of bytes. Therefore, every file can be hidden inside another innocent-looking file or a photo.

<ins>Tools:</ins>
1. **strings** -> scans through a file's raw bytes and prints any readable text formed.
  - Syntax:
    - **strings image.jpg**
2. **binwalk** -> to confirm whether a file is hidden inside the file
  - Syntax:
    - **binwalk image.jpg**
  - TIFF is part of the photo file's own metadata
3. **unzip** -> too unzip the files found nested
  - Syntax:
    - **unzip image.jpg** or **unzip -P password image.jpg** (for encrypted files)




 
-----
### Things to revisit
- Magic bytes
- Metadata
- Hidden data nested within an innocent-looking file
