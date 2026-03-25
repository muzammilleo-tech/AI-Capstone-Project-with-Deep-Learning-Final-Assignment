# Complete File Index & Documentation Guide

This document provides a comprehensive guide to all files in the project.

---

## 📋 Quick Navigation

**New to the project?** Start here:
1. [QUICKSTART.md](QUICKSTART.md) - Get running in 5 minutes
2. [README.md](README.md) - Full project overview
3. [SETUP.md](SETUP.md) - Detailed setup instructions

**Need specific information?**
- Project structure → [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md)
- File listing → This document (INDEX.md)
- Contributing code → [CONTRIBUTING.md](CONTRIBUTING.md)
- Tracking progress → [SUBMISSION_CHECKLIST.md](SUBMISSION_CHECKLIST.md)
- Dataset info → [data/README.md](data/README.md)

---

## 📁 Root Level Files

### Documentation Files (`.md`)

| File | Purpose | Read Time |
|------|---------|-----------|
| [README.md](README.md) | Main project overview, structure, and lab descriptions | 10 min |
| [QUICKSTART.md](QUICKSTART.md) | Fast setup guide (5-minute version) | 5 min |
| [SETUP.md](SETUP.md) | Detailed installation & troubleshooting | 15 min |
| [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md) | Complete directory layout explanation | 10 min |
| [SUBMISSION_CHECKLIST.md](SUBMISSION_CHECKLIST.md) | Task tracking for all 9 labs | 5 min |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Code standards & contribution guidelines | 5 min |
| [INDEX.md](INDEX.md) | This file - complete file reference | 5 min |

### Configuration Files

| File | Purpose |
|------|---------|
| [requirements.txt](requirements.txt) | Python package dependencies & versions |
| [.env.example](.env.example) | Environment variable template |
| [.gitignore](.gitignore) | Git ignore rules for Python/Jupyter |
| [.gitattributes](.gitattributes) | Git line ending configuration |
| [LICENSE](LICENSE) | MIT License for the project |

---

## 🎓 Lab Notebooks Directories

### Module 1: Data Loading (28 points)

| File | Task | Points | Topics |
|------|------|--------|--------|
| [Module_1_Data_Loading/Lab_1_Memory_vs_Generator_Data_Loading.ipynb](Module_1_Data_Loading/Lab_1_Memory_vs_Generator_Data_Loading.ipynb) | Complete | 10 | Image I/O, shape analysis, image paths |
| [Module_1_Data_Loading/Lab_2_Data_Augmentation_Keras.ipynb](Module_1_Data_Loading/Lab_2_Data_Augmentation_Keras.ipynb) | Complete | 8 | Keras augmentation, batch generation |
| [Module_1_Data_Loading/Lab_3_Data_Augmentation_PyTorch.ipynb](Module_1_Data_Loading/Lab_3_Data_Augmentation_PyTorch.ipynb) | Complete | 10 | PyTorch transforms, data loaders |

### Module 2: Model Training (42 points)

| File | Task | Points | Topics |
|------|------|--------|--------|
| [Module_2_Model_Training/Lab_4_Keras_Classifier.ipynb](Module_2_Model_Training/Lab_4_Keras_Classifier.ipynb) | Complete | 12 | Keras CNN, validation, checkpoints |
| [Module_2_Model_Training/Lab_5_PyTorch_Classifier.ipynb](Module_2_Model_Training/Lab_5_PyTorch_Classifier.ipynb) | Complete | 20 | PyTorch training loop, TQDM, metrics |
| [Module_2_Model_Training/Lab_6_Comparative_Analysis.ipynb](Module_2_Model_Training/Lab_6_Comparative_Analysis.ipynb) | Complete | 10 | Framework comparison, metrics, confusion matrix |

### Module 3: Vision Transformers (20 points)

| File | Task | Points | Topics |
|------|------|--------|--------|
| [Module_3_Vision_Transformers/Lab_7_ViT_Keras.ipynb](Module_3_Vision_Transformers/Lab_7_ViT_Keras.ipynb) | Complete | 10 | Keras ViT, hybrid models, pre-trained models |
| [Module_3_Vision_Transformers/Lab_8_ViT_PyTorch.ipynb](Module_3_Vision_Transformers/Lab_8_ViT_PyTorch.ipynb) | Complete | 12 | PyTorch ViT, attention heads, training comparison |
| [Module_3_Vision_Transformers/Lab_9_Integration_Evaluation.ipynb](Module_3_Vision_Transformers/Lab_9_Integration_Evaluation.ipynb) | Complete | 8 | Final integration, evaluation metrics |

