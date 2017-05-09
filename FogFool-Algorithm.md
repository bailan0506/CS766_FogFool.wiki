# FogFool Algorithm

<div  align="center">    
<img src="https://github.com/bailan0506/CS766_FogFool/blob/master/img_resource/fogfool_idea.png?raw=true" alt="FogFool: observation and Optimization-based Formulation" title="FogFool: observation and Optimization-based Formulation" width="400" /><br />
</div>

The main idea of FogFool is shown in the above figure. Consider a DNN which has been trained to classify images. Let x be an image which the DNN believes to be labeled with k. Let *f<sub>k</sub>(x)* be the k-th output of the DNN with input x. Assume that the DNN is sensitive to small noise, i.e., there is a small vector r, such that the new image x+r is highly likely to be believed by the DNN to be labeled with q which is not k. Note that q could be any label, and deepfool uses the information from all labels to find r. When x is labeled as k, k must be the argmax of the output vector of the DNN, i.e., k =*argmax<sub>l</sub> f<sub>l</sub>(x)*. When the image is perturbed to be another image x+r, q = *argmax<sub>l</sub> f<sub>l</sub>(x+r)*. Observe that typically, *f<sub>k</sub>(x+r)* should be smaller than *f<sub>k</sub>(x)*. On the other hand, if *f<sub>k</sub>(x+r)* is very small, then the label of x+r is highly unlikely to be the k. Thus, our intuition is that, as long as we can make *f<sub>k</sub>(x+r)* small, the label of x+r is not going to be k and thus we succeed to fool the DNN!

Note that deepfool looks at all possible labels at each iteration, and thus could be slow largely because the evaluation of the gradient of the DNN w.r.t. the input noise is expensive. As deepfool requires O(L) evaluation of gradient, it becomes slower and slower as the number of labels increase. For datasets like Imagenet where there are 1000 labels in total, deepfool is significantly slow.  

Instead, our main algorithm only depends on the k-th output of the DNN. Even if the DNN has 1000 labels and thus output, we only need to look at one of them, which is why we can save a lot of time. 

<div  align="center">    
<img src="https://github.com/bailan0506/CS766_FogFool/blob/master/img_resource/fogfool.png?raw=true" alt="FogFool Algorithm " title="FogFool Algorithm " width="400" /><br />
</div>

The elementary fogfool algorithms works as shown in the Figure above. It is formed as an unconstrained optimization problem. This is a non-convex problem, which is hard to analyze and solve exactly in general. However, we can still apply gradient descent algorithm to solve it, and set a stopping threshold as well as a maximum number of iteration. A key issue here is how to choose the stepsize. While there is standard stepsize choosing algorithm, such as Armijo line search, such techniques typically require evaluation of the entire function and/or gradient many times, which could be expensive in this case. Thus, we only use fixed but small stepsize, which is tuned among a set of a few stepsize candidates. In practice, surprisingly, it works well and can find very small noise in a few iterations.

<div  align="center">    
<img src="https://github.com/bailan0506/CS766_FogFool/blob/master/img_resource/adv_fogfool.png?raw=true" alt="Adv FogFool Algorithm " title="Adv FogFool Algorithm " width="400" /><br />
</div>

Although the fogfool algorithms works, it fails to capture that the noise should be small. Thus, we propose the advanced fogfool algorithm to capture that information. As shown in the figure above, the main difference is that we add an extra regularization term which forces the noise to be close to 1. When the coefficient before the regularization term goes to infinity, r is forced to 0. It is important to pick up a good regularization coefficient. To avoid too many parameter tuning, we use the Nestrov's Accelerated Gradient Descent algorithm to solve the optimization problem. Note that here the stepsize is not required to tune at all, and all that is needed is to tune the regularization term, which is tractable. 


[Code](https://github.com/bailan0506/CS766_FogFool/blob/master/FoolCode.zip)