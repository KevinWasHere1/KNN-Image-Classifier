# Image Processing & KNN Image Classifier

A from-scratch image processing library and k-nearest-neighbors classifier in pure Python. Every filter and the classifier operate directly on nested lists of RGB pixel values, with no OpenCV or scikit-learn. NumPy and Pillow are used only to read and write image files.

![Filters applied to the Mona Lisa](docs/filters.jpg)

## Features

### Image processing
| Method | What it does |
|---|---|
| `negate` | Inverts every color channel (255 − value) |
| `grayscale` | Averages R, G, B into a single gray value |
| `rotate_180` | Flips the image vertically and horizontally |
| `adjust_brightness` | Shifts all channels by an intensity, clamped to 0–255 |
| `pixelate` | Replaces each *n×n* block with its average color |
| `edge_highlight` | Convolves with a 3×3 Laplacian kernel to detect edges |

### KNN classifier
`ImageKNNClassifier` labels a new image by finding the *k* most similar training images (Euclidean distance across every pixel and channel) and taking a majority vote. Trained on 20 labeled photos, it correctly classifies an unseen test image as **daytime** or **nighttime**.

## Design

The project is built around object-oriented design:

- **`RGBImage`**: wraps a 3-D pixel matrix with validation, deep copying, and safe get/set access
- **`ImageProcessingTemplate`**: base class implementing the core filters
- **`StandardImageProcessing`**: subclass that charges $1 per operation and supports redeemable coupons
- **`PremiumImageProcessing`**: subclass with a flat $50 cost that adds `pixelate` and `edge_highlight`
- **`ImageKNNClassifier`**: implements `fit`, `distance`, `vote`, and `predict`

Each method includes doctests that compare its output pixel-for-pixel against expected images in `img/exp/`.

## Usage

```bash
pip install -r requirements.txt
```

```python
from project import img_read_helper, img_save_helper, PremiumImageProcessing, knn_tests

img = img_read_helper("img/mona_lisa.png")
edges = PremiumImageProcessing().edge_highlight(img)
img_save_helper("img/out/mona_lisa_edges.png", edges)

knn_tests("img/knn_test_img.png")   # -> 'nighttime'
```

Run the test suite:

```bash
python3 -m doctest project.py -v
```

View an image with zoom and pan (Tkinter):

```bash
python3 image_viewer.py img/out/mona_lisa_edges.png
```

## Project Structure

```
project.py          # RGBImage, image processors, KNN classifier
image_viewer.py     # Zoomable Tkinter image viewer (generated with ChatGPT)
img/                # Sample input images
img/exp/            # Expected outputs used by the doctests
img/out/            # Generated outputs (git-ignored)
knn_data/           # Labeled training images: daytime/ and nighttime/
```

## Authors

Built with Trenton Pham for **DSC 20: Programming and Basic Data Structures for Data Science** at UC San Diego. The original repository is [trenton-pham/KNN-Image-Classifier](https://github.com/trenton-pham/KNN-Image-Classifier).

- **Kevin Sears**
- **Trenton Pham**:

Trenton Pham and I pair-programmed the entire project, designing and writing every class and method together: the RGBImage class, the image processing class hierarchy, all six filters, and the KNN classifier.
