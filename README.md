# DyS-DETR

## Intro
Official Code for [DyS-DETR: Dynamic Sampling DEtection TRansformer with Cross-modal Feature Alignment Learning for Infrared-Visible Object Detection]

## Abstract
Despite significant advances in cross-modal object detection, effective feature fusion under conditions of feature misalignment remains a challenging problem. In particular, the misalignment of objects across images further hinders the integration of cross-modal features. To address these issues, this paper introduces DyS-DETR, a novel Dynamic Sampling DEtection TRansformer architecture with cross-modal feature alignment learning. Specifically, we design a Cross-Modal Feature Alignment Module (CMFAM) that adaptively samples and aggregates encoded features to enable effective fusion of multimodal information.  Prior to fusion, a Cross-Modal Dynamic Filter (CMDF) enhances the encoded features by suppressing redundant information while retaining complementary content. Furthermore, we propose a Dynamic Sampling Decoder (DSD) that employs a Dynamic Deformable Attention (DDA) mechanism to improve object localization accuracy and refine feature extraction. The effectiveness of DyS-DETR is validated on infrared-visible multispectral datasets, i.e., FLIR and M3FD, and comprehensive compare with existing state-of-the-art methods. The experiments show that the proposed model significantly improves the accuracy of cross-modal object detection.
## Overview
![Overview](Fig.png)

## Installation
```bash
https://github.com/CVandDetect/Cross-Modality-Detect.git
cd Cross-Modality-Detect
pip install -r requirements.txt
```
## Datasets
```
configs/dataset/data/
  train/    # train images
  val/      # val images
  instances_train/  
  instances_val/     # annotation json files
```
## Train

```shell
cd tools
python tools/train.py -c configs/rtdetr/rtdetr_r50vd_6x_coco.yml
```

