# FogFool Algorithm

<div  align="center">    
<img src="https://github.com/bailan0506/CS766_FogFool/blob/master/img_resource/fogfool_idea.png?raw=true" alt="FogFool: observation and Optimization-based Formulation" title="FogFool: observation and Optimization-based Formulation" width="400" /><br />
</div>

The main idea of FogFool is shown in the above figure. Consider a DNN which has been trained to classify images. Let x be an image which the DNN believes to be labeled with k. Let f<\sup>k(x) be the k-th output of the DNN with input x. Assume that the DNN is sensitive to small noise, i.e., there is a small vector r, such that the new image x+r is highly likely to be believed by the DNN to be labeled with q which is not k. Note that q could be any label, and deepfool uses the information from all labels to find r. When x is labeled as k, k must be the argmax of the output vector of the DNN, i.e., k =$argmax_l f_l(x)$. When the image is perturbed to be another image x+r, q = $argmax_l f_l(x+r)$.   *E = mc<sup>2</sup>*

Note that deepfool could be slow largely due to the evaluation of the gradient of the DNN w.r.t. the input noise is expensive. As deepfool requires O(L) evaluation of gradient, it becomes slower and slower as the number of labels increase. For datasets like Imagenet where there are 1000 labels in total, deepfool is significantly slow.  

<div  align="center">    
<img src="https://github.com/bailan0506/CS766_FogFool/blob/master/img_resource/fogfool.png?raw=true" alt="FogFool Algorithm " title="FogFool Algorithm " width="400" /><br />
</div>

<div  align="center">    
<img src="https://github.com/bailan0506/CS766_FogFool/blob/master/img_resource/adv_fogfool.png?raw=true" alt="Adv FogFool Algorithm " title="Adv FogFool Algorithm " width="400" /><br />
</div>