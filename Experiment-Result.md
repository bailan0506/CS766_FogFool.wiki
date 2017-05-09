We test the 3 Fool Algorithms implemented by PyTorch , run on CloudLab Clemson System c8220 with Two Intel E5-2660 v2 10-core CPUs at 2.20 GHz and 256GB ECC Memory.


<div  align="center">    
<img src="https://github.com/bailan0506/CS766_FogFool/blob/master/img_resource/result.png?raw=true" alt="An example of DNN fooled by adversarial image" title="An example of DNN fooled by adversarial image" width="500" /><br />
</div>

Here is an example of the implementation of DeepFool, FogFool and Advanced FogFool on the same image. All of the output images are conceptually the same as the original one, and the two FogFool algorithms significantly improve run time and relative perturbation error.

The statistics of the three algorithms on 100 images on Alexnet is also shown above. Considering the extremely long run time of DeepFool, we make the constraint that run for no more than 6 iterations. In 6 of the 100 tests, DeepFool fails to find a right result. But FogFool and Advanced FogFool succeed in all tests. 

The average run time of FogFool and Advanced FogFool are less than 1 percent of DeepFool. The relative perturbation error of FogFool is less than 30% of DeepFool, and advanced FogFool even cut the perturbation by half. 

The sample data below can give you a more direct view of the performance difference of the three algorithms.


<div  align="center">    
<img src="https://github.com/bailan0506/CS766_FogFool/blob/master/img_resource/sample_data.jpg?raw=true" alt="An example of DNN fooled by adversarial image" title="An example of DNN fooled by adversarial image" width="1000" /><br />
</div>
