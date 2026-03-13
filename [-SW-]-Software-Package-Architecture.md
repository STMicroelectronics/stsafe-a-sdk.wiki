The STSAFE-A120 example package offers developers a collection of applicative examples demonstrating the use of the STSAFE-A120 secure element product line from STMicroelectronics.

These examples can serve as software reference implementations for integrating STSAFE-A devices on host microcontroller platforms. 

## Software package content 

The software package includes a set of drivers, middleware, and examples for STM32L452RE microcontroller.


<div align="center">
  <img width="758" height="604" alt="image" src="https://github.com/user-attachments/assets/a7369063-d3e4-4851-ba45-79a6302eb374" />
</div>

- **Application Layer**

  This layer contains a set of STM32 Cube IDE project use case examples that illustrate the use of STSAFE-A Secure Elements on the different hardware development platforms provided by STMicroelectronics.

- **Middleware Layer**

  - **[STM32 Cryptographic Library (CMOX)](https://www.st.com/en/embedded-software/x-cube-cryptolib.html)**

    The STM32 cryptographic library (CMOX) includes all the major security algorithms for encryption, hashing, message authentication, and digital signing.  
    Installation and setup of the STM32 Cryptographic Middleware is detailed through [ReadMe.md](https://github.com/STMicroelectronics/STSAFE-A120_examples/blob/main/Middleware/STM32_Cryptographic/ReadMe.md) in /Middleware/STM32_Cryptographic.

  - **STSecureElement Library (STSELib)**

    Middleware providing a complete set of high-level APIs and core services to interface with the STMicroelectronics Secure Element device family.  
    Detailed documentation on the STELib version included in this software package is available in /Middleware/STSELib/doc. 

- **Platforms**

  Optimized integrated peripheral drivers for STM32 MCUs, which can be used as a reference for porting the framework to other platforms.


 