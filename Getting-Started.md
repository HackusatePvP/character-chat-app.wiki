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
* **GPU Layers**: This determines how much of the GPU to use. You can go to the [GPU Layer Guide](https://github.com/HackusatePvP/character-chat-app/wiki/Optimizing-GPU-Layers) for more information and help.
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
To start roleplaying or creating a story, you will have to create a character (`New Character`). The character creator is designed for roleplay with fictional characters. It is more than possible to create a generic assistant to help with story telling.

First, explore the configuration tabs. You should see `Character` `User` `Lorebook` `Chat` `Model`.

### Placeholders
Throughout the configuration process you might need to use placeholders. Placeholders allow for dynamic text to be used. For an example, you can use a placeholder in place of the user's display name. If you have an idea for a placeholder and want to see it implemented make an issue report.

* {user} The user display name
* {character} The character display name
* {usr}
* {chara}
* {{chara}}
* {{character}}

### Character
The character tab is the main configuration for your character. As of version 1.1.2 there are three configuration fields. `Character ID` `Display Name` and `Persona`.

* **Character ID:** This is a unique name for the character.
* **Character Display Name:** The name that is displayed in chat.
* **Persona:** The character's description and background.

It is very important to understand your system's limitations. Every model and system has a limit to how many tokens it can process. A token is the fundamental units of text that AI models process. If you use too many tokens the chat or story won't progress. If you use too little, the AI may diverge or have a lack of understanding.
Make sure you use under 50% of your available context. By default, models are configured with a max context size of `4096`. Be sure your character's background story doesn't exceed 50% of your max context size. For more information and help read the [Context Size Guide]().

#### Importing / Exporting
You can use an existing character by importing the card. A character card is a png file which contains metadata for the character fields. CCA supports both SillyTavern and BackyardAI character cards. You can also export your character card and share with others. However, CCA exported cards only work on CCA. They are incompatible with SillyTavern and BackyardAI.

### User
The user tab is where you configure your own persona. It has the same fields as character. If you made a user template you can select it from the drop-down box.

* **User Display Name:** Your name that is displayed in chat.
* **User Persona:** Your description and background.

#### Importing / Exporting
Just like with the character, you can export and import users. The same restrictions apply.

### Chat
The chat tab is where you can set the scene for the chat. You can configure the assistant's first message and the chat scenario.

* **First Message:** Have the character start the chat with a specific message.
* **Chat Scenario:** Set the scene for the chat.

### Model
The model tab is experimental. It is recommended to configure model settings the `Models/Backend` page.