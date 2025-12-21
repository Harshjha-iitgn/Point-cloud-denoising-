# **Re-imagining Point Cloud Denoising in Latent Space**
### CS 299 — Semester Project | Indian Institute of Technology Gandhinagar

<p align="center">
  <img src="./poster_image.png" alt="Project Poster" width="75%" />
</p>

---

## **Overview**

Recent diffusion-based approaches for 3D point cloud denoising, such as **P2P-Bridge (ECCV 2024)**, operate directly in raw XYZ coordinate space. While effective for local surface refinement, coordinate-space diffusion lacks an explicit representation of higher-level geometric structure, limiting global consistency and stability—especially under moderate to high noise.

This project investigates an alternative paradigm: **latent-conditioned diffusion**, where denoising is guided by structured geometric representations learned via transformer-enhanced point cloud autoencoders. Rather than replacing diffusion, we **augment the P2P-Bridge framework** with geometry-aware latent features that provide global context throughout the denoising process.

We design, train, and evaluate a family of latent autoencoders of increasing expressivity and integrate them into the diffusion pipeline through a custom conditioning wrapper. Our final model achieves **state-of-the-art Chamfer Distance** under matched training and evaluation settings, while revealing an important tradeoff between global geometry preservation and surface-aware fidelity.

---

## **Contributions**

- **Latent-conditioned extension of diffusion-based denoising**  
  Introduce a modular conditioning mechanism that injects learned latent geometry into a Schrödinger-bridge diffusion model without altering its training objective.

- **Hierarchical transformer-based latent geometry modeling**  
  Design a progression of point cloud autoencoders combining PointNet++-style set abstraction with attention-based global reasoning.

- **Controlled architectural evolution (AE-1 → AE-3)**  
  Systematically study the effect of skip connections, cross-attention, channel reweighting, and FiLM-based timestep modulation on denoising quality.

- **State-of-the-art Chamfer Distance performance**  
  Outperform coordinate-space diffusion baselines on CD across evaluated noise levels under comparable training regimes.

- **Explicit metric-level analysis**  
  Demonstrate that improvements in global geometric fidelity (CD) do not directly translate to surface-level accuracy (P2F), motivating surface-aware latent supervision.

---

## **Method**

### **Motivation: Beyond Coordinate-Space Diffusion**

Diffusion in XYZ space treats point clouds as unordered collections of coordinates, making it difficult to encode:
- multi-scale structure,
- long-range geometric dependencies,
- semantic or shape-level context.

Our approach decouples **geometry representation learning** from **stochastic denoising**:
1. learn a structured latent manifold capturing global shape,
2. condition diffusion on this latent representation to guide denoising trajectories.

---

### **Latent Autoencoder Architecture**

We develop three latent models with increasing representational power:

#### **AE-1: Baseline Latent Autoencoder**
- Hierarchical PointNet++ encoder (progressive downsampling)
- Shared MLPs with local neighborhood aggregation
- Transformer-style offset-attention bottleneck
- Feature propagation–based decoder without skip connections  
→ Serves as a minimal geometry-aware latent baseline.

#### **AE-2: Diffusion-Compatible Latent Model**
- Adds U-Net–style skip connections between encoder and decoder
- Introduces timestep conditioning for diffusion alignment
- Deeper attention stack at the bottleneck  
→ Improves global reconstruction accuracy and training stability.

#### **AE-3: Final Model**
- Mid-level attention injection (not restricted to bottleneck)
- Cross-attention between geometric features and conditioning streams
- Squeeze-and-Excitation blocks for adaptive channel reweighting
- FiLM-based timestep modulation (scale–shift conditioning)
- Hybrid additive + concatenative skip fusion  
→ Enables expressive global geometry modeling with improved latent propagation.

<p align="center">
  <img src="./ae.png" alt="Latent Autoencoder Architecture" width="75%" />
</p>

---

### **Latent-Conditioned Diffusion Integration**

We introduce a **LatentP2PB** wrapper that integrates pretrained latent encoders into the P2P-Bridge pipeline:

- latent features are extracted from noisy inputs,
- aligned to diffusion resolution via nearest-neighbor upsampling,
- injected as conditioning signals at each diffusion step,
- original Schrödinger-bridge objective and noise schedule are preserved.

This design ensures **direct comparability** with the coordinate-space P2P-Bridge baseline.

---

## **Results**

### **Quantitative Evaluation**

- **Chamfer Distance (CD)**  
  The final latent-conditioned model achieves **state-of-the-art CD** across evaluated noise levels under matched training conditions.  
  *(CD values are reported as CD × 10⁻⁴ unless stated otherwise.)*

- **Point-to-Face Distance (P2F)**  
  Coordinate-space diffusion retains an advantage on surface-aware metrics, indicating that latent reconstruction objectives alone do not enforce surface tangency.

These results highlight a clear **global–local tradeoff**: latent conditioning improves global shape fidelity, while surface-level accuracy requires additional geometric constraints.

---

### **Qualitative Results**

Qualitative denoising results demonstrate:
- reduced global distortion,
- improved object-level consistency,
- stable reconstruction under higher noise.

<p align="center">
  <img src="rendered_pcl/camel.png" width="30%" />
  <img src="rendered_pcl/chair.png" width="30%" />
  <img src="rendered_pcl/cow.png" width="30%" />
</p>

Objects shown: Camel, Chair, Cow

---

## **Training & Evaluation Pipeline**

### **Train Latent Autoencoders**
```bash
python scripts/train_autoencoder.py \
  --config configs/PVDL_PUNET_latent_retrain.yaml


