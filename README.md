# 🫁 COVID-19 Chest X-Ray Classification
4-class classification (COVID / Lung Opacity / Normal / Viral Pneumonia)

## Results
| Model | Accuracy | Macro F1 | AUC-ROC |
|---|---|---|---|
| EfficientNet-B3 | 88.84% | 0.90 | 0.979 |
| ViT-B/16 | 91.11% | 0.92 | 0.989 |
| **Ensemble** | **92.20%** | - | - |

## Key Features
- Architecture comparison: CNN vs Transformer
- Grad-CAM explainability per diagnosis class
- Dataset: COVID-19 Radiography Database (8,000 images)
- Stack: PyTorch, timm, albumentations