---

## 🛠️ Utility Modules (Python)

Located in `utils/` directory:

### [utils/__init__.py](utils/__init__.py)
Package initialization file. Enables importing:
```python
from utils import data_loader, visualization, model_utils
```

### [utils/data_loader.py](utils/data_loader.py)
Data loading and preprocessing utilities:
- `get_image_paths()` - List images in directory
- `get_image_count()` - Count images
- `load_images_from_dir()` - Load images to memory
- `create_image_label_pairs()` - Create training pairs
- `split_data()` - Train/val/test split
- `normalize_images()` - Normalize pixel values

**Usage:**
```python
from utils.data_loader import get_image_paths, create_image_label_pairs
```

### [utils/visualization.py](utils/visualization.py)
Plotting and visualization utilities:
- `display_images()` - Show image grids
- `plot_image_distribution()` - Class distribution
- `plot_training_history()` - Training metrics
- `plot_confusion_matrix()` - Confusion matrix heatmap
- `plot_multiple_metrics()` - Metric comparison
- `compare_model_metrics()` - Model comparison
- `plot_loss_curves()` - Loss visualization

**Usage:**
```python
from utils.visualization import display_images, plot_training_history
```

### [utils/model_utils.py](utils/model_utils.py)
Model building and evaluation utilities:
- `count_model_layers()` - Count model layers
- `calculate_metrics()` - Classification metrics
- `get_confusion_matrix()` - Generate confusion matrix
- `print_metrics()` - Display formatted metrics
- `count_parameters()` - Count model parameters
- `get_false_negatives()` - Extract FN from confusion matrix
- `print_model_summary()` - Model information

**Usage:**
```python
from utils.model_utils import print_metrics, calculate_metrics
```

---

## 📦 Data Directories

### [data/README.md](data/README.md)
Dataset documentation and loading guide:
- Directory structure
- Image specifications
- How to add your data
- Loading code examples
- Troubleshooting

### [data/images_dataSAT/class_0_non_agri/](data/images_dataSAT/class_0_non_agri/)
**Purpose:** Non-agricultural satellite images (Label: 0)
- Place all non-agricultural land images here
- Include urban, water, forest, barren areas

### [data/images_dataSAT/class_1_agri/](data/images_dataSAT/class_1_agri/)
**Purpose:** Agricultural satellite images (Label: 1)
- Place all agricultural land images here
- Include crop fields, farmland, cultivated areas

---

## 📊 Generated Directories (Runtime)

These directories are created automatically when running notebooks:

| Directory | Contents | Location |
|-----------|----------|----------|
| `models/` | Saved model files (.h5, .pt, .pth) | Root |
| `logs/` | Training logs, checkpoints | Root |
| `output/` | Generated plots, analysis results | Root |

---

## 🔍 File Quick-Reference Table

### By File Type

#### Python Files (`.py`)
- **`utils/data_loader.py`** - Data utilities (303 lines)
- **`utils/visualization.py`** - Plotting utilities (289 lines)
- **`utils/model_utils.py`** - Model utilities (265 lines)
- **`utils/__init__.py`** - Package init (9 lines)

