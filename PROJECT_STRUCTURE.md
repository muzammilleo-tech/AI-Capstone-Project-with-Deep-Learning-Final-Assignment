# Project Structure Documentation

## Directory Layout

```
JupiterNotebooksAICAPCTONE/
│
├── Module_1_Data_Loading/
│   ├── Lab_1_Memory_vs_Generator_Data_Loading.ipynb      # (10 points)
│   ├── Lab_2_Data_Augmentation_Keras.ipynb               # (8 points)
│   └── Lab_3_Data_Augmentation_PyTorch.ipynb             # (10 points)
│
├── Module_2_Model_Training/
│   ├── Lab_4_Keras_Classifier.ipynb                      # (12 points)
│   ├── Lab_5_PyTorch_Classifier.ipynb                    # (20 points)
│   └── Lab_6_Comparative_Analysis.ipynb                  # (10 points)
│
├── Module_3_Vision_Transformers/
│   ├── Lab_7_ViT_Keras.ipynb                             # (10 points)
│   ├── Lab_8_ViT_PyTorch.ipynb                           # (12 points)
│   └── Lab_9_Integration_Evaluation.ipynb                # (8 points)
│
├── utils/
│   ├── __init__.py              # Package initialization
│   ├── data_loader.py           # Data loading utilities
│   ├── visualization.py         # Plotting and visualization functions
│   └── model_utils.py           # Model building and evaluation utilities
│
├── data/
│   └── images_dataSAT/
│       ├── class_0_non_agri/    # Non-agricultural land images
│       └── class_1_agri/        # Agricultural land images
│
├── models/                      # Saved model files (created at runtime)
├── logs/                        # Training logs and checkpoints
├── output/                      # Generated outputs and results
│
├── README.md                    # Main project documentation
├── SETUP.md                     # Setup and installation guide
├── SUBMISSION_CHECKLIST.md      # Task completion checklist
├── PROJECT_STRUCTURE.md         # This file
├── CONTRIBUTING.md              # Contribution guidelines
├── requirements.txt             # Python dependencies
├── LICENSE                      # MIT License
└── .gitignore                   # Git ignore rules
```

---

## Directory Descriptions

### Module Directories

#### `Module_1_Data_Loading/`
**Purpose:** Learn different data loading strategies for satellite imagery.

Labs focus on:
- Memory-efficient vs generator-based loading
- Data augmentation using Keras
- Data augmentation using PyTorch

#### `Module_2_Model_Training/`
**Purpose:** Implement and train classification models.

Labs focus on:
- Building CNN models with Keras
- Implementing models with PyTorch
- Comparing framework approaches

#### `Module_3_Vision_Transformers/`
**Purpose:** Advanced architectures combining CNNs with Vision Transformers.

Labs focus on:
- Hybrid CNN-ViT models in Keras
- Hybrid CNN-ViT models in PyTorch
- Integration and evaluation

### `utils/` Directory

Reusable utility functions organized by category:

**`data_loader.py`**
- `get_image_paths()` - List all images in directory
- `get_image_count()` - Count images in directory
- `load_images_from_dir()` - Load images into memory
- `create_image_label_pairs()` - Create training pairs
- `split_data()` - Train/val/test split
- `normalize_images()` - Normalize pixel values

**`visualization.py`**
- `display_images()` - Show image grids
- `plot_image_distribution()` - Show class distribution
- `plot_training_history()` - Plot metrics over epochs
- `plot_confusion_matrix()` - Display confusion matrix
- `plot_multiple_metrics()` - Compare metric values
- `compare_model_metrics()` - Compare models side-by-side
- `plot_loss_curves()` - Visualize loss curves

**`model_utils.py`**
- `count_model_layers()` - Count total layers
- `calculate_metrics()` - Compute accuracy, precision, recall, F1
- `get_confusion_matrix()` - Generate confusion matrix
- `print_metrics()` - Display formatted metrics
- `count_parameters()` - Count model parameters
- `get_false_negatives()` - Extract FN from confusion matrix
- and more...

### `data/` Directory

**Location for dataset:**
```
data/
└── images_dataSAT/
    ├── class_0_non_agri/
    │   ├── img_001.tif
    │   ├── img_002.tif
    │   └── ...
    └── class_1_agri/
        ├── img_001.tif
        ├── img_002.tif
        └── ...
```

⚠️ **Note:** Images should be placed here but are NOT included in version control (see `.gitignore`)

### `models/`, `logs/`, `output/` Directories

Created automatically during notebook execution:

