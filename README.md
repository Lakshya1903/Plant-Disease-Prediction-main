# 🌿 Plant Disease Detection using CNN

Detect plant diseases from leaf images using a Convolutional Neural Network, trained on the **PlantVillage Dataset** and deployed via **Streamlit**.

---

## 📊 Model Summary

- **Architecture**: CNN (2 Conv + Dense layers)
- **Accuracy**: 87.82% on validation data
- **Dataset**: 50,000+ images across 38 classes  
- **Source**: [PlantVillage Dataset](https://www.kaggle.com/datasets/abdallahalidev/plantvillage-dataset)

---

## 🧠 Training Info

- Input size: `224x224`
- Framework: TensorFlow / Keras
- Preprocessing: Rescale + Augmentation
- Loss: Categorical Crossentropy  
- Optimizer: Adam  
- Epochs: 5

