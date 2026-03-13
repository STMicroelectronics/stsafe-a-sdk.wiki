 
  ## Using the example software package
  
  Following prerequisites are required to make use of the example package 
  
  - <b>Hardware prerequisites</b> 
    - STM32L452 NUCLEO board
    - X-NUCLEO-STSAFEA1 expansion board 
    - 1x micro USB cable 
  
  - <b>Software  prerequisites</b> 
    - STM32CubeIDE
    - STSE Software package
    - Serial terminal PC software  (i.e. Teraterm)

  ### Hardware Setup 
  
  - **STEP 1 :** Connect the STSAFE-A120 Nucleo expansion board on the top of the Host STM32 Nucleo board as shown in picture below:
  

  <div align="center">
    <img width="562" height="687" alt="image" src="https://github.com/user-attachments/assets/ec53afef-244b-456c-9867-926cb8ee3cfe" />
  </div>
  
> **Note:**  
>  X-NUCLEO-ESE01A1 PWR selector must be set to VCC=3.3V (STSAFE-A120 powered directly through Host 3.3V line).  As higlighted in the picture above.

  - **STEP 2 :** Connect the board to the development computer and Open and configure a terminal software as follow (i.e. Teraterm):
  

    <div align="center">
      <img width="351" height="336" alt="image" src="https://github.com/user-attachments/assets/d1462ed1-05b3-4e4a-ab9b-75bfccf13f77" />
    </div>
  
> **Note:**   
> The COM port can differ from board to board. Please refer to windows "device manager" panel.
  
  ### Software Setup
  
  - **STEP 1 :** Open one of the projects provided within the STSAFE-Axxx software package by double clicking on its **.project** file as shown in picture below:
  

  <div align="center">
    <img width="602" height="146" alt="image" src="https://github.com/user-attachments/assets/e722ec53-0170-4488-aafc-eaba35f722a0" />
  </div>
  
  - **STEP 2 :** When loaded, the STM32 Cube IDE will display the project as follow:
  

  <div align="center">
    <img width="759" height="569" alt="image" src="https://github.com/user-attachments/assets/0a7750d8-e386-47ba-a3af-2d7301e6a14f" />
  </div>
  
  - **STEP 3 :** Build the project by clicking the **Build the active configurations of selected projects button** and verify that no error is reported by the GCC compiler/Linker. 
  
  <div align="center">
    <img width="759" height="570" alt="image" src="https://github.com/user-attachments/assets/048cfa36-080a-4a74-91ab-c4d99d422039" />
  </div>
  
  - **STEP 4 :** Launch a debug session then wait the debugger to stop on the first main routine instruction and press Start button to execute the main routine. 
  
  <div align="center">
     <img width="758" height="569" alt="image" src="https://github.com/user-attachments/assets/6658847b-9ce5-4738-901f-320bac2ad1eb" />

  </div>
  
  - **Result :**  
  
  Each project example reports execution log through the on-board STLINK CDC bridge.  
  These logs can be analyzed on development computer using a serial terminal application (i.e.: Teraterm) as example below:
  

  <div align="center">
    <img width="544" height="255" alt="image" src="https://github.com/user-attachments/assets/ec704102-f332-46cb-809e-dd683fc47944" />
  </div>
  