- **`models/`** - Saved model files (.h5, .pth, etc.)
- **`logs/`** - Training logs and checkpoints
- **`output/`** - Generated plots, results, and analysis

---

## File Types

### Jupyter Notebooks (`.ipynb`)

Each lab is a Jupyter notebook containing:
- **Markdown cells** - Instructions and explanations
- **Code cells** - Implementation of tasks
- **Output cells** - Results and visualizations

### Python Modules (`.py`)

Located in `utils/`:
- Reusable functions for common operations
- Can be imported: `from utils.data_loader import get_image_paths`

### Configuration Files

- **`requirements.txt`** - Python package versions
- **`.gitignore`** - Files to exclude from version control
- **`LICENSE`** - MIT License for the project

### Documentation Files (`.md`)

- **`README.md`** - Main project overview
- **`SETUP.md`** - Installation and setup instructions
- **`SUBMISSION_CHECKLIST.md`** - Task tracking
- **`CONTRIBUTING.md`** - Guidelines for contributions
- **`PROJECT_STRUCTURE.md`** - This file

---

## Workflow

### Typical Lab Workflow

1. **Start Lab Notebook**
   - Open notebook from appropriate module folder
   - Read markdown instructions
   - Execute code cells sequentially

2. **Import Utilities**
   ```python
   from utils.data_loader import get_image_paths, load_images_from_dir
   from utils.visualization import display_images, plot_training_history
   from utils.model_utils import print_metrics, calculate_metrics
   ```

3. **Load and Prepare Data**
   - Use `utils.data_loader` functions
   - Create image paths and labels
   - Split into train/validation/test sets

4. **Build and Train Model**
   - Use Keras or PyTorch
   - Monitor training with `utils.visualization`
   - Save trained models to `models/` directory

5. **Evaluate and Report**
   - Use `utils.model_utils` for metrics
   - Generate visualizations
   - Document results with markdown and plots

6. **Save and Commit**
   - Completed notebooks saved with outputs
   - Commit to Git with meaningful messages
   - Push to GitHub for submission

---

## Key Patterns

### Data Loading Pattern

```python
from utils.data_loader import get_image_paths, create_image_label_pairs

paths, labels = create_image_label_pairs(
    './data/images_dataSAT/class_0_non_agri/',
    './data/images_dataSAT/class_1_agri/'
)
print(f"Total samples: {len(paths)}")
```

### Visualization Pattern

```python
from utils.visualization import display_images, plot_training_history

display_images(paths[:4], labels[:4], n_images=4)
plot_training_history(history.history, metrics=['loss', 'accuracy'])
```

### Evaluation Pattern

```python
from utils.model_utils import print_metrics, plot_confusion_matrix

print_metrics(y_true, y_pred, model_name="Keras CNN-ViT Hybrid Model")
cm = get_confusion_matrix(y_true, y_pred)
plot_confusion_matrix(cm, class_names=['Non-Agri', 'Agri'])
```

---

## Best Practices

### Code Organization

✅ **DO:**
- Keep related code together in classes or functions
- Use meaningful variable names
- Add comments for complex logic
- Import utilities at the top of notebooks

❌ **DON'T:**
- Repeat code (use functions and loops)
- Use single-letter variables (except i, j in loops)
- Ignore errors silently
- Hardcode paths (use configuration)

### Notebook Organization

✅ **DO:**
- Use markdown cells for section headers
- Group related code cells
- Include output visualizations
- Add markdown explanations before complex code

❌ **DON'T:**
- Mix unrelated tasks in one cell
- Skip explaining results
- Leave error output visible
- Use unclear variable names

### Version Control

✅ **DO:**
- Commit working code with meaningful messages
- Push frequently to GitHub
- Document significant changes
- Review code before committing

❌ **DON'T:**
- Commit broken code
- Use vague commit messages
- Forget to push changes
- Commit large data files (use `.gitignore`)

---

## Performance Considerations

### Memory Usage

- Use generators for large datasets instead of loading all images
- Process images in batches
- Clean up variables when done: `del variable_name`

### Computation Time

- Test code on small subsets first
- Use appropriate batch sizes
- Monitor GPU/CPU usage
- Save checkpoints during training

### Storage

- Models saved to `models/` directory
- Logs saved to `logs/` directory
- Data files NOT committed (see `.gitignore`)

---

## Getting Help

1. Check **README.md** for overview
2. Check **SETUP.md** for installation issues
3. Check **SUBMISSION_CHECKLIST.md** for task requirements
4. Review **CONTRIBUTING.md** for code standards
5. Check specific lab instructions
6. Consult online documentation for frameworks

---

*Last Updated: March 2026*
