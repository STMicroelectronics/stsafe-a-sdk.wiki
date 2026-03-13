## STSAFE-A120 Host keys 

A unique couple of Host MAC key and Host cypher key can be established between the STSAFE-A120 device and its host processor.

This couple of keys can be used to restrict the access and execution of certain STSAFE-A commands to its Host only.  

<div align="center">
    <img src="./Product-_-Host secure channel/Host_MAC_key.png" alt="Host MAC key" />
</div>

The Host MAC key allows to compute Message Authentication Codes (MAC) ensuring both sender’s authenticity and message integrity (command or response).  
The MAC protects against malicious data injection on the communication line and is used as a condition to access Host key protected commands.  

The following interactions diagram shows a user NVM zone access with Host AC:

<div align="center">
    <img src="./Product-_-Host secure channel/image.png" alt="Host NVM zone access" />
</div>

The Host Cipher key enforces the confidentiality of command/response messages exchanged between the STSAFE-A and its Host.  
The Host cypher key is used in complement of the Host MAC key that enforce authenticity and integrity of a message. 

<div align="center">
    <img src="./Product-_-Host secure channel/Host_Cypher_key.png" alt="Host Cypher key" />
</div>

Following diagram shows the processes and interactions required for executing a user NVM zone update command using Host AC with ciphering. 
 
<div align="center">
    <img src="./Product-_-Host secure channel/image-1.png" alt="NVM zone update command" />
</div>

## STSAFE-A120 Commands access conditions. 

The access conditions and encryption of the following STSAFE-A120 command set can be configured at STMicroelectronics Factory or on the field as one-time programable setting.  
Recommended settings is the following:

| Command | Host Authentication | Cmd encryption | Rsp encryption
|:_-:|:_-:|:_-:|:_-:|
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

<div align="center">
    <img src="./Product-_-Host secure channel/image-2.png" alt="Write host key plain text" />
</div>

> **IMPORTANT:**  
> This provisioning method is recommended only under a secure production environment or with test keys during STSAFE-A120 evaluation phase.  
> In a production context , it is recommended to randomize the host key on each Host STSAFE-A120 companion pair.  
> As illustrated in the interaction diagram below:

<div align="center">
    <img src="./Product-_-Host secure channel/image-3.png" alt="Host key randomization" />
</div>

### Write host Key wrapped. 

Host keys can be sent by the Host to an STSAFE-A120  wrapped in a secure envelope.  
This envelope, composed of encrypted keys and a MAC, protects the Host keys during their transfer to the STSAFE-A device.

<div align="center">
    <img src="./Product-_-Host secure channel/image-4.png" alt="Write host key wrapped" />
</div>

The key used to wrap and unwrap the envelope is called a Key Encryption Key (KEK).  
The KEK must be established between the Host and the STSAFE-A device prior to sending the “write host key wrapped” command to the STSAFE-A120 device.  
KEK establishment process is illustrated below . 

### Write host Key Wrapped Authenticated

This establishment can optionally be authenticated by verifying the Host authenticity during key exchange (asymmetric process). 

<div align="center">
    <img src="./Product-_-Host secure channel/image-5.png" alt="Write host key wrapped authenticated" />
</div>

_-

© 2025 STMicroelectronics – All rights reserved