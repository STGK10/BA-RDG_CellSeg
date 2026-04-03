# BA-RDG_CellSeg

**Official implementation of:**
**"Boundary-Aware Directional Region Growing for Cell Segmentation in Non-Overlapping Microscopy Images"**

BA-RDG_CellSeg is a deterministic, geometry-aware segmentation engine designed to segment non-overlapping cells in microscopy images. The algorithm expands regions **only where no conflict with neighboring regions exists**, preserving topology and label consistency while refining boundaries using active contours.

---

## 📌 Features

* Boundary-aware **directional region growing**
* **Topology-preserving**: regions grow without overlapping neighbors
* **Label-consistent**: each cell keeps its original identifier
* **Noise reduction** via Perona-Malik anisotropic diffusion
* Optional use of **GWDT** for marker detection (recommended only for seed finding)
* Refinement of boundaries using **Chan–Vese active contours**
* Works robustly for non-overlapping, well-separated cells with >90% accuracy

---

## 🛠 Installation

Requires Python 3.8+ and the following packages:

```bash
pip install numpy scipy scikit-image opencv-python matplotlib numba
```

---

## 🚀 Usage

### Example

```python
from BA_RDG_CellSeg import main

if __name__ == "__main__":
    main()
```

### Input

* `image_path`: Grayscale microscopy image (`.tif`)
* `mask_path`: Initial mask of cell regions (can be from thresholding or manual markers)

### Output

* `finalseg.tif`: Segmented mask with label-consistent cells
* Visualization of **original image, input mask, and final mask**

---

### Preprocessing Options

```python
working_image = preprocess_image(image, method='perona', perona_iters=50)
```

* `method='none'` – no preprocessing
* `method='perona'` – Perona-Malik diffusion for noise reduction
* `method='gwdt'` – Grey-weighted distance transform
* `method='perona+gwdt'` – combined filtering (GWDT recommended only for marker detection)

---

### Segmentation Parameters

```python
final_seg = segment_image(
    working_image, mask,
    num_iter=200,
    mult_factor=1.5,
    mu=0.1,
    nu=-0.5,
    eps=0.1,
    step=0.5,
    log_progress=True
)
```

* `num_iter`: Maximum number of iterations for growth
* `mult_factor`: Expansion factor for local patches
* `mu`, `nu`, `eps`, `step`: Chan–Vese parameters for boundary refinement
* `log_progress`: Print iteration updates

---

### Metrics

Compute **precision, recall, F1-score** against ground truth:

```python
precision, recall, f1 = compute_metrics(pred_bin, gt_bin)
print(f"Precision: {precision:.3f}")
print(f"Recall:    {recall:.3f}")
print(f"F1 Score:  {f1:.3f}")
```

---

## 📊 Results

* Works on non-overlapping cells
* Maintains **topology and label consistency**
* Handles weak boundaries and moderate noise

---

## ⚡ Notes

* GWDT should **only be used for seed detection**, not direct segmentation, to avoid intensity distortions
* For overlapping cells, consider extending the pipeline with **Voronoi-based initialization and concavity-driven splitting** (planned for Master thesis)

---

## 📚 References

* [Boundary-Aware Directional Region Growing for Cell Segmentation in Non-Overlapping Microscopy Images](#) (Paper 1, in preparation)
* Chan, T., & Vese, L. (2001). Active contours without edges. *IEEE Transactions on Image Processing*
* Perona, P., & Malik, J. (1990). Scale-space and edge detection using anisotropic diffusion. *IEEE Transactions on Pattern Analysis and Machine Intelligence*

---

## 🛠 Future Development

* Extend to overlapping cells using **Voronoi-constrained growth and geometry-based splitting**
* Integration into a full **multi-domain deterministic segmentation engine** (Master + PhD roadmap)

---

## 🧑‍💻 Author

* **SIEMO T. GEDEON K.** – Applied Mathematician, Mathematical Modeling & AI Researcher, Image Processing & Computer Vision Engineer, Software System Engineer
* Email: STGKouassi@gmail.com
* GitHub: https://github.com/STGK10
* LinkeDiN: www.linkedin.com/in/stgk10

