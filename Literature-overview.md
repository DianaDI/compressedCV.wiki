* Koziarski, Michał & Cyganek, Boguslaw. (2018). Impact of Low Resolution on Image Recognition with Deep Neural Networks: An Experimental Study. International Journal of Applied Mathematics and Computer Science. 28. 735-744. 10.2478/amcs-2018-0056. 

https://www.researchgate.net/publication/330339040_Impact_of_Low_Resolution_on_Image_Recognition_with_Deep_Neural_Networks_An_Experimental_Study

Observations:
> AlexNet (Krizhevsky et al., 2012), VGGNet (Simonyanand Zisserman, 2014) and ResNet (He et al., 2016)

> Low image resolution, when not accounted for, may signiﬁcantly decrease classiﬁcation accuracy of deepneural networks.

> The observed trends were similar across differentarchitectures of neural networks. 

> For relatively low levels of low resolution, applyingsuper-resolution as a form of image preprocessingallowed us to achieve classiﬁcation accuracy closeto that observed on the original, undistorted images.

* Dodge, Samuel, and Lina Karam. "Understanding how image quality affects deep neural networks." 2016 eighth international conference on quality of multimedia experience (QoMEX). IEEE, 2016.

https://arxiv.org/pdf/1604.04004.pdf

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

## Other compression techniques

* WebP - 30% less storage than jpeg

https://developers.google.com/speed/webp/docs/compression