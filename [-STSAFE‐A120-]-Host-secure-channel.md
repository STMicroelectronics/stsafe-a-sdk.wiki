## STSAFE-A120 Host keys 

A unique couple of Host MAC key and Host cypher key can be established between the STSAFE-A120 device and its host processor.

This couple of keys can be used to restrict the access and execution of certain STSAFE-A commands to its Host only.  

<p align="center">
  <img width="574" height="290" alt="image" src="https://github.com/user-attachments/assets/1f453a64-5dbe-4d96-a31a-a309255b0607" />
</p>

The Host MAC key allows to compute Message Authentication Codes (MAC) ensuring both sender’s authenticity and message integrity (command or response).  
The MAC protects against malicious data injection on the communication line and is used as a condition to access Host key protected commands.  

The following interactions diagram shows a user NVM zone access with Host AC:

<p align="center">
  <img width="674" height="358" alt="image" src="https://github.com/user-attachments/assets/2fc6634d-a92a-4d33-93a9-41b7848a5c55" />
</p>

The Host Cipher key enforces the confidentiality of command/response messages exchanged between the STSAFE-A and its Host.  
The Host cypher key is used in complement of the Host MAC key that enforce authenticity and integrity of a message. 

<p align="center">
  <img width="574" height="290" alt="image" src="https://github.com/user-attachments/assets/4c9e6b1d-3c65-4c0d-8956-af8d3bf05a94" /></p>

Following diagram shows the processes and interactions required for executing a user NVM zone update command using Host AC with ciphering. 
 
<p align="center">
  <img width="569" height="582" alt="image" src="https://github.com/user-attachments/assets/63ca5294-1796-408c-8064-de2ec73ee542" />
</p>

## STSAFE-A120 Commands access conditions. 

The access conditions and encryption of the following STSAFE-A120 command set can be configured at STMicroelectronics Factory or on the field as one-time programable setting.  
Recommended settings is the following:

| Command | Host Authentication | Cmd encryption | Rsp encryption
|:-:|:-:|:-:|:-:|
| Echo | - | - | - |  
| Generate MAC | - | - | - |  
| Verify MAC | - | - | - | 
| Wrap local envelope | x | x | - |
| Unwrap local envelope | x | - | x |  
| Generate signature | - | - | - |   
| Establish key | x | - | x |   
| Encrypt | x | x | - |  
| Decrypt | x | - | x |   
| Generate random | - | - | - |  
| Decrement (AC configuration per zone) | - | - | - |  
| Read (AC configuration per zone) | - | - | - |  
| Update (AC configuration per zone) | - | - | - |  
| Generate key | - | - | - |   
| Get signature | - | - | - |    
| Verify signature | - | - | - |   
| Start hash | - | - | - |   
| Process hash | - | - | - |   
| Finish hash | - | - | - |   
| Start volatile KEK session | - | - | - |   
| Establish symmetric key | - | - | - |  
| Confirm symmetric keys | - | - | - |   
| Stop volatile KEK session | - | - | - |   
| Write host key plaintext | - | - | - |   
| Write host key wrapped | - | - | - |   
| Write symmetric key | - | - | - |   
| Write public key | - | - | - |   
| Generate ECDHE key | - | - | - |   
| Generate challenge| - | - | - |   
| Verify entity signature | - | - | - |  
| Derive keys | - | - | - |   
| Start encrypt | x | x | - |   
| Process encrypt | x | x | - |   
| Finish encrypt | x | x | - |   
| Start decrypt  | x | - | x |  
| Process decrypt | x | - | x |   
| Finish decrypt | x | - | x |   
| Write symmetric key plaintext | - | - | - |    
| Establish host key V2 | - | - | - |   
| Erase symmetric key slot | - | - | - |  

> **IMPORTANT:**  
> The SPL05 generic profile allows developers to set the command Access Condition once.  
> It is recommended to set the Command AC according to end-device application needs.  
> For STSAFE-A120 device evaluation purpose , it is recommended to use the "SPL05".

## Host keys provisioning options 

STSAFE-A120 devices are provided with empty Host keys slot.  
It is up to OEM to use one of the following pairing methods to provision/establish the host keys slot. 
- Write host Keys (plain text). 
- Write host Keys wrapped. 
- Write host Keys wrapped authenticated. 

### Write host Key (plain text). 

The Host keys can be sent in plain text by the Host to the STSAFE through the command “Write host key”.  
The following diagram illustrates the write host key (plain text) process: 

<p align="center">
  <img width="631" height="225" alt="image" src="https://github.com/user-attachments/assets/f7777be7-1b81-4863-aaa8-157ef7207eaf" />
</p>

> **IMPORTANT:**  
> This provisioning method is recommended only under a secure production environment or with test keys during STSAFE-A120 evaluation phase.  
> In a production context , it is recommended to randomize the host key on each Host STSAFE-A120 companion pair.  
> As illustrated in the interaction diagram below:

<p align="center">
  <img width="592" height="306" alt="image" src="https://github.com/user-attachments/assets/0615ff76-08b7-40fa-bc47-e97490a1f1e5" />
</p>

### Write host Key wrapped. 

Host keys can be sent by the Host to an STSAFE-A120  wrapped in a secure envelope.  
This envelope, composed of encrypted keys and a MAC, protects the Host keys during their transfer to the STSAFE-A device.

<p align="center">
  <img width="628" height="431" alt="image" src="https://github.com/user-attachments/assets/d84b855b-d864-4d7a-bbba-2cbafd9ab0f8" />
</p>

The key used to wrap and unwrap the envelope is called a Key Encryption Key (KEK).  
The KEK must be established between the Host and the STSAFE-A device prior to sending the “write host key wrapped” command to the STSAFE-A120 device.  
KEK establishment process is illustrated below . 

### Write host Key Wrapped Authenticated

This establishment can optionally be authenticated by verifying the Host authenticity during key exchange (asymmetric process). 

<p align="center">
  <img width="706" height="449" alt="image" src="https://github.com/user-attachments/assets/d72c5f6f-9b3b-4ce1-a55b-daa5b804a926" />
</p>

---

© 2025 STMicroelectronics – All rights reserved