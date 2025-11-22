Server settings are located in the `Models` page. Below will guide you through the backend configuration. There will be links to optional guides which will help you improve your models performance.

The server settings is the `llama.cpp` configuration. The below will guide you to configuring and setting up llama.cpp which is the backbone of the application. Please read each section carefully, and follow the guide in order.

## Backend Server
The backend is the underlying driver technology to power AI models. Most users will use `Vulkan` as the backend. `Cuda` and `HIP` are drivers specific for AI development. Cuda is developed by Nvidia and exclusive to Nvidia chips. HIP is the same, but for AMD. Vulkan delivers a comparable performance to both and it's easy to use. 

If you want to setup Cuda you should follow this [guide]().

If you want to setup HIP you should follow this [guide]().

## GPU Device
This selects which specific GPU to use. For most users, you only have one option. You can leave this setting to `Auto` but ensure there is another option listed.

The app does not support dual GPU use. You can use only one GPU at a time. Make sure to use the same brand of GPUs, and if possible, the same series. I do not recommend using a GTX 1080TI and a RTX 5090. Nor an AMD 7900XT and an RTX 3080.

## Current Model
This isn't a configuration field. This displays the currently loaded model.

## Model Path
It is recommended to store models in a dedicated drive is possible. This drive should be an SSD, or have high read speeds. Some HDD's will drastically reduce model performance.

When changing paths, you might want to move or remove currently installed models. By default the path is `%appdata%/chat-app/models/`. Copy them over to the new drive, or at least delete them to free up space.

## Model Selection
This is where you set the current model to use. This will override the global model, if one is configured. 

When installing and using model, you need to use supported models. Only `GGUF` models are supported. Not every model will work effiecently with this app. For example, `gpt-oss` does not work well due to the lack of configuration needed. Tested and working provides are, Mistral, Qwen, llama, llama2, deepseek. Finetunes are also supported, as long as its a complete GGUF file. Loras are not supported.

## GPU Usage
This is where you set VRAM allocation for your GPU. There is a [guide](https://github.com/HackusatePvP/character-chat-app/wiki/Optimizing-GPU-Layers) which explains how this works. Essentially the application will calculate how much of the model to offload within the VRAM allocation. Please do not set it to 0.

## Memory Lock
Warning: This information may have some inaccuracies.

When memory-lock is enabled, it disables RAM swapping. When a model is loaded onto RAM, it could be swapped out onto a swap space. This would drastically reduce model performance. With locking enabled, it prevents this swapping from happening. If the model is loaded entirely onto the GPU this setting does not matter.

## Flash Attention
Warning: This information may have some inaccuracies.

Flash attention is a special attention algorithm which reduces computing power for long inputs. Some model may have built in attention algorithms, which would make this option incompatible. If a model does not support this option, it will have decreased quality and performance. 


