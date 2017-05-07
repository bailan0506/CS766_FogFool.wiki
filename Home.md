# Introduction

Some small adversarial perturbation has been shown to lead to image misclassification by deep neural networks (DNN) with high probability. Such adversarial perturbation can be significant threat or be utilized to make benefits. For example, a subtle marking on a persons face does not make a difference for human experts to recognize a person, but may result in mis-recognition of a machine recognition system built on top of DNN.



We proposed to study the problem of finding adversarial perturbations in DNN.More precisely, given a trained DNN for
classifying images, and an image _img_, can we nd a small noise _x_, such that the label of _img+x_ given by the DNN is different from that of _img_? We aimed at doing this efficiently and effectively for different images and noise. This is
inspired by the recent work called Deep fool.

#