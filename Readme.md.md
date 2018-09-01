## Re-cycle GAN
### The re-implementation of Re-cycle GAN

[![Packagist](https://img.shields.io/badge/Pytorch-0.4.1-red.svg)]()
[![Packagist](https://img.shields.io/badge/Python-3.5.0-blue.svg)]()
[![Packagist](https://img.shields.io/badge/Backend-OpenCV_only-green.svg)]()

![](https://i.imgur.com/gMbKaqy.png)

Abstract
---
This repository try to re-produce the idea of Re-cycle GAN [1] which is purposed by CMU. We tested our code toward waiting-for-you dataset. You should notice that it's not the official implementation.    

Usage
---
The detail can be found in here. But you should download the dataset here.
```
https://drive.google.com/drive/folders/1x_vkSf4eeIzV-EJFON6CA6LGkhH7QjoF?usp=sharing
```
And you can simply use the following command:
```
# For training
$ python3 train.py --A <domain_A_path> --B <domain_B_path> --T 3 --resume result.pkl --record_iter 500 --n_iter 30000
# For inference
$ python3 demo.py --in <video_path> --direction a2b --resume result.pkl
```

Reference
---
[1] A. Bansal, S. Ma, D. Ramanan, and Y. Sheikh, "Recycle-gan: Unsupervised video retargeting," arXiv preprint arXiv:1808.05174, 2018.