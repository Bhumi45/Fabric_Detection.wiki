# Image Augmentation

Image augmentation was used for several key reasons, each aimed at improving the model’s performance and generalization:

1. Increase Dataset Size:
One of the main reasons for using image augmentation was to artificially increase the size of  the dataset. For fabric detection, acquiring a large dataset of images (corduroy, denim, etc.) was a difficult task. By applying augmentation techniques (e.g., rotations, flips, and scaling), we could generate new training examples from the existing dataset, effectively increasing the variety of input data.
This would help the model learn more diverse patterns without needing to collect additional real-world images.

2. Improved Generalization: By training on augmented images, the model learns to recognize fabrics, regardless of how they are presented in the image.

3. Improve Model Robustness:
By exposing the model to a wider range of inputs through augmentation, the model becomes more robust to noise, variations, and distortions. This robustness is especially important in tasks like fabric detection, where texture and pattern recognition can be affected by slight changes in orientation or lighting.


Initially we went with the following image augmentation techniques producing 5 augmented images per original image:
* Rotation at angle of 15 degree
* Horizontal shifts
* Vertical shifts
* Flipping images horizontally and vertically
* Zooming the images
* Changing the brightness level of the images
* Applying a shear transformation on the images

On visualising these augmented images we were quick to recognize the distortions introduced in our images by some of these augmentation techniques. 

Distorted images would produce unrealistic features which could negatively impact our model. The model would learn features which could not be found in the real world. 

After going through each of these augmentation techniques and visualising how they impacted the original image, we decided to go with the following image augmentation techniques. This time we decided to go with 4 augmentations per original image( this was done to reduce the dataset size to save computational resources):
* Flipping the image vertically and horizontally
* Changing the brightness level of the image
* Applying the shear transformation





