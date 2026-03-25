# Project Setup Guide

Complete this guide before starting the labs to ensure your environment is properly configured.

---

## Step 1: Clone or Download the Repository

```bash
git clone <your-repo-url>
cd JupiterNotebooksAICAPCTONE
```

---

## Step 2: Create a Python Virtual Environment

### On Windows:
```bash
python -m venv venv
venv\Scripts\activate
```

### On macOS/Linux:
```bash
python3 -m venv venv
source venv/bin/activate
```

---

## Step 3: Upgrade pip

```bash
python -m pip install --upgrade pip
```

---

## Step 4: Install Required Packages

```bash
pip install -r requirements.txt
```

This will install:
- Data processing: NumPy, Pandas, Scikit-learn
- Deep Learning: TensorFlow/Keras, PyTorch
- Image Processing: OpenCV, Pillow
- Visualization: Matplotlib, Seaborn
- Jupyter: Jupyter Notebook, JupyterLab
- Utilities: TQDM, and other supporting libraries

**Installation Time:** 10-15 minutes (varies based on system and internet speed)

---

## Step 5: Prepare Your Data Directory

Create the following directory structure for your satellite images:

```
JupiterNotebooksAICAPCTONE/
└── data/
    └── images_dataSAT/
        ├── class_0_non_agri/
        │   ├── image1.tif
        │   ├── image2.tif
        │   └── ...
        └── class_1_agri/
            ├── image1.tif
            ├── image2.tif
            └── ...
```

**Note:** Place your satellite imagery files in these directories. The images should be in a common format (TIFF, PNG, JPG, etc.).

---

## Step 6: Start Jupyter Notebook

```bash
jupyter notebook
```

Or for Jupyter Lab (if you prefer):

```bash
jupyter lab
```

Your browser should automatically open with the Jupyter interface. If not, navigate to:
- Jupyter Notebook: `http://localhost:8888`
- Jupyter Lab: `http://localhost:8888/lab`

---

## Step 7: Create Notebook Files

Create notebook files in each module folder as specified in the README:

### Module 1: Data Loading
- `Module_1_Data_Loading/Lab_1_Memory_vs_Generator_Data_Loading.ipynb`
- `Module_1_Data_Loading/Lab_2_Data_Augmentation_Keras.ipynb`
- `Module_1_Data_Loading/Lab_3_Data_Augmentation_PyTorch.ipynb`

### Module 2: Model Training
- `Module_2_Model_Training/Lab_4_Keras_Classifier.ipynb`
- `Module_2_Model_Training/Lab_5_PyTorch_Classifier.ipynb`
- `Module_2_Model_Training/Lab_6_Comparative_Analysis.ipynb`

### Module 3: Vision Transformers
- `Module_3_Vision_Transformers/Lab_7_ViT_Keras.ipynb`
- `Module_3_Vision_Transformers/Lab_8_ViT_PyTorch.ipynb`
- `Module_3_Vision_Transformers/Lab_9_Integration_Evaluation.ipynb`

---

## Step 8: Verify Installation

Run this Python script to verify all packages are installed correctly:

```python
import sys
print("Python version:", sys.version)

packages = [
    'numpy', 'pandas', 'matplotlib', 'seaborn', 'sklearn',
    'tensorflow', 'keras', 'torch', 'torchvision', 
    'cv2', 'PIL', 'jupyter', 'tqdm', 'timm', 'transformers'
]

missing = []
for package in packages:
    try:
        __import__(package)
        print(f"✓ {package} installed")
    except ImportError:
        print(f"✗ {package} NOT installed")
        missing.append(package)

if missing:
    print(f"\nMissing packages: {', '.join(missing)}")
    print("Install them with: pip install " + " ".join(missing))
else:
    print("\n✓ All packages installed successfully!")
```

---

## Step 9: Environment Variables (Optional)

If you need to set custom paths or configurations, create a `.env` file in the project root:

```
DATA_PATH=./data/images_dataSAT/
MODEL_PATH=./models/
LOG_PATH=./logs/
BATCH_SIZE=8
SEED=42
```

Then load it in your notebooks using:

```python
from dotenv import load_dotenv
import os

load_dotenv()
data_path = os.getenv('DATA_PATH', './data/images_dataSAT/')
```

---

## Troubleshooting

### Issue: Package Installation Fails
**Solution:** 
- Try upgrading pip: `python -m pip install --upgrade pip`
- Install packages individually to identify which one fails
- Check your internet connection
- You may need to install build tools (on some systems)

### Issue: Jupyter Command Not Found
**Solution:**
- Make sure your virtual environment is activated
- Try: `python -m jupyter notebook`
- Or reinstall jupyter: `pip install --force-reinstall jupyter`

### Issue: CUDA/GPU Support
**Solution:**
- `torch` will run on CPU by default
- For GPU support, install the appropriate CUDA toolkit and replace torch in requirements.txt
- See: https://pytorch.org/get-started/locally/

### Issue: Memory Issues During Training
**Solution:**
- Reduce batch size in the notebooks
- Close other applications
- Consider using smaller subset of data for testing
- Use mixed precision training if available

### Issue: Data Not Found
**Solution:**
- Verify the data directory structure matches the `data/images_dataSAT/` layout
- Check file paths in notebooks are correct
- Use absolute paths if relative paths don't work
- Verify image files are in supported formats

---

## GPU Setup (Optional)

If you want to use GPU acceleration:

### For NVIDIA GPUs:
```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
pip install tensorflow[and-cuda]
```

### For Apple Silicon (M1/M2/M3):
```bash
# PyTorch with MPS support is included by default
pip install tensorflow-macos tensorflow-metal
```

---

## Next Steps

1. Verify your setup is complete using Step 8
2. Navigate to `Module_1_Data_Loading/Lab_1_Memory_vs_Generator_Data_Loading.ipynb`
3. Start working through the labs in order
4. Refer to SUBMISSION_CHECKLIST.md to track your progress
5. Use the utils/ functions where applicable

---

## Additional Resources

- **Keras Documentation:** https://keras.io/
- **PyTorch Documentation:** https://pytorch.org/docs/
- **TensorFlow Guide:** https://www.tensorflow.org/guide
- **Jupyter Notebook Tips:** https://jupyter-notebook.readthedocs.io/
- **Vision Transformers:** https://arxiv.org/abs/2010.11929

---

## Getting Help

If you encounter issues:
1. Check this setup guide first
2. Search for the error message online
3. Consult the package documentation
4. Review the troubleshooting section above
5. Contact your instructor if issues persist

---

**Setup Complete!** 🎉 You're ready to start the labs.
