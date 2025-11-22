Here you will be guided through the installation process. You will have to install the prerequisites first. 

**WARNING:** This page is under construction. Some links may not work.

## Prerequisites
Your system will have to meet the baseline requirements for the application to work. You will need to install all required software before installing.

**Baseline Requirements:**
* OS: Windows 10+ (Linux and Mac are not supported)
* RAM: 16GB+
* GPU: 2080TI or newer.
* VRAM: 8GB+ (8GB is considered the minimal)
* CPU: Must support DDR4 or DDR5.

**Required Software:**
* [Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170). This is required for both LLamaCPP and RenEngine to work.

## GPU Prerequisites
Running AI models locally requires significant computing power. Please ensure your system meets the baseline. If you use application without meeting the baseline you risk damage to your system. A minimum of 8GB VRAM is required for the smaller models.

The app uses Vulkan by default. Vulkan still needs basic drivers to be installed. Please install the latest drivers for your GPU.
* [Nvidia](https://www.nvidia.com/en-us/drivers)
* [AMD](https://www.amd.com/en/support/download/drivers.html)

Vulkan isn't the only driver that you can use. The app supports both [Cuda](https://developer.nvidia.com/cuda-toolkit) and [HIP](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html) which are Nvidia and AMD drivers developed for AI computing. These drivers can be difficult to install which is why Vulkan is the recommended option.

## Installation
Please make sure you have read and understood the above sections. There are multiple installation options. You can find all downloads at the latest [release](https://github.com/HackusatePvP/character-chat-app/releases/latest)

## Executable (.msi, .exe)
Open the executable file and follow the onscreen instructions. It is recommended to make a start-up, and desktop shortcuts. Once the installation is done launch the program `CCA.exe`. 

You may be prompted for updates upon starting the app. Even if it is the latest release, this is normal. CCA relies on other software to make a fully functional app. You may be prompted to update llamacpp or various other third-party software. The executables are packaged with jpackage. The jpackage scripts are bundled with every release. `jpackage.scripts.zip`

## Zip
Extract the zip to your desired location. Run either `run.bat` or `run_console.bat`.

# Next Section
Now you need to setup the application. Please advance to [Server Settings](https://github.com/HackusatePvP/character-chat-app/wiki/Server-settings).