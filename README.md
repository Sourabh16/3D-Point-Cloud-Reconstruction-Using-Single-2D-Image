# 3D Object Reconstruction from a Single Image
### Implementation of A Point Set Generation Network (PointOutNet)

[cite_start]This repository contains a project based on the research paper **"A Point Set Generation Network for 3D Object Reconstruction from a Single Image"**. 

## 📌 Project Overview
[cite_start]The goal of this project is to reconstruct the complete 3D shape of an object from a single 2D image (RGB or RGB-D)[cite: 15, 79]. [cite_start]Unlike traditional methods that use volumetric grids (voxels), this implementation generates unordered point sets[cite: 80].



### Key Advantages
* [cite_start]**Efficiency:** Point sets encode only the points on the surface, making them more memory-efficient than 3D grids[cite: 116].
* [cite_start]**Geometric Invariance:** Point coordinates undergo simple linear transformations when rotated or scaled, unlike volumetric representations[cite: 117].
* [cite_start]**Detail Preservation:** The point-cloud objective function encourages the preservation of fine structures, such as furniture legs, which are often lost in voxel-based methods[cite: 334].

## 🏗 Architecture Details
[cite_start]The network follows an **Encoder-Predictor** structure designed to handle the "orderless" nature of point sets[cite: 75, 146].

### Predictor Branches
[cite_start]The project utilizes a dual-branch predictor to capture different geometric properties[cite: 157]:
* **Fully Connected (FC) Branch:** Predicts 256 points independently. [cite_start]It is highly flexible and excels at capturing intricate, detailed structures[cite: 160, 440].
* [cite_start]**Deconvolution (Deconv) Branch:** Predicts 768 points as a $32 \times 24$ three-channel image[cite: 440]. [cite_start]This branch induces spatial continuity, making it ideal for large, smooth surfaces[cite: 162].



## ⚖️ Loss Functions
[cite_start]To train the network on unordered sets, two specific distance metrics are used[cite: 135, 177]:
1. [cite_start]**Chamfer Distance (CD):** Efficient to compute; it finds the nearest neighbor for each point in the other set[cite: 182].
2. **Earth Mover's Distance (EMD):** Solves an assignment problem to find a bijection between sets. [cite_start]It is better at capturing the overall shape and density, though more computationally expensive[cite: 193, 195].

## 🎲 Handling Ambiguity
[cite_start]Because a single view is inherently ambiguous (e.g., the back of an object is hidden), the system is designed as a **conditional sampler**[cite: 49]. It can generate multiple plausible reconstructions for one image using:
* [cite_start]**Min-of-N (MoN) Loss:** Penalizes only the best of $n$ predictions, allowing the model to explore different possible shapes[cite: 251, 255].
* [cite_start]**Conditional VAE (CVAE):** Models the uncertainty of the ground truth space[cite: 259, 286].

## 🚀 Technical Implementation
* [cite_start]**Framework:** TensorFlow[cite: 442].
* [cite_start]**Dataset:** ShapeNet (220k models across 2,000 categories)[cite: 298, 311].
* [cite_start]**Input Size:** $192 \times 256$ images[cite: 439].
* [cite_start]**Training:** 300,000 gradient steps using the Adam optimizer[cite: 443].
* [cite_start]**Post-Processing:** A local method is used to register the point cloud into a $32 \times 32 \times 32$ grid for volumetric comparison[cite: 458, 459].

## 📜 Citation
```bibtex
@article{fan2017point,
  title={A Point Set Generation Network for 3D Object Reconstruction from a Single Image},
  author={Fan, Haoqiang and Su, Hao and Guibas, Leonidas J},
  journal={CVPR},
  year={2017}
}
