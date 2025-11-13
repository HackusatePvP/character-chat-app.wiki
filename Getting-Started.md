# Getting Started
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
[Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170). This is required for both LLamaCPP and RenEngine to work.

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

The executables are packaged with jpackage. The jpackage scripts are bundled with every release. `jpackage.scripts.zip`

## Zip
Extract the zip to your desired location. Run either `run.bat` or `run_console.bat`.

# Basic Setup
The following will guide you through every configuration menu. First you should configure the app to your liking. You can change the theme, resolution, and text sizes in the `Settings` page.

## Models/Backend
On this page you will configure all settings related to LLamaCPP and models. The default page is the `Settings` tab which has the LLamaCPP server settings.

### Settings
You will be shown the settings tab first. You can navigate to other tabs at the top of the screen.

* **Server Zone**: This is the control panel for LLamaCPP. Any changes made will require a reload.
* **Backend Server:** If you did not install Cuda or HIP use Vulkan.
* **GPU Device:** You can leave it at auto, but ensure there is another option displayed.
* **Model Path**: By default, this will download models into %appdata/chat-app/models/%. It is recommended to use a dedicated drive for storing models.
* **Model Selection**: Selects the current model to use.
* **GPU Layers**: This determines how much of the GPU to use. You can go to the [GPU Layer Guide]() for more information and help.
* **Memory Lock**: This disables model swapping by locking the model into RAM. Can increase performance but not guaranteed.
* **Flash Attention**: This optimizes model computing to generate better performance. Some models lose performance and quality with this on.

### List / Models Configuration
The list will display all downloaded models. You can use the drop-down arrow to vew additional configurations. Click on the gear icon will bring you to the `Models Configuration` page.

* Q: What's the difference between the `Settings` configuration and `Model Configuration`?
* A: The Settings tab is for LLamaCPP configuration. Models have their own configurations, such as temperature, min-p, topK, ect... Which are not controlled by LLamaCPP.

### Model Configuration
Every option has a basic description. You can also hover over the info icon to view more information.

### Download
Here you can download some models. All GGUF models are supported even if they aren't in the list. The list is not constantly updated with newer versions or models.

# Character / Users
TODO