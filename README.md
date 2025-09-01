# Malicious-Electron-Application

## Objective

To perform static and dynamic malware analysis on binaries extracted from a suspected phishing campaign that delivered fake discount coupons, with the goal of identifying the malware’s functionality, persistence mechanisms, and potential impact.

### Skills Learned

- Unpacking Electron Applications
- Identifying Insecure Configurations dealing with nodejs 
- Reverse Engineering Obfuscated JavaScript
- Shellcode Execution in V8
- C2 & traffic Analysis

### Tools Used

- Electron ASAR Tools, used npx @electron/asar extract to unpack app.asar and access hidden malicious scripts.
- Network analysis tools (such as Wireshark) for capturing and examining network traffic.
- Visual Studio Code, for review and custom python script. 

## Steps

<img width="593" height="195" alt="image" src="https://github.com/user-attachments/assets/8ece8a98-b8c4-45b9-a966-1548f2741023" />

*Ref 1: code within the javascript*

As you can see from ref 1, nodeintergration: True which means that it allows the renderer (web content) to call Node.js APIs directly, turning any XSS into RCE.

<img width="236" height="143" alt="image" src="https://github.com/user-attachments/assets/6d0e95fb-8aea-4b90-bbca-70c6d1b24d5a" />

*Ref 2: via Http and port 80 *

<img width="1057" height="315" alt="image" src="https://github.com/user-attachments/assets/2966de4d-f1a7-41e0-a125-e1f4e3103221" />

*Ref 3: Found a entry in wireshark that capture the data that was sent by filtering through http *

From ref 3, this data that was uncover from wireshark is actually the key used to encrypt the payload. so now, by using this key, I will decrypt the payload. 

<img width="541" height="337" alt="image" src="https://github.com/user-attachments/assets/fc68cdc2-16c3-4468-9634-91a4ccb5f505" />

*Ref 4: Encrypting the payload *

<img width="956" height="34" alt="image" src="https://github.com/user-attachments/assets/27fc7318-aa36-4153-a138-41e968048de6" />

<img width="443" height="475" alt="image" src="https://github.com/user-attachments/assets/bd5a8389-65d3-43e8-b2e9-478caa237f66" />

*Ref 4: Recover the payload via using the custom script *


