As of version 1.1.3 GPU layers have been removed. The application now sets the amount of layers base on VRAM allocation.

## GPU Usage
The GPU Usage is a percentage for VRAM allocation. You can see both the percentage and the amount of VRAM underneath the slider. **ALWAYS** leave at least 1GB of VRAM for the operating system.

The VRAM allocation is more of a recommendation than a hard cap. The process may use more VRAM than what you allocate. This difference depends on the size of the model. The difference is typically within a 200MB range. Small models may not use the entire allocation.

## How It Works
First we need to understand how and what GPU layers are. When a model is loaded it is loaded by layer. Each layer contains a portion of data for the model. The amount and size of layers depends on the model. Some models may have more layers than others. The size of the layer is also dependent on the model. Some models may have fewer layers but the size of each layer is large.

When calculating VRAM allocation it takes into account how large each layer is and the amount. Loading a backend will also use various caches which take more allocation. The application tries to accurately calculate the size of all combined layers and the overhead.

Calculation:
* Overhead = kv_cache + computed_buffers
* Total Vram Budget = total_available_vram * (gpu_usage / 100)
* Layer allocation = total_vram_budget - overhead
* Layers to use = Math.min(Math.floor(layer_allocation / data_per_layer), total_model_layers)