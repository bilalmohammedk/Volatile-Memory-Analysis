# Volatile Memory Forensics Using Volatility & Ghidra

## Project Overview

This project demonstrates a forensic investigation of a Windows memory dump using **Volatility**, **Binwalk**, and **Ghidra**. The objective was to analyze the memory image, identify interesting artifacts, locate a hidden file stored in memory, recover it, and analyze its contents using standard digital forensic techniques. 

---

## Tools Used

* Volatility Framework
* Binwalk
* Ghidra
* Linux Terminal
* `strings`
* `grep`

---

## Objectives

* Perform static analysis of a memory image.
* Extract useful strings and metadata.
* Identify user activity and file paths.
* Determine the operating system profile.
* Recover a deleted or hidden file from memory.
* Analyze the recovered file.

---

## Analysis Workflow

### 1. Initial Memory Inspection

The investigation started by inspecting the memory image using Binwalk and extracting printable strings.

Commands used:

```bash
binwalk mem.raw

strings mem.raw > result.txt

grep -i "flag" result.txt
```

This initial analysis revealed several useful artifacts, including:

* References to a file named `flag.txt`
* The Windows user **Administrator**
* Full file path information

These indicators suggested that the target file was still present within the memory image. 

---

### 2. Static Analysis with Ghidra

The memory image was further inspected using Ghidra.

The analysis focused on:

* Defined strings
* Embedded text
* User-related information
* Configuration strings
* Network-related artifacts

Additional strings referencing services such as **Telnet** were discovered during this phase, demonstrating how static analysis can reveal valuable forensic artifacts. 

---

### 3. Memory Profile Identification

Before extracting files, the correct Windows profile was identified using the Volatility Framework.

Example command:

```bash
python2 vol.py imageinfo -f mem.raw
```

or

```bash
python2 vol.py kdbgscan -f mem.raw
```

The analysis identified the appropriate Windows profile required for subsequent forensic plugins. 

---

### 4. Searching for Files in Memory

After selecting the correct profile, Volatility's file scanning plugin was used to locate the target file within memory.

Example:

```bash
python2 vol.py -f mem.raw --profile=<PROFILE> filescan
```

The scan successfully identified the location of the target file in memory. 

---

### 5. File Recovery

The recovered file object was extracted from the memory image using Volatility's dump functionality.

Example:

```bash
python2 vol.py -f mem.raw --profile=<PROFILE> dumpfiles
```

The extracted file was then examined locally for further analysis. 

---

### 6. Content Analysis

After recovery, the extracted file contained encoded data.

The contents were inspected and decoded to reveal the final information stored within the recovered file, demonstrating a complete forensic recovery workflow from acquisition through artifact analysis. 

---

## Findings

During the investigation, several useful forensic artifacts were identified:

* Windows user information
* File path references
* Embedded strings
* Network-related artifacts
* Hidden file references
* Successfully recovered file from volatile memory
* Decoded recovered content

These findings demonstrate how valuable evidence can remain accessible within RAM after normal system activity.

---

## Skills Practiced

* Memory Forensics
* Digital Forensics
* Incident Response
* Volatility Framework
* Windows Memory Analysis
* Static Analysis
* Binary Inspection
* File Recovery
* Artifact Extraction
* String Analysis

---

## Lessons Learned

This project reinforced several important forensic concepts:

* Valuable evidence often exists only in volatile memory.
* Initial string analysis can quickly identify useful investigative leads.
* Selecting the correct operating system profile is essential for successful Volatility analysis.
* Memory images can contain deleted or otherwise inaccessible files.
* Combining multiple tools provides a more complete understanding of the evidence.

---

## Future Improvements

* Analyze running processes (`pslist`, `pstree`)
* Investigate network connections (`netscan`)
* Examine command history (`cmdscan`, `consoles`)
* Extract registry hives
* Build a full forensic timeline
* Detect malware persistence mechanisms

---

## Repository Topics

memory-forensics
volatility
volatility3
digital-forensics
incident-response
windows-memory
ghidra
binwalk
malware-analysis
cybersecurity
```


