 
  ### Hardware Setup 
  
  - **STEP 1 :** Connect the STSAFE-A120 Nucleo expansion board on the top of the Host STM32 Nucleo board as shown in picture below:
  

  <div align="center">
    <img src="./APK-_-Software-Package-Architecture/X-NUCLEO-ESE01A1.png" alt="X-NUCLEO-ESE01A1" />
  </div>
  
> **Note:**  
>  X-NUCLEO-ESE01A1 PWR selector must be set to VCC=3.3V (STSAFE-A120 powered directly through Host 3.3V line).  As higlighted in the picture above.

  - **STEP 2 :** Connect the board to the development computer and Open and configure a terminal software as follow (i.e. Teraterm):
  

    <div align="center">
      <img src="./APK-_-Software-Package-Architecture/teraterm_config.png" alt="teraterm-_-config" />
    </div>
  
> **Note:**   
> The COM port can differ from board to board. Please refer to windows "device manager" panel.
  
  ### Software Setup
  
  - **STEP 1 :** Open one of the projects provided within the STSAFE-Axxx software package by double clicking on its **.project** file as shown in picture below:
  

  <div align="center">
    <img src="./APK-_-Software-Package-Architecture/APK-_-Software-Package-Architecture/project_cproj.png" alt="project-_-cproj" />
  </div>
  
  - **STEP 2 :** When loaded, the STM32 Cube IDE will display the project as follow:
  

  <div align="center">
    <img src="./APK-_-Software-Package-Architecture/STSAFE_Project_IDE.png" alt="STSAFE-_-Project-_-IDE" />
  </div>
  
  - **STEP 3 :** Build the project by clicking the **Build the active configurations of selected projects button** and verify that no error is reported by the GCC compiler/Linker. 
  

  <div align="center">
    <img src="./APK-_-Software-Package-Architecture/STSAFE_project_build.png" alt="STSAFE-_-project-_-build" />
  </div>
  
  - **STEP 4 :** Launch a debug session then wait the debugger to stop on the first main routine instruction and press Start button to execute the main routine. 
  

  <div align="center">
    <img src="./APK-_-Software-Package-Architecture/STSAFE_project_debug.png" alt="STSAFE-_-project-_-debug" />
  </div>
  
  - **Result :**  
  
  Each project example reports execution log through the on-board STLINK CDC bridge.  
  These logs can be analyzed on development computer using a serial terminal application (i.e.: Teraterm) as example below:
  

  <div align="center">
    <img src="./APK-_-Software-Package-Architecture/Project_teraterm_output.png" alt="Project-_-teraterm-_-output" />
  </div>
  