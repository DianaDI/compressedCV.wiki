* **Koziarski, Michał & Cyganek, Boguslaw. (2018). Impact of Low Resolution on Image Recognition with Deep Neural Networks: An Experimental Study. International Journal of Applied Mathematics and Computer Science. 28. 735-744. 10.2478/amcs-2018-0056.**

https://www.researchgate.net/publication/330339040_Impact_of_Low_Resolution_on_Image_Recognition_with_Deep_Neural_Networks_An_Experimental_Study

> [low resolution]

Observations:
> AlexNet (Krizhevsky et al., 2012), VGGNet (Simonyanand Zisserman, 2014) and ResNet (He et al., 2016)

> Low image resolution, when not accounted for, may signiﬁcantly decrease classiﬁcation accuracy of deepneural networks.

> The observed trends were similar across differentarchitectures of neural networks. 

> For relatively low levels of low resolution, applyingsuper-resolution as a form of image preprocessingallowed us to achieve classiﬁcation accuracy closeto that observed on the original, undistorted images.

* **Dodge, Samuel, and Lina Karam. "Understanding how image quality affects deep neural networks." 2016 eighth international conference on quality of multimedia experience (QoMEX). IEEE, 2016.**

https://arxiv.org/pdf/1604.04004.pdf

> [five types of quality distortions: blur, noise, contrast, JPEG, and
JPEG2000 compression]

> Caffe Reference, VGG-CNN-S, VGG-16, GoogleNet

> All of the
networks are very sensitive to blur. Even for moderate blur
levels, the accuracy of the networks decreases significantly.
This reduction in performance can possibly be explained
because blur removes textures in these images. The network
may be looking for specific textures to classify an image

> Images under noise exhibit a similar decrease in performance. However, compared with the Caffe network and the
VGG-CNN-S network, the performance of the VGG-16 and
GoogleNet falls off slower. This could be because of the
deeper structure of the VGG-16 and GoogleNet networks,
which allows the networks more room to learn features that
are not affected by noise. 

> The networks are surprisingly resilient to JPEG and
JPEG2000 compression distortions. It is only at very low
quality levels (quality parameter less than 10 for JPEG and
PSNR less than 30 for JPEG2000) that the performance begins
to decrease. This means that we can be reasonably confident
that deep networks will perform well on compressed data,
given that the compression level is sufficient.

* **Impact of JPEG 2000 compression on deep convolutional neural networks for metastatic cancer detection in histopathological images**

https://www.spiedigitallibrary.org/journals/journal-of-medical-imaging/volume-6/issue-02/027501/Impact-of-JPEG-2000-compression-on-deep-convolutional-neural-networks/10.1117/1.JMI.6.2.027501.full?SSO=1

> [JPEG 2000 compression]

** Scenario 1: Training on high quality and Testing on low quality images

> In this experiment, the CNN model is trained on uncompressed images for a fixed number of iterations equal to 10k. Afterward, we evaluate its performance on the test set, which has been compressed with 14 different compression ratios, including the original uncompressed test images (compression ratio 1:1). The obtained F1 score and AUC values are depicted in Table 1 and the PR curves are plotted in Fig. 3. As expected, by degrading the image quality due to increasing the compression ratio, the CNN performance was decreased. It can be observed that up to a factor of 24, the performance does not show considerable changes, but for a ratio of 32:1, the F1 score drops to 0.908. As the F1 scores and the PR curves illustrate, a factor of 24 shows a trade-off between performance and compression.

** Scenario 2: Training and Testing on Images of the Same Quality

> In this experiment, we have trained the networks multiple times, each time using training images that are compressed with a specific ratio. After training, the model is evaluated on the test set, which has been compressed with the same ratio as applied on the training set. Table 2 and Fig. 4 show the obtained results. The outcome drastically differs from the previous experiment. As can be observed, the performance of the CNN is in this case not much impacted, meaning that a CNN can be trained to handle larger compression ratios. The difference between the performance of the model under different compression ratios is minimal. In comparison with the performance of the model in the previous experiment (scenario 1), the improvement is significant per compression rate. For example, the F1 score for compressed images with the factor of 164 is equal to 0.934, whereas when the model is trained on high-quality images, its F1 score was only 0.586. This represents about 59% improvement. A possible explanation for such a strong improvement is the adaptation of the network parameters to the distortion and degradation of the image quality, which are also present in its training set.


* **Study of the Impact of Standard Image Compression Techniques on Performance of Image Classification with a Convolutional Neural Network**

https://hal.archives-ouvertes.fr/hal-01725126/document

> [JPEG, JPEG200, HEVC]

> In this study, we have measured the impact of image compression on the classification
performance of Convolutional Neural Networks (CNNs). By using a pre-trained CNN to
classify compressed images, we have shown that on average, an image can be compressed
by a factor 7, 16, 40 for a JPEG, JPEG200 and an HEVC encoder, respectively, while
still maintaining a correct classification by the CNN. This study also showed that pretrained AlexNet CNN was making use of JPEG artifacts learned during the training phase
to perform classification.
To further study the impact of compression on CNN-based classification, a large set of
encoding parameters was explored: color-space, resolution, Quantization Parameter (QP).
Main conclusions of this study are that color is essential for classification with AlexNet
CNN, and that classification is resilient to image downscaling.
Finally, we have studied the correlation between classification performance of a CNN
and image quality measured with two objective metrics, namely the Peak Signal to Noise
Ratio (PSNR) and the Structural SIMilarity (SSIM). We have found that the SSIM metrics was more appropriate to measure the degradation of an image with regards the CNN
performance.

** Conclusion

> In this work, we have created a database of compressed images and studied the loss of
classification efficiency by a CNN, due to compression artifacts.
Experiments show that on average, images can be compressed by a factor 7, 16, and
40 with the JPEG, the JPEG2000, and the BPG encoder, respectively, with a loss of 1 on
classification rank. Thus the BPG encoder outperforms classic compression method in this
task.
Experiments also show that classification performance of the CNN was correlated with
the quality of the images, as evaluated by the SSIM metric. Interestingly, each image can
be associated to an SSIM threshold below which its classification rank drops.
Finally, this study shows that because its training set consists of image encoded with
JPEG encoder, the used CNN partially relies on JPEG artifacts to better classify images.



## Other compression techniques

* WebP - 30% less storage than jpeg

https://developers.google.com/speed/webp/docs/compression

