The STSAFE-A120 is a dedicated secure element engineered to deliver robust, hardware-based identity and authentication for end devices.

By integrating the STSAFE-A120 into your design, each device is provisioned with a unique, tamper-resistant identity, ensuring that cryptographic keys and credentials are stored in a secure, isolated environment.

This permanent identity is protected against cloning and unauthorized extraction, forming the foundation for trusted device authentication in connected systems.

## Overview of Device Identity and Authentication

In today’s interconnected networks, reliably identifying and authenticating devices is essential for maintaining security and trust.  
The STSAFE-A120 addresses this requirement by securely storing cryptographic keys and credentials, enabling devices to prove their identity using strong cryptographic protocols.  
All sensitive operations are performed internally within the secure element, ensuring that private keys and credentials are never exposed to the main processor or external interfaces.

Devices equipped with the STSAFE-A120 can participate in challenge-response authentication protocols, interact securely with servers or cloud platforms, and prevent unauthorized access.  
Only devices with valid credentials can successfully authenticate, significantly enhancing the overall security posture of the system.

<p align="center">
  <img width="782" height="430" alt="image" src="https://github.com/user-attachments/assets/0f294744-6094-4c67-a404-32fc0c018409" />
</p>

The integration of STSAFE-A120 devices provides several key security benefits:

- **Hardware-based security:** All sensitive data, including cryptographic keys, are stored and managed within the STSAFE-A120 secure element, isolated from the main processor and system memory.  
  This isolation greatly reduces the attack surface and protects against software-based threats.
- **Attack resistance:** The device is engineered to resist a wide range of attacks, including physical tampering, side-channel analysis, and software exploits.  
  This ensures long-term protection of credentials and device integrity.
- **Secure key management:** Key pairs are generated, stored, and used exclusively inside the secure element.  
  Private keys never leave the device, minimizing the risk of compromise and unauthorized access.

Typical authentication use cases include:

- **Consumer electronics:** Protects against counterfeit devices and unauthorized access to services or data, ensuring only genuine products can interact with the ecosystem.
- **Industrial systems:** Verifies device authenticity for critical infrastructure, supporting secure operations, maintenance, and lifecycle management.
- **IoT devices:** Ensures only authenticated devices can connect to networks, preventing rogue device access and supporting secure onboarding.
- **Cloud services:** Enables secure device-to-cloud authentication, supporting scalable, reliable, and secure deployments in distributed environments.

## STSAFE-A120 Device Authentication Process

The STSAFE-A120 leverages Elliptic Curve Cryptography (ECC) for device authentication.  
Each device is provisioned with a unique ECC key pair: the private key remains securely stored inside the STSAFE-A120, while the public key can be distributed as needed.  
All ECC operations, including digital signature generation and verification, are performed within the secure element, ensuring that private keys are never exposed.

The following diagram illustrates the device authentication workflow using the Elliptic Curve Digital Signature Algorithm (ECDSA):

<p align="center">
    <img width="594" height="809" alt="image" src="https://github.com/user-attachments/assets/8d3eee0a-2750-4c5a-9411-5aa32d27baa3" />
</p>

ECC provides strong security with efficient key sizes, making it ideal for embedded and resource-constrained environments.  
For example, a 256-bit ECC key offers greater security than a 2048-bit RSA key, with lower computational and memory requirements.

A critical aspect of public key authentication is verifying that a public key is associated with an authorized device.  
This is achieved through certificates issued by trusted Certificate Authorities (CAs).  
Devices presenting public keys without valid certificates are not trusted.  
The diagram above demonstrates how certificate verification is integrated into the authentication process.

## STSAFE-A120 Private key table and leaf-certificate 

All STSAFE-A120 devices **Slot 0** are pre-provisioned by STMicroelectronics during device personalization.  
This slot contains a private key that is typically used as the device's **root or leaf private key**.
The private key in Slot 0 is associated with a **leaf certificate** that is pre-provisioned in the **user non-volatile memory (NVM) slot 0**.  
This setup enables the device to perform secure authentication and cryptographic operations tied to a trusted certificate chain.

See below the leaf-certificate of SPL05 generated by "STM STSAFE-A PROD CA 01" certificate authority:

<p align="center">
    <img width="904" height="640" alt="image" src="https://github.com/user-attachments/assets/6811dc42-c7ec-4c09-b373-3f0142162efc" />
</p>

Additional certificate can be added in specific custom perso profile or by host after generating a new key pair and building a certificate (ie. CSR to a certificate authority).  
Please refer to section [Private key table and leaf certificate(s)](https://github.com/STMicroelectronics/STSAFE-A120_examples/wiki/%5B-STSAFE-A120-%5D-Private-key-table) for more details on STSAFE-A120 keypairs and certificate pre-provisioning/provisioning capabilities.

## Related examples

The following examples illustrates the End-device authentication process using STSAFE-A120 secure element:

- [STSAFE-A120 Device authentication example](https://github.com/STMicroelectronics/STSAFE-A120_examples/wiki/%5B-Example-%5D-Device-authentication)
- [STSAFE-A120 Device authentication Multi-steps example](https://github.com/STMicroelectronics/STSAFE-A120_examples/wiki/%5B-Example-%5D-Multi%E2%80%90step-device-authentication)

---

© 2025 STMicroelectronics – All rights reserved
