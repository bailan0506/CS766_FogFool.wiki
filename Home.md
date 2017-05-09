Some small adversarial perturbation has been shown to lead to image misclassification by deep neural networks (DNN) with high probability. Such adversarial perturbation can be significant threat or be utilized to make benefits. For example, a subtle marking on a persons face does not make a difference for human experts to recognize a person, but may result in mis-recognition of a machine recognition system built on top of DNN.

<div  align="center">    
<img src="https://github.com/bailan0506/CS766_FogFool/blob/master/img_resource/fool_example.jpg?raw=true" alt="An example of DNN fooled by adversarial image" title="An example of DNN fooled by adversarial image" width="400" /><br />
</div>

In the above figure, Alexnet(A well-known DNN for image classification, pre-trained on ImageNet) outputs label Label 283 ,Egyptian cat for the left images. After adding the perturbation on the right to the image，although the image is conceptually the same as before, Alexnet outputs Label 508, computer keyboard for the perturbed image.
 
We studied the problem of finding adversarial perturbations in DNN. More precisely, given a trained DNN for
classifying images, and an image _img_, can we find a small noise _x_, such that the label of _img+x_ given by the DNN is different from that of _img_? We aimed at doing this efficiently and effectively for different images and noise, and proposed Algorithm **FogFool**. This is inspired by the recent work called Deep fool.

Our work consists of the following parts:
* [DeepFool and Motivation](https://github.com/bailan0506/CS766_FogFool/wiki/DeepFool-And-Motivation)

* [FogFool Algorithm](https://github.com/bailan0506/CS766_FogFool/wiki/FogFool-Algorithm)

* [Experiment Result](https://github.com/bailan0506/CS766_FogFool/wiki/Experiment-Result)

* [Conclusion and Future Work](https://github.com/bailan0506/CS766_FogFool/wiki/Conclusion-and-Future-Work)
  