# Quick Start Guide

Get started with the AI Capstone project in 5 minutes!

---

## 🚀 Quick Setup

### 1. Clone or Download Project
```bash
git clone <repository-url>
cd JupiterNotebooksAICAPCTONE
```

### 2. Create Virtual Environment
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Start Jupyter
```bash
jupyter notebook
```

---

## 📂 Project Structure at a Glance

```
JupiterNotebooksAICAPCTONE/
├── Module_1_Data_Loading/       ← Start here (28 points)
├── Module_2_Model_Training/     ← Then here (42 points)
├── Module_3_Vision_Transformers/ ← Finally here (20 points)
├── utils/                        ← Helper functions
└── data/                         ← Place your images here
```

---

## 📋 9 Labs to Complete (100 Points)

| # | Lab | Points | Topics |
|---|-----|--------|--------|
| 1 | Memory vs Generator Data Loading | 10 | Image loading strategies |
| 2 | Data Augmentation (Keras) | 8 | Keras augmentation pipeline |
| 3 | Data Augmentation (PyTorch) | 10 | PyTorch transforms |
| 4 | Keras Classifier | 12 | CNN model building |
| 5 | PyTorch Classifier | 20 | PyTorch training loop |
| 6 | Keras vs PyTorch Comparison | 10 | Model evaluation metrics |
| 7 | Vision Transformers (Keras) | 10 | Hybrid CNN-ViT model |
| 8 | Vision Transformers (PyTorch) | 12 | Transformer architecture |
| 9 | CNN-Transformer Integration | 8 | Final evaluation |

**Target: 70+ points to pass** ✅

---

## 🎯 Step-by-Step Workflow

### For Each Lab:

1. **Open Notebook**
   - Navigate to module folder in Jupyter
   - Open the corresponding `.ipynb` file

2. **Read Instructions**
   - Read all markdown cells first
   - Understand the task requirements

3. **Add Code**
   - Implement required code in cells
   - Run cells sequentially (↑ important!)

4. **Test Results**
   - Verify outputs match expectations
   - Check visualizations are generated

5. **Document**
   - Add markdown explanations
   - Mark in SUBMISSION_CHECKLIST.md

6. **Commit to Git**
   ```bash
   git add .
   git commit -m "[Module1] Completed Lab 1"
   git push origin main
   ```

---

## 🛠 Using Utility Functions

### Load and Display Images
```python
from utils.data_loader import get_image_paths
from utils.visualization import display_images

paths = get_image_paths('./data/images_dataSAT/class_0_non_agri/')
display_images(paths[:4], n_images=4)
```

### Get Metrics
```python
from utils.model_utils import print_metrics

print_metrics(y_true, y_pred, model_name="My Model")
```

### Plot Training History
```python
from utils.visualization import plot_training_history

plot_training_history(history.history, metrics=['loss', 'accuracy'])
```

---

## 📦 Dataset Structure

Your `data/` folder should look like:
```
data/images_dataSAT/
├── class_0_non_agri/
│   ├── image1.tif
│   ├── image2.tif
│   └── ...
└── class_1_agri/
    ├── image1.tif
    ├── image2.tif
    └── ...
```

---

## 🔍 What to Do If You Get Stuck

| Problem | Solution |
|---------|----------|
| Can't import packages | Check virtual environment: `pip list` |
| Can't find data | Verify `data/images_dataSAT/` structure |
| Kernel dies | Reduce batch size or restart kernel |
| GPU not working | It's okay, CPU will work fine |
| Forgotten task format | Check SUBMISSION_CHECKLIST.md |

See **SETUP.md** for detailed troubleshooting.

---

## ✅ Before Final Submission

- [ ] All 9 labs completed
- [ ] No cell errors when running top-to-bottom
- [ ] All visualizations generated
- [ ] Checked SUBMISSION_CHECKLIST.md
- [ ] Committed all code to Git
- [ ] Repository is public/shareable

---

## 📚 Useful Resources

- **Keras:** https://keras.io/guides/
- **PyTorch:** https://pytorch.org/tutorials/
- **Data Science:** https://scikit-learn.org/
- **Visualization:** https://matplotlib.org/

---

## 🎓 Quick Reference: Key Concepts

### Deep Learning Frameworks

**Keras (TensorFlow)**
- Easy to use, high-level API
- Good for prototyping
- Great documentation

**PyTorch**
- More control and flexibility
- Research-friendly
- Easier debugging

### Vision Transformers

Modern architecture combining:
- **CNN:** Extract spatial features
- **Transformer:** Capture global context
- **Hybrid:** Best of both worlds

---

## 📞 Need Help?

1. **Check documentation:** See README.md, SETUP.md, PROJECT_STRUCTURE.md
2. **Review code examples:** Look at similar completed labs
3. **Read error messages carefully:** They usually tell you what's wrong
4. **Search online:** Most errors are documented on StackOverflow

---

## 🎉 Ready?

```bash
# Activate environment
source venv/bin/activate  # or: venv\Scripts\activate (Windows)

# Start Jupyter
jupyter notebook

# Open first lab:
# Module_1_Data_Loading/Lab_1_Memory_vs_Generator_Data_Loading.ipynb
```

**Good luck! You've got this! 💪**

---

*For comprehensive documentation, see README.md*
