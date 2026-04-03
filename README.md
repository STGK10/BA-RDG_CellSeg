# BA-RDG_CellSeg

**Official implementation of the method described in:**
**"Boundary-Aware Directional Region Growing for Cell Segmentation in Non-Overlapping Microscopy Images"**

BA-RDG_CellSeg is a deterministic, geometry-aware segmentation engine designed to segment non-overlapping cells in microscopy images. The algorithm performs **topology-preserving, label-consistent cell segmentation** by expanding regions only into directions where no conflict with neighboring regions exists. This ensures accurate segmentation for non-overlapping, distinct cells while preserving boundaries.

---


## Features

* **Directional Region Growing** – prevents premature stopping when regions touch, grows only into available pixels.
* **Perona–Malik Diffusion** – edge-preserving denoising to improve segmentation quality.
* **Chan–Vese Active Contour Refinement** – refines boundaries within regions.
* **Marker-based Segmentation** – compatible with binary masks as seed initialization.
* **Evaluation Metrics** – calculates precision, recall, and F1-score for segmentation quality.
* **Visualization** – displays original, mask, and final segmentation side-by-side.

---

## Program Structure

```
BA-RDG_CellSeg/
│
├─ README.md
├─ main.py                # Main execution script
├─ segment.py             # Core segmentation functions (directional growth + CV)
├─ preprocessing.py       # Preprocessing (Perona-Malik, GWDT)
├─ metrics.py             # Precision, recall, F1 computation
├─ utils.py               # Visualization and helper functions
├─ examples/
│   ├─ normal_28.tif      # Example raw image
│   ├─ masknormal_28.tif  # Example binary mask
│   ├─ gtnormal_28.tif    # Ground truth mask
└─ requirements.txt       # Dependencies
```

---

## Installation
Requires Python 3.8+ and the following packages:

1. Clone the repository:

```bash
git clone https://github.com/yourusername/BA-RDG_CellSeg.git
cd BA-RDG_CellSeg
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

Dependencies include:

* `numpy`
* `scipy`
* `scikit-image`
* `opencv-python`
* `matplotlib`
* `numba`

---

## Usage

1. Place your microscopy images and masks in the `examples/` folder.
2. Edit `main.py` with your image/mask paths.
3. Run the main script:

```bash
python main.py
```

4. Output:

* Segmented mask saved as `finalseg.tif`
* Visualization of original image, mask, and segmentation
* Precision, recall, F1 metrics printed to console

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

### Example Visualization

```
Original Image | Mask | Final Segmentation
```

---

## Code Highlights

**Directional Growth with Collision Constraints**

```python
free_pixels = (label_patch == 0)
candidate_pixels = (new_seg_patch > 0)
growth = candidate_pixels & free_pixels
label_patch[growth] = region.label
```

* Ensures that each region grows **only into unoccupied pixels**, preserving topology and labels.
* Prevents merging or premature stopping when cells are near each other.

**Perona-Malik Denoising**

* Reduces noise while preserving edges before segmentation.

**Chan-Vese Refinement**

* Refines boundaries within each region patch.

---

## Results

* Works on non-overlapping cells
* Maintains **topology and label consistency**
* Handles weak boundaries and moderate noise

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


## Notes

* GWDT is **used only for seed detection** in overlapping cell pipelines (future Master thesis work). For non-overlapping cells, GWDT can degrade segmentation accuracy if applied to region evolution.
* Current implementation is optimized for **non-overlapping cells** with >95% F1-score on tested datasets.
* For overlapping cells, the next step is **Voronoi-constrained segmentation** with concavity-driven splitting.

---

## References

* Siemo, K. Boundary-Aware Directional Region Growing for Cell Segmentation in Non-Overlapping Microscopy Images. (Paper in preparation)
* Chan, T., & Vese, L. (2001). Active contours without edges. *IEEE Transactions on Image Processing*
* Perona, P., & Malik, J. (1990). Scale-space and edge detection using anisotropic diffusion. *IEEE Transactions on Pattern Analysis and Machine Intelligence*

---

## Future Work

* Extend the overlapping cells using : Voronoi-constrained geometric-variational-based splitting segmentation for overlapping cells.
* **PhD Framework**: Deterministic multi-object segmentation with collision-aware anisotropic growth and topological constraints.
* Integration with a web-based GUI and API for high-throughput microscopy analysis.

---

## Citation

If you use this code in your research, please cite:

> SIEMO K. , “Boundary-Aware Directional Region Growing for Cell Segmentation in Non-Overlapping Microscopy Images”, 2026.

---

## Author

* **SIEMO T. GEDEON K.** – Applied Mathematician, Mathematical Modeling & AI Researcher, Image Processing & Computer Vision Engineer, Software System Engineer
* Email: STGKouassi@gmail.com
* GitHub: https://github.com/STGK10
* LinkeDiN: www.linkedin.com/in/stgk10

