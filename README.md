<h1 align="left">SpikeDet: Better Firing Patterns for Accurate and Energy-Efficient Object Detection with Spiking Neural Networks</h1>

<p align="center"><a href="https://scholar.google.co.jp/citations?user=L1UyLr8AAAAJ&amp;hl=zh-CN&amp;oi=sra">Yimeng Fan</a><sup>1</sup>, <a href="https://scholar.google.co.jp/citations?user=lN1MQt0AAAAJ&amp;hl=zh-CN">Changsong Liu</a><sup>1</sup>, Mingyang Li<sup>1</sup>, Dongze Liu<sup>1</sup>, Yuting Su<sup>1</sup>, Yanyan Liu<sup>2</sup>, and Wei Zhang<sup>1</sup></p>

<p align="center"><sup>1</sup> Tianjin University &emsp; <sup>2</sup> Nankai University</p>

## 🚀 News

- **Dec 9, 2026** — SpikeDet was accepted for publication as a regular paper in *IEEE Transactions on Multimedia* (TMM).

## Abstract

Spiking Neural Networks (SNNs) are the third generation of neural networks. They have gained widespread attention in object detection due to their low energy consumption and biological interpretability. However, existing SNN-based object detection methods suffer from local firing saturation, where adjacent neurons concurrently reach maximum firing rates, especially in object-centric regions. This abnormal neuron firing pattern reduces the feature discrimination capability and detection accuracy, while also increasing the firing rates that prevent SNNs from achieving their potential energy efficiency. To address this problem, we propose SpikeDet, a novel spiking object detector that optimizes firing patterns for accurate and energy-efficient detection. Specifically, we design a spiking backbone network, MDSNet, which effectively adjusts the membrane synaptic input distribution at each layer, achieving better neuron firing patterns during spiking feature extraction. For the neck, to better utilize and preserve these high-quality backbone features, we introduce the Spiking Multi-direction Fusion Module (SMFM), which realizes multi-direction fusion of spiking features, enhancing the multi-scale detection capability of the model. Furthermore, we propose the Local Firing Saturation Index (LFSI) to quantitatively measure local firing saturation. Experimental results validate the effectiveness of our method. On the COCO 2017 dataset, it achieves 52.2% AP, outperforming previous SNN-based methods by 3.3% AP while requiring only half the energy consumption. On object detection sub-tasks, including event-based GEN1, underwater URPC 2019, low-light ExDARK, and dense scene CrowdHuman datasets, SpikeDet also achieves the best performance.

<p align="center">
  <img src="imgs/coco-ap-energy.png" width="650">
</p>

<p align="center">
  <img src="imgs/spikedet-architecture.png" width="100%" alt="SpikeDet architecture with the MDSNet backbone, SMFM, and detection head.">
</p>


## Code release

We are organizing the code and will release it around the time the paper appears online.
