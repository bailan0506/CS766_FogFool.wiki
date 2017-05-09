# FogFool Algorithm

<div  align="center">    
<img src="https://github.com/bailan0506/CS766_FogFool/blob/master/img_resource/fogfool_idea.png?raw=true" alt="FogFool: observation and Optimization-based Formulation" title="FogFool: observation and Optimization-based Formulation" width="400" /><br />
</div>

The main idea of FogFool is shown in the above figure. Consider a DNN which has been trained to classify images. Let x be an image which the DNN believes to be labeled with k. Let *f<sub>k</sub>(x)* be the k-th output of the DNN with input x. Assume that the DNN is sensitive to small noise, i.e., there is a small vector r, such that the new image x+r is highly likely to be believed by the DNN to be labeled with q which is not k. Note that q could be any label, and deepfool uses the information from all labels to find r. When x is labeled as k, k must be the argmax of the output vector of the DNN, i.e., k =*argmax<sub>l</sub> f<sub>l</sub>(x)*. When the image is perturbed to be another image x+r, q = *argmax<sub>l</sub> f<sub>l</sub>(x+r)*. Observe that typically, * f<sub>k</sub>(x+r)* should be smaller than *f<sub>k</sub>(x)*. On the other hand, if * f<sub>k</sub>(x+r)* is very small, then the label of x+r is highly unlikely to be the k. Thus, our intuition is that, as long as we can make * f<sub>k</sub>(x+r)* small, the label of x+r is not going to be k and thus we succeed to fool the DNN!

Note that deepfool looks at all possible labels at each iteration, and thus could be slow largely because the evaluation of the gradient of the DNN w.r.t. the input noise is expensive. As deepfool requires O(L) evaluation of gradient, it becomes slower and slower as the number of labels increase. For datasets like Imagenet where there are 1000 labels in total, deepfool is significantly slow.  

Instead, our main algorithm only depends on the k-th output of the DNN. Even if the DNN has 1000 labels and thus output, we only need to look at one of them, which is why we can save a lot of time. 

<div  align="center">    
<img src="https://github.com/bailan0506/CS766_FogFool/blob/master/img_resource/fogfool.png?raw=true" alt="FogFool Algorithm " title="FogFool Algorithm " width="400" /><br />
</div>

<div  align="center">    
<img src="https://github.com/bailan0506/CS766_FogFool/blob/master/img_resource/adv_fogfool.png?raw=true" alt="Adv FogFool Algorithm " title="Adv FogFool Algorithm " width="400" /><br />
</div>