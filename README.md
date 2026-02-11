
---

## 🔍 Exploratory Data Analysis (EDA)

- Visual inspection of sample images from each class
- Disease-specific morphological reasoning (lesions, streaks, texture patterns)
- Identification of visual similarities between certain disease classes
- Explicit assumptions documented (single disease per image, correct labeling, consistent acquisition)

Numeric EDA was deliberately avoided as it provides limited insight for image-based tasks.

---

## 🧠 Modeling Strategy

Given the **very small dataset size**, multiple models were evaluated with a focus on **generalization**, not just accuracy.

### Models Implemented

1. **Baseline CNN**
   - Demonstrates overfitting behavior
2. **CNN with Data Augmentation**
   - Uses biologically meaningful augmentations
3. **Capacity-Controlled CNN (Global Average Pooling)**
   - Reduces model parameters by >99%
4. **Transfer Learning (MobileNetV2 – Frozen)**
   - Evaluates pretrained ImageNet features
5. **Transfer Learning (MobileNetV2 – Partial Fine-tuning)**
   - Limited domain adaptation with low learning rate

---

## 📊 Model Comparison

| Model | Parameters | Data Augmentation | Validation Accuracy | Observed Behavior |
|------|-----------|------------------|--------------------|------------------|
| Baseline CNN | ~11.1M | ❌ No | 82.61% | Severe overfitting |
| Augmented CNN | ~11.1M | ✅ Yes | **82.61%** | Best generalization |
| GAP CNN | ~0.1M | ✅ Yes | 69.57% | Stable but underfitting |
| MobileNetV2 (Frozen) | ~2.3M (82K trainable) | ✅ Yes | 47.83% | Poor domain adaptation |
| MobileNetV2 (Fine-tuned) | ~2.3M | ✅ Yes | ~48–50% | Improved stability, limited gains |

---

## 🏆 Final Model Selection

**Selected Model:** CNN with Data Augmentation

**Reason:**
- Highest stable validation accuracy
- Reduced overfitting compared to baseline
- Learns domain-specific disease features more effectively than transfer learning
- Best balance between model capacity and data availability

---

## 📈 Evaluation Metrics

- Accuracy
- Precision, Recall, F1-score (classification report)
- Confusion matrix (class-wise error analysis)

Recall is emphasized due to the high cost of false negatives in agricultural disease detection.

---

## ⚠️ Challenges Faced

- Extremely small dataset (119 images)
- High overfitting risk
- Visual similarity between disease classes
- Ineffective transfer learning due to domain mismatch

Each challenge is explicitly addressed with appropriate mitigation strategies.

---

## 🚧 Limitations & Future Work

**Limitations**
- Limited dataset size
- Single-source image acquisition
- No evaluation on field-captured mobile images

**Future Improvements**
- Collect multi-location, multi-season datasets
- Include healthy leaf samples
- Explore few-shot or self-supervised learning
- Integrate explainability methods (e.g., Grad-CAM)
- Deploy lightweight models on edge/mobile devices

---

## 🛠️ Tools & Technologies

- Python
- TensorFlow / Keras
- NumPy, Matplotlib, Seaborn
- Scikit-learn
- Google Colab

---

## ▶️ How to Run

1. Clone the repository
2. Install dependencies:
```bash
pip install -r requirements.txt
