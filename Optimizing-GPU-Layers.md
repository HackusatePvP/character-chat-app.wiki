Here you will understand how to optimize your system and get the most out of model performance.

## Basics
What are GPU layers and how do they work? Models get loaded onto your GPU by layers. The amount of layers a model uses is determined by the training process. 
This number is typically associated with `n_layer`.

How many layers will fit 8GB VRAM? The number of layers will always be different. This is because different models have different sizes and treat layers differently. 
A model might have more bits in a layer, might have fewer layers, ect... If you want to know more about the calculations you can view this [article](https://nilanjpatel-108.medium.com/how-to-calculate-which-ai-model-size-3b-7b-13b-fits-your-computer-a4797673296e) for more information.

## Optimizing Layers
The best way to optimize your model is by using it. First, set the layers to a small amount `10`. Open `Task Manager` and go to the Performance tab. Click on the GPU you're using and monitor the `Dedicated GPU Memory`. Keep increasing the layers and reloading the server until you reach roughly 80% memory usage.
If `Shared GPU Memory` is being used, you are using too many layers. `Tip: Sometimes fewer layers offers better performance.`

Now test the model performance. You can also experiment with `Memory Lock` and `Flash Attention`. CCA does not offer a performance tool or metric. These features are planned just not yet implemented. Even without a performance metric, the difference should be visually noticed.