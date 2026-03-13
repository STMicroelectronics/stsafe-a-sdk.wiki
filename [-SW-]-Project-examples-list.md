Following applicative examples are available in the package to illustrate applicative usage of STMicroelectronics' STSAFE-A120 secure elements.

Some examples configure the STSAFE-A120 according to a typical configuration for field usage.  
They're listed according to hierarchical execution.

- 0: Template ((No dependency)
  - [Project template](https://github.st.com/STInternal-CS-Authentication/STSAFE-A120_examples_internal/wiki/%5B-Example-%5D-Project-template)
- 1: Examples without dependency
  - [Echo loop](https://github.st.com/STInternal-CS-Authentication/STSAFE-A120_examples_internal/wiki/%5B-Example-%5D-Echo-loop)
  - [Random number generation](https://github.st.com/STInternal-CS-Authentication/STSAFE-A120_examples_internal/wiki/%5B-Example-%5D-Random-number-generation)
  - [NIST-P256 Key pair generation](https://github.st.com/STInternal-CS-Authentication/STSAFE-A120_examples_internal/wiki/%5B-Example-%5D-Key-pair-generation-NIST%E2%80%90P256)
  - [NIST-P521 Key pair generation](https://github.st.com/STInternal-CS-Authentication/STSAFE-A120_examples_internal/wiki/%5B-Example-%5D-Key-pair-generation-NIST%E2%80%90P521)
  - [BRAINPOOL-P512 Key pair generation](https://github.st.com/STInternal-CS-Authentication/STSAFE-A120_examples_internal/wiki/%5B-Example-%5D-Key-pair-generation-BRAINPOOL%E2%80%90P512)
  - [EDWARDS-25519 Key pair generation](https://github.st.com/STInternal-CS-Authentication/STSAFE-A120_examples_internal/wiki/%5B-Example-%5D-Key-pair-generation-EDWARDS%E2%80%9025519)
  - [Secure data storage zone access](https://github.st.com/STInternal-CS-Authentication/STSAFE-A120_examples_internal/wiki/%5B-Example-%5D-secure-data-storage-zone-access)
  - [Secure data storage counter access](https://github.st.com/STInternal-CS-Authentication/STSAFE-A120_examples_internal/wiki/%5B-Example-%5D-Secure-data-storage-counter-access)
  - [Hash](https://github.st.com/STInternal-CS-Authentication/STSAFE-A120_examples_internal/wiki/%5B-Example-%5D-Hash)
  - [Device authentication](https://github.st.com/STInternal-CS-Authentication/STSAFE-A120_examples_internal/wiki/%5B-Example-%5D-Device-authentication)
  - [Multi-step device authentication](https://github.st.com/STInternal-CS-Authentication/STSAFE-A120_examples_internal/wiki/%5B-Example-%5D-Multi%E2%80%90step-device-authentication)
- 2: Configuration examples without any dependency
  - [Host key provisioning](https://github.st.com/STInternal-CS-Authentication/STSAFE-A120_examples_internal/wiki/%5B-Example-%5D-Host-key-provisioning)
  - [Host key provisioning (Wrapped)](https://github.st.com/STInternal-CS-Authentication/STSAFE-A120_examples_internal/wiki/%5B-Example-%5D-Host-key-provisioning-(wrapped))
  - [Command Access Condition provisioning](https://github.st.com/STInternal-CS-Authentication/STSAFE-A120_examples_internal/wiki/%5B-Example-%5D-Command-Access-Condition-Provisioning)
- 3: Examples with group 2 dependency
  - [Secret or key wrapping](https://github.st.com/STInternal-CS-Authentication/STSAFE-A120_examples_internal/wiki/%5B-Example-%5D-Secret-or-key-wrapping)
  - [ECDH](https://github.st.com/STInternal-CS-Authentication/STSAFE-A120_examples_internal/wiki/%5B-Example-%5D-ECDH)
- 4: Configuration examples without any dependency
  - [Symmetric key provisioning control fields](https://github.st.com/STInternal-CS-Authentication/STSAFE-A120_examples_internal/wiki/%5B-Example-%5D-Symmetric-key-provisioning-control-fields)
- 5: Examples with dependency of groups 2 & 4  
  - [Symmetric key establishment AES-128 CMAC](https://github.st.com/STInternal-CS-Authentication/STSAFE-A120_examples_internal/wiki/%5B-Example-%5D-Symmetric-key-establishment-AES%E2%80%90128-CMAC)
  - [Symmetric key establishment AES-256 CCM](https://github.st.com/STInternal-CS-Authentication/STSAFE-A120_examples_internal/wiki/%5B-Example-%5D-Symmetric-key-establishment-AES%E2%80%90256-CCM)
  - [Symmetric Key Management AES-128 CMAC](https://github.st.com/STInternal-CS-Authentication/STSAFE-A120_examples_internal/wiki/%5B-Example-%5D-Symmetric-key-management-AES%E2%80%90128-CMAC)
  - [Symmetric Key Management AES-256 CCM](https://github.st.com/STInternal-CS-Authentication/STSAFE-A120_examples_internal/wiki/%5B-Example-%5D-Symmetric-key-management-AES%E2%80%90256-CCM)
  - [Wrapped Symmetric Key Provisioning - AES-128 CMAC](https://github.st.com/STInternal-CS-Authentication/STSAFE-A120_examples_internal/wiki/%5B-Example-%5D-Wrapped-symmetric-key-provisioning-AES%E2%80%90128-CMAC)
  - [Wrapped Symmetric Key Provisioning - AES-256 CCM*](https://github.st.com/STInternal-CS-Authentication/STSAFE-A120_examples_internal/wiki/%5B-Example-%5D-Wrapped-symmetric-key-provisioning-AES%E2%80%90256-CCM)