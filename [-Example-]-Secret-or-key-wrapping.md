This example demonstrates how to wrap/unwrap applicative information/keys using an STSAFE-A120 device.

The example applicative flowchart is illustrated below :

![image](https://github.st.com/user-attachments/assets/bbf1fd28-77fe-40cb-b551-992ac706bc9b)

API and services used in the example :

- stse_init
- stsafea_generate_wrap_unwrap_key
- stsafea_session_handler_allocate
- stsafea_wrap_payload
- stsafea_unwrap_payload


When executed following logs can be seen on the host attached computer terminal window \n


```
----------------------------------------------------------------------------------
-                     STSAFE-A120 Wrap/Unwrap example                            -
----------------------------------------------------------------------------------
-
- description :
- This examples illustrates how to wrap/unwrap payload using a target STSAFE-A120 device
-
----------------------------------------------------------------------------------

 - Plain-text buffer to be wrapped  :
  0x00 0x01 0x02 0x03 0x04 0x05 0x06 0x07 0x08 0x09 0x0A 0x0B 0x0C 0x0D 0x0E 0x0F

 - Wrapped buffer  :

  0x76 0x90 0xDC 0xB0 0xD8 0x43 0x2C 0xD7 0xEE 0x53 0x3B 0x9C 0x0E 0x9B 0xA7 0x5A
  0x43 0xA8 0x2B 0x4C 0xBA 0x6F 0xA7 0xE1

 - Un-wrapped buffer  :

  0x00 0x01 0x02 0x03 0x04 0x05 0x06 0x07 0x08 0x09 0x0A 0x0B 0x0C 0x0D 0x0E 0x0F

```

Applicative scenario : 

- Enforcing confidentiality and authenticity of secret/key to be stored and used on host device
