# DeepFool

DeepFool Algorithm is shown below.

<div  align="center">    
<img src="https://github.com/bailan0506/CS766_FogFool/blob/master/img_resource/deepfool_algo.png?raw=true" alt="Deep Fool Algorithm" title="DeepFool Algorithm" width="300" /><br />
</div>

The key idea of DeepFool is that the desired image moved towards another label with largest gradient descent in each while iteration until the model outputs a different label for the image.

<div  align="center">    
<img src="https://github.com/bailan0506/CS766_FogFool/blob/master/img_resource/deepfool_keypoints.png?raw=true" alt="Deep Fool Algorithm key points " title="DeepFool Algorithm key points" width="500" /><br />
</div>

For each while Iteration, DeepFool needs to search among all labels, which means it is very time-consuming, especially when the number of labels is large. We run DeepFool algorithm on ImageNet, which has 1000 labels. In the best case, it takes DeepFool over 10 minutes to get a result for a 224x224 RGB image.

[comment]: <> (details on experiment time and machine)

# Motivation

The fact that DNN can be fooled by adversarial images with small perturbation to the original images and the drawbacks of DeepFool that it has slow speed and relatively large perturbation inspire us to develop new algorithms to get smaller perturbations with higher speed.

<div  align="center">    
<img src="https://github.com/bailan0506/CS766_FogFool/blob/master/img_resource/motivation.png?raw=true" alt="Motivation" title="Motivation" width="400" /><br />
</div> 