#### Jupyter Notebooks (`.ipynb`)
- **9 lab notebooks** - See section above
- None committed yet (you'll create these)

#### Markdown Documentation (`.md`)
- **README.md** - Main documentation (500+ lines)
- **SETUP.md** - Setup guide (350+ lines)
- **QUICKSTART.md** - Quick start (200+ lines)
- **PROJECT_STRUCTURE.md** - Structure guide (400+ lines)
- **SUBMISSION_CHECKLIST.md** - Task tracking (250+ lines)
- **CONTRIBUTING.md** - Contributing guide (80+ lines)
- **data/README.md** - Dataset guide (280+ lines)
- **INDEX.md** - This file

#### Configuration Files
- **requirements.txt** - 30+ packages listed
- **.gitignore** - 60+ rules
- **.gitattributes** - Line ending rules
- **.env.example** - Configuration template

---

## 🎯 Usage Flow

### Getting Started
1. Clone repository
2. Read [QUICKSTART.md](QUICKSTART.md)
3. Follow [SETUP.md](SETUP.md) for installation
4. Review [README.md](README.md) for overview

### During Development
1. Check [SUBMISSION_CHECKLIST.md](SUBMISSION_CHECKLIST.md) for tasks
2. Reference specific lab instructions
3. Use utility functions from `utils/`
4. Update checklist as you complete tasks

### Before Submission
1. Verify all 9 labs complete
2. Run through [SUBMISSION_CHECKLIST.md](SUBMISSION_CHECKLIST.md)
3. Check code follows [CONTRIBUTING.md](CONTRIBUTING.md) standards
4. Commit all code to GitHub

---

## 📚 Documentation by Topic

### Getting Started
- [QUICKSTART.md](QUICKSTART.md) - 5-minute setup
- [SETUP.md](SETUP.md) - Full installation guide
- [README.md](README.md) - Project overview

### Understanding the Project
- [README.md](README.md) - Lab descriptions
- [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md) - Directory layout
- [This file](INDEX.md) - File reference

### Using Utilities
- [utils/data_loader.py](utils/data_loader.py) - Load image data
- [utils/visualization.py](utils/visualization.py) - Create plots
- [utils/model_utils.py](utils/model_utils.py) - Build/evaluate models

### Following Guidelines
- [CONTRIBUTING.md](CONTRIBUTING.md) - Code standards
- [SUBMISSION_CHECKLIST.md](SUBMISSION_CHECKLIST.md) - Task requirement checklist
- [data/README.md](data/README.md) - Data organization

---

## 🔗 Cross-References

### From SETUP.md
- Refers to requirements.txt for dependencies
- References .env.example for configuration
- Points to PROJECT_STRUCTURE.md for details

### From README.md
- References 9 specific lab requirements
- Links to SUBMISSION_CHECKLIST.md
- Mentions utilities in utils/

### From PROJECT_STRUCTURE.md
- Explains purpose of each directory
- Documents utility modules
- Shows example code patterns

---

## 📈 File Size & Statistics

| Category | Count | Total Lines |
|----------|-------|-------------|
| Documentation (.md) | 7 | 2,000+ |
| Python utilities (.py) | 4 | 900+ |
| Configuration files | 4 | 150+ |
| Lab notebooks | 9 | (To be created) |
| **TOTAL** | **24** | **3,000+** |

---

## 🎓 Learning Path

**Sequential reading order for full understanding:**

1. [QUICKSTART.md](QUICKSTART.md) ← Start here (5 min)
2. [README.md](README.md) ← Project overview (10 min)
3. [SETUP.md](SETUP.md) ← Setup your environment (20 min)
4. [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md) ← Understand structure (10 min)
5. [Lab notebooks](Module_1_Data_Loading/) ← Start implementing (ongoing)
6. [SUBMISSION_CHECKLIST.md](SUBMISSION_CHECKLIST.md) ← Track progress (ongoing)
7. [CONTRIBUTING.md](CONTRIBUTING.md) ← Follow standards (before commit)

---

## ✅ Pre-Submission Verification

Make sure you have:
- [ ] Read README.md and QUICKSTART.md
- [ ] Followed SETUP.md to install dependencies
- [ ] Understood PROJECT_STRUCTURE.md
- [ ] Reviewed CONTRIBUTING.md for standards
- [ ] Created all 9 lab notebooks
- [ ] Completed all tasks in SUBMISSION_CHECKLIST.md
- [ ] Imported and used utilities from utils/
- [ ] Added satellite images to data/images_dataSAT/
- [ ] Committed code to GitHub

---

## 🆘 Troubleshooting

**Can't find something?**
- Use Ctrl+F to search this file
- Check [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md) for directory info
- See [SETUP.md](SETUP.md) troubleshooting section

**Don't understand a concept?**
- See relevant lab notebook for examples
- Check utility module docstrings
- Review linked external resources

**Need to submit?**
- Follow [SUBMISSION_CHECKLIST.md](SUBMISSION_CHECKLIST.md)
- Ensure code follows [CONTRIBUTING.md](CONTRIBUTING.md)
- Test all notebooks run without errors

---

## 📞 Support Resources

- **Keras:** https://keras.io/
- **PyTorch:** https://pytorch.org/
- **Data:** See [data/README.md](data/README.md)
- **Code:** See [CONTRIBUTING.md](CONTRIBUTING.md)
- **Setup:** See [SETUP.md](SETUP.md)

---

*Last Updated: March 2026*

**Total Project Files: 24**  
**Total Documentation: 2,000+ lines**  
**Ready to start? → Open [QUICKSTART.md](QUICKSTART.md)**
