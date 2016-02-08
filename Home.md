This project is a part of my Computer Vision course (CS6350), taken in my 6th semester of Undergraduate studies at Indian Institute of Technology, Madras. The complete report can be found in this repository along with the code. The project has been summarized below.

#Introduction

Detection of visually salient image regions is useful for applications like object segmentation, adaptive compression, and object
recognition. We consider the saliency map computation as a regression problem. We use supervised learning to map the regional
features into a saliency score and fuse the saliency maps across multiple levels to yield the final saliency map. To extract the
foreground region, we use this saliency map as an initial estimate to GrabCut algorithm which yields the final foreground segmented
image.

#Algorithm Pipeline

The algorithm consists of the following steps:
* Multi-level Segmentation
* Region Saliency Computation
* Multi-level saliency fusion
* Foreground extraction

The pipeline is shown below: 

![](https://github.com/san25dec/Saliency-Estimation/blob/master/Report/pipeline.png)

We improved the saliency multi-level fusion step, to obtain marginal improvements over the original technique. The results have been expounded in depth in the report attached in this repository.

# Results

The PR curves were plotted for the MSRA-B and SED1 datasets. 

## MSRA-B PR-Curve

![](https://github.com/san25dec/Saliency-Estimation/blob/master/Report/MSRA-B_PRCurve.jpg)

## SED1 PR-Curve

![](https://github.com/san25dec/Saliency-Estimation/blob/master/Report/SED1_PRCurve.jpg)

# References

[1] Huaizu Jiang, Jingdong Wang, Zejian Yuan, Yang Wu, Nanning Zheng, Shipeng Li  
Salient Object Detection: A Discriminative Regional Feature Integration Approach. In __CVPR__, pages 2083-2090, 2013  
[2] P. F. Felzenszwalb and D. P. Huttenlocher.,  
Efficient graph based image segmentation. __International Journal of Computer Vision__, 59(2):167-181, 2004.  
[3] Carsten Rother and Vladimir Kolmogorov and Andrew Blake  
”GrabCut – Interactive Foreground Extraction using Iterated Graph Cuts. __ACM TRANSACTIONS ON GRAPHICS__, 23:pages 309-314, 2004.  
[4] R. Achanta, S.S.Hemami, F.J.Estrada, and S.Susstrunk.  
Frequency-tuned salient region detection. In __CVPR__, pages 1597-1604, 2009  
[5] K.-Y. Chang, T.-L. Liu, H.-T. Chen, and S.-H. Lai.  
Fusing generic objectness and visual saliency for salient object detection. In __ICCV__, pages 914921, 2011.  
[6] B. Fernando, E.Fromont, D. Muselet, and M. Sebban.  
Discriminative feature fusion for image classification. In __CVPR__, pages 34343441, 2012.  