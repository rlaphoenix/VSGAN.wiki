# Usage
#### Quick Example
```
from vsgan import VSGAN
#(...)
# create a vsgan device instance to CUDA (or "cpu" or 0, 1, e.t.c)
vsgan_device = VSGAN("cuda")
# load a model into the device instance
# you can run load_model() at any point to change model on the same vsgan_device instance
vsgan_device.load_model(
    model=r"C:\User\PRAGMA\Documents\Models\PSNR_x4_DB.pth",
    scale=4,
    old_arch=False
)
# use the device (with its loaded model) on a clip
clip = vsgan_device.run(clip=clip, chunk=True)
#(...)
# don't forget to set the output in your vapoursynth script
clip.set_output()
```

# Definitions
### VSGAN(device=[int/string])
Create a PyTorch Device instance using VSGAN for the provided device
*  `device` can be either a string or an int, acceptable values are "cpu", "cuda", and a device id number (e.g. 0, 1), default is "cuda" if available, otherwise it will use "cpu"

### VSGAN.load_model(model=[string], scale=[int], old_arch=[bool])
Load a model into the VSGAN Device instance
*  `model` must be a path to the .pth model. use r'' if the path has crazy characters like back-slashes `(\)`
*  `scale` must be an int > 0 and must match the model it was trained with
*  `old_arch` should only be used if the model does not work with the current arch or is a 1x scale model

### VSGAN.run(clip=clip, chunk=[bool])
This function takes the provided clip and runs every frame to [VSGAN.Execute()](#vsgan.execute) as frames are being processed.
*  `chunk` if your system is running out of memory, try enable chunking as it will split the image into smaller sub-images and render them one by one, then finally merging them back together. Trading memory requirements for speed and accuracy. WARNING: Since the images will be processed separately, result may have issues on the edges of the chunks, [example](uploads/50530b1762224db1c44580f2e38f64af/full.png) [zoomed](uploads/0a1cf1a687f4ae57bb8fb78c4d62633e/zoom.png)

### _internal_ VSGAN.execute(n=[int], clip=clip]
(to be used internally by the script only)
Executes the GAN model on n frame from clip.