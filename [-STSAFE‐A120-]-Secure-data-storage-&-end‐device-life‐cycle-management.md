
The STSAFE-A120 secure element is a highly integrated, hardware-based solution specifically designed to meet the security requirements of embedded systems.

By leveraging its tamper-resistant architecture, the STSAFE-A120 provides a secure environment for the storage and management of sensitive assets, such as cryptographic secrets, device configuration parameters, and usage records.

This isolation of critical data within the secure element ensures robust protection against unauthorized access, extraction, or manipulation, thereby enhancing the overall trustworthiness of the device.

![Drill_read_zone_1](https://github.st.com/user-attachments/assets/20c8fb7e-bd9e-4db4-abe2-1071b9e2f413)

![battery_charger_decrement_zone](https://github.st.com/user-attachments/assets/3a40e6f5-cb6d-49bd-8132-72e09d133e1a)

The integration of STSAFE-A120 devices provides several key security benefits:

- **Tamper-Resistant Hardware:**  
    The STSAFE-A120 incorporates advanced countermeasures against both physical and logical attacks.  
    Its secure architecture is engineered to withstand invasive and non-invasive threats, ensuring that sensitive information remains protected throughout the device’s lifecycle.

- **Monotonic Counters and Secure Memory:**  
    Integrated monotonic counters and secure memory blocks enable reliable tracking of device usage events.  
    These counters are designed to prevent rollback or tampering attempts, supporting accurate monitoring of operational cycles, consumable usage, or maintenance events.

- **Secure Messaging Protocols:**  
    The device supports secure messaging protocols that authenticate and encrypt communications between the host microcontroller and the secure element.  
    This ensures both data integrity and confidentiality, protecting against eavesdropping and command injection.

- **Flexible User-NVM Zones:**  
    Up to 16 kBytes of User-NVM memory can be partitioned into multiple logical zones.  
    Each zone can be configured with customizable access conditions and optional counter functionality, allowing for granular control over data storage and access rights.

The STSAFE-A120’s flexible User-NVM zones provide original equipment manufacturers (OEMs) with the capability to securely store and monitor a wide variety of end-device information, including but not limited to:

- **One-Time Programmable Information:**  
    - Product configuration  
    - Calibration data  
    - Product version  
    - Regional information  

- **Device Lifecycle Information:**  
    - Production date and flow  
    - Quality logs  
    - Servicing records  

- **Usage Control:**  
    - Prevention of unwanted excessive use of the device  
    - Limitation of accessory usage via one-way counters  

Monitoring device usage is essential for several reasons, including brand protection, product traceability, mitigation of gray market activities, and enforcement of quality and safety standards.  
The STSAFE-A120 enables OEMs to implement these controls in a secure and auditable manner.

> **IMPORTANT:**  
> Host key provisioning and secure session enablement are prerequisites for secure access to the STSAFE-A120 User-NVM.  
> Refer to the relevant section for further details on establishing secure communication channels.

## STSAFE-A120 User-NVM Partitioning

The STSAFE-A120 device features up to 16 kBytes of physical User-NVM memory, which is intended for storing customer digital assets and monitoring end-application usage.  
This memory is partitioned into logical zones, as defined in the chip personalization profile during manufacturing at the STMicroelectronics factory.

Below is an extract from the [STSAFE-A120 SPL05 Generic sample profile description](https://www.st.com/resource/en/application_note/an6053-stsafea120-spl05-generic-sample-profile-description-stmicroelectronics.pdf), illustrating device User-NVM partitioning:

![SPL05_User_NVM_Partitioning](https://github.st.com/user-attachments/assets/e4bb7293-a206-47d5-86c5-d1fbd411d20a)

![SPL05_User_NVM_Partitioning_ext](https://github.st.com/user-attachments/assets/cb954ac1-a8ca-4682-b8ee-dad38f562f45)

> **Note:**  
> STSAFE-A120 User-NVM can be pre-provisioned with custom partitioning data that are part of a static personalization profile defining the number of zones, their sizes, and the presence of one-way counters.  
> This profile is defined per customer and loaded at the STMicroelectronics Secure Factory . this profile cannot be changed post-manufacturing.

### Types of User-NVM Zones

The STSAFE-A120 supports two primary types of User-NVM zones:

- **Zone without Counter:**  
    These are standard data storage zones, suitable for storing configuration data, logs, or other information that does not require usage tracking.

- **Zone with Counter:**  
    These zones are equipped with a monotonic counter, enabling secure tracking of usage events.  
    Counters are ideal for applications such as consumable management, warranty enforcement, or access limitation.

Each zone is uniquely addressable and can be accessed via Read, Update, and Increment commands, depending on its configuration.

## STSAFE-A120 User-NVM Data Zones

User-NVM Data Zones are memory blocks accessible by the host processor using Read and Update commands.  
These zones are suitable for storing configuration data, logs, and other non-counter information.  
Following diagram shows the interaction performed between Host processor and STSAFE-A120 when reading and updating a zone. 

![image](https://github.st.com/user-attachments/assets/64d7ade2-0797-4ec0-8c0f-0500d1a00ea6)


When updating a zone, atomicity can be requested to ensure data integrity.  
If a power failure interrupts command processing, atomicity guarantees that the update is either fully completed or not performed at all, preventing partial writes and data corruption.

## STSAFE-A120 User NVM Counter Zones

Counter Zones consist of a 4-byte monotonic counter and an associated data block:

| Counter | Associated Data | 
| :---: | :---: |
| (4-Byte) | (optional; n-bytes) |

The counter is initialized according to the device personalization profile.  
The decrement command reduces the counter by a specified amount and can optionally update the associated data.  
Associated data can be used to record information about each decrement event, such as the date or the triggering event.  
All decrement operations are atomic, ensuring data consistency even in the event of power loss.

The following diagram shows the interaction performed between Host processor and STSAFE-A120 when reading and decrementing a User-NVM counter zone. 

![image](https://github.st.com/user-attachments/assets/baa9038a-da53-4d22-95d3-557a855d6d00)

## User NVM Zones Access Conditions

Each zone is protected by two distinct access conditions (AC):

- **Read AC:** Governs access to the Read command.
- **Update AC:** Governs access to Update and Decrement commands.

The possible values for these access conditions are:

| AC Name | AC Value | Description |
| :---: | :---: | :--- |
| Always  | 000b | Access is always granted. |
| Host  | 001b | Access restricted to hosts with a valid host key. |
| Never  | Other | Access is never granted. |

> **Note:**  
> Access conditions are sorted by increasing strictness.  
> Each zone’s AC change right attribute indicates whether its access conditions can be changed to a stricter value.

| Applicative Zone Type | Read AC | Update/Decrement AC | 
| :--- | :---: | :---: |
| Access free zone | Always  | Always |  
| Host data/counter zone  | Always | Host |  
| Host reserved memory zone | Host | Host |  
| Non Updatable zone | Always | Never | 
| Terminated zone | Never | Never | 


when AC is set to "Host" , interactions Message Authentication Codes (MAC) ensure authenticity and integrity of commands and responses, protecting against malicious data injection during updates.  
The following diagram shows the interaction performed between Host processor and STSAFE-A120 when updating a User-NVM data zone through host authenticated channel. 

![image](https://github.st.com/user-attachments/assets/77ac78d6-d2b3-467e-9a77-2d62f1de2340)

On top of Zone Access condition, Host key encryption can be enabled at the User-NVM command level (read/update/decrement).  
Enabling this option allows to encrypt the exchanges performed between Host and STSAFE-A120.  
The following diagram shows the interaction performed between Host processor and STSAFE-A120 when updating a User-NVM data zone through host secure channel. 

![image](https://github.st.com/user-attachments/assets/6382866f-8209-4400-8a0a-792787c36dae)

> **IMPORTANT:**  
> In STSAFE-A120, Host key encryption can be enabled at the command level (read/update/decrement), not at the zone level.  
> When enabled, encryption applies to all zones.

## Related examples

The following examples illustrates the use of STSAFE-A120 for End-Device Secure Storage and Usage Monitoring

- [STSAFE-A120 Secure Data Storage Counter Access Example](#STSAFE-A120_secure_data_storage_counter_accesses)
- [STSAFE-A120_secure_data_storage_zone_accesses](#STSAFE-A120_secure_data_storage_zone_accesses)

---

© 2025 STMicroelectronics – All rights reserved

