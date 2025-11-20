# Image Compression Demonstration

Interactive Jupyter notebook demonstrating various image compression techniques.

## 🚀 Live Demo

Visit the live demo: [Image Compression Demo](https://yourusername.github.io/multimedia_image_classification/)

## 📚 Features

- **JPEG Optimized Compression** - Progressive JPEG with quality optimization
- **WebP Lossy Compression** - Modern format with superior compression ratios
- **WebP Lossless Compression** - Perfect quality preservation
- **Quality vs. File Size Analysis** - Interactive charts and visualizations
- **Compression Method Comparison** - Side-by-side comparisons

## 🛠️ Technologies

- Python 3.11+
- Pillow (PIL)
- Matplotlib
- NumPy
- Jupyter Notebook

## 💻 Local Setup

1. Clone the repository:
```bash
git clone https://github.com/yourusername/multimedia_image_classification.git
cd multimedia_image_classification
```

2. Create a virtual environment:
```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Run the notebook:
```bash
jupyter notebook image_compression_demo.ipynb
```

## 📁 Project Structure

```
multimedia_image_classification/
├── image_compression_demo.ipynb  # Main notebook
├── requirements.txt              # Python dependencies
├── output/                       # Output directory (auto-created)
│   ├── compressed/              # Compressed files
│   ├── decompressed/            # Decompressed images
│   └── webp/                    # WebP format files
└── .github/
    └── workflows/
        └── deploy-notebook.yml  # GitHub Actions workflow
```

## 🌐 Deployment

This project uses GitHub Actions to automatically convert the Jupyter notebook to HTML and deploy it to GitHub Pages.

### Setup GitHub Pages:

1. Go to repository **Settings** → **Pages**
2. Under **Source**, select **GitHub Actions**
3. Push to the `main` branch to trigger deployment

The workflow will:
- Convert the notebook to HTML
- Create a beautiful landing page
- Deploy everything to GitHub Pages

## 📝 Usage Examples

### Basic Compression/Decompression
```python
from PIL import Image
compress_and_save_image("input.png", "output.cmp", method='jpeg_optimized', quality=75)
decompress_and_save_image("output.cmp", "restored.png")
```

### WebP Compression
```python
compress_webp_lossy("input.png", "output.webp", quality=75)
compress_webp_lossless("input.png", "output_lossless.webp")
```

## 📊 Key Takeaways

- WebP provides better compression than JPEG at similar quality levels
- Lossless WebP is ideal when quality cannot be compromised
- Quality levels 70-85 offer the best balance for most use cases
- Progressive JPEG improves user experience on slow connections

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available under the MIT License.

## 👤 Author

Your Name - [@yourusername](https://github.com/yourusername)

---

**Note:** Make sure to add an `img.png` file to the root directory before running the notebook examples.
