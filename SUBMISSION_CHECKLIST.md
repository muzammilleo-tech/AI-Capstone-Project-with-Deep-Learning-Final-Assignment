# Submission Checklist

Use this checklist to track your progress through all 9 labs. Ensure all items are completed before final submission.

---

## Module 1: Data Loading and Augmentation (28 points)

### Lab 1: Memory-Based vs Generator-Based Data Loading (10 points)
- [ ] **Task 1:** Image shape determined and displayed
- [ ] **Task 2:** First four images from class_0_non_agri displayed
- [ ] **Task 3:** agri_images_paths list created, sorted, and saved
- [ ] **Task 4:** Agricultural images count obtained from class_1_agri directory
- [ ] **Code Quality:** Well-commented and documented

---

### Lab 2: Data Augmentation Using Keras (8 points)
- [ ] **Task 1:** all_image_paths list created from both class folders
- [ ] **Task 2:** temp list created with image paths and labels; 5 random samples printed
- [ ] **Task 3:** Data batch generated with batch size = 8 using custom_data_generator
- [ ] **Task 4:** Validation data created with batch size = 8
- [ ] **Code Quality:** Well-commented and documented

---

### Lab 3: Data Augmentation Using PyTorch (10 points)
- [ ] **Task 1:** custom_transform defined with:
  - [ ] Image resizing to 64x64
  - [ ] RandomHorizontalFlip (p=0.5)
  - [ ] RandomVerticalFlip (p=0.2)
  - [ ] RandomRotation (45°)
- [ ] **Task 2:** Dataset loaded using datasets.ImageFolder with custom_transform
- [ ] **Task 3:** Class names and indices printed from imagefolder_dataset
- [ ] **Task 4:** Image shapes retrieved and displayed from batch in imagefolder_loader
- [ ] **Task 5:** Images displayed in custom loader batch
- [ ] **Code Quality:** Well-commented and documented

---

## Module 2: Model Training and Evaluation (42 points)

### Lab 4: Keras-Based Classifier (12 points)
- [ ] **Task 1:** fnames list created by walking through dataset_path
- [ ] **Task 2:** validation_generator created
- [ ] **Task 3:** Total CNN model layers counted
- [ ] **Task 4:** CNN model created with 4 Conv2D and 5 Dense layers, compiled
- [ ] **Task 5:** Checkpoint callback defined with max accuracy monitoring
- [ ] **Task 6:** Training and validation loss curves plotted
- [ ] **Code Quality:** Well-commented and documented

---

### Lab 5: PyTorch-Based Classifier (20 points)
- [ ] **Task 1:** Random initialization usefulness explained
- [ ] **Task 2:** train_transform pipeline defined
- [ ] **Task 3:** val_transform pipeline defined
- [ ] **Task 4:** val_loader created for validation dataset
- [ ] **Task 5:** tqdm purpose explained
- [ ] **Task 6:** Explanation provided for resetting train_loss, train_correct, train_total per epoch
- [ ] **Task 7:** Explanation provided for using torch.no_grad() in validation loop
- [ ] **Task 8:** Two metrics listed for evaluating training performance
- [ ] **Task 9:** Model training loss plotted
- [ ] **Task 10:** Predictions (all_preds) and ground truth (all_labels) retrieved from val_loader
- [ ] **Code Quality:** Well-commented and documented

---

### Lab 6: Comparative Analysis of Keras and PyTorch (10 points)
- [ ] **Task 1:** Explanation of `preds > 0.5` in the provided line
- [ ] **Task 2:** Keras model metrics printed using print_metrics
- [ ] **Task 3:** F1-score significance explained
- [ ] **Task 4:** PyTorch model metrics printed using print_metrics
- [ ] **Task 5:** False negatives count from PyTorch confusion matrix
- [ ] **Code Quality:** Well-commented and documented

---

## Module 3: Vision Transformers (20 points)

### Lab 7: Vision Transformers in Keras (10 points)
- [ ] **Task 1:** Pre-trained CNN model loaded and summarized
- [ ] **Task 2:** Feature extraction layer identified in feature_layer_name
- [ ] **Task 3:** Hybrid model defined using build_cnn_vit_hybrid
- [ ] **Task 4:** hybrid_model compiled
- [ ] **Task 5:** Training configuration set
- [ ] **Code Quality:** Well-commented and documented

---

### Lab 8: Vision Transformers in PyTorch (12 points)
- [ ] **Task 1:** train_transform defined
- [ ] **Task 2:** val_transform defined
- [ ] **Task 3:** train_loader and val_loader created
- [ ] **Task 4:** CNN-ViT model trained with:
  - [ ] epochs = 5
  - [ ] attention_heads = 12
  - [ ] embed_dim = 768
  - [ ] transformer_block_depth = 12
- [ ] **Task 5:** Validation loss comparison plotted (model vs model_test)
- [ ] **Task 6:** Training time comparison plotted
- [ ] **Code Quality:** Well-commented and documented

---

### Lab 9: CNN-Transformer Integration Evaluation (8 points)
- [ ] **Task 1:** Dataset directory, data loader, and model hyperparameters defined
- [ ] **Task 2:** PyTorch model instantiated
- [ ] **Task 3:** KerasViT model evaluation metrics printed (label: "Keras CNN-ViT Hybrid Model")
- [ ] **Task 4:** PyTorchViT model evaluation metrics printed (label: "PyTorch CNN-ViT Hybrid Model")
- [ ] **Code Quality:** Well-commented and documented

---

## Overall Project Quality (10 points)

- [ ] All code is properly documented with comments
- [ ] All notebooks run without errors
- [ ] Markdown explanations are clear and concise
- [ ] Visualizations are properly labeled and formatted
- [ ] Code follows Python best practices and PEP 8 conventions
- [ ] README is complete and informative
- [ ] Project structure is well-organized
- [ ] No hardcoded values or paths (use configuration where appropriate)

---

## Final Verification

Before submission:
- [ ] All 9 lab notebooks are complete
- [ ] All 90 tasks are completed (10+8+10+12+20+10+10+12+8)
- [ ] No cells have errors when run sequentially
- [ ] All visualizations are generated
- [ ] README.md is updated with any custom information
- [ ] Project is committed to GitHub with meaningful commit messages
- [ ] Repository is public or shared appropriately for grading

---

## Estimated Points

| Lab | Total Points | Completed |
|-----|-------------|-----------|
| Lab 1 | 10 | ☐ |
| Lab 2 | 8 | ☐ |
| Lab 3 | 10 | ☐ |
| Lab 4 | 12 | ☐ |
| Lab 5 | 20 | ☐ |
| Lab 6 | 10 | ☐ |
| Lab 7 | 10 | ☐ |
| Lab 8 | 12 | ☐ |
| Lab 9 | 8 | ☐ |
| **TOTAL** | **100** | **☐** |

Target: **70 points minimum to pass**

---

*Last Updated: March 2026*
