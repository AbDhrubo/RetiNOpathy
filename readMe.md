# Early Detection of Diabetic Retinopathy

## 📌 Project Overview
This project focuses on detecting **diabetic retinopathy** from retinal fundus images using deep learning.  
We preprocess the images, apply augmentations, train a deep neural network, and evaluate its performance using multiple metrics.  

---

## ⚙️ Features
- Preprocessing with resizing, padding, and CLAHE (optional).  
- Ordinal multilabel encoding for severity progression.  
- Data augmentation for robust training.  
- Model training with TensorFlow/Keras (mixed precision enabled).  
- Performance evaluation with metrics like **Cohen’s Kappa, F1-score, Precision, Recall**.  

---

## 📂 Project Structure
```
├── retiNopathy.ipynb # Main Jupyter notebook
├── input/ # Dataset (not included here)
├── saved_models/ # Saved model checkpoints
├── model.weights.h5 # Latest saved weights
├── history.json # Last training statistics
└── README.md # Project documentation
```

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/your-repo-link.git
cd your-repo
```
### 2. Install dependencies
```bash
pip install -r requirements.txt`
```
### 3. Prepare Dataset
- Download the Combined Augmented Dataset from [here](https://www.kaggle.com/datasets/ascanipek/eyepacs-aptos-messidor-diabetic-retinopathy).
- Unzip it in the input directory. 
- It should look something like this once you're done:
```
├── input/ 
│   ├── eyepacs-aptos-messidor-diabetic-retinopathy/
│   │   ├── augmented_resized_V2/
│   │   ├── dr_unified_v2/
```

### 4. Initialize the base model
- Download the [DenseNet Weight](https://www.kaggle.com/datasets/xhlulu/densenet-keras) Model as `.zip` file.
- Unzip it in the `input/` directory.
- Project structure after this operation:
```
├── input/ 
│   ├── eyepacs-aptos-messidor-diabetic-retinopathy/
│   │   ├── augmented_resized_V2/
│   │   ├── dr_unified_v2/
│   ├── densenet-keras/
│   │   ├── DenseNet-BC-121-32.h5
│   │   ├── DenseNet-BC-121-32-no-top.h5
│   │   ├── .
│   │   ├── .
│   │   ├── DenseNet-BC-169-32-no-top.h5
```

### 5. Run the notebook
- Open retiNopathy.ipynb and execute step by step.

### **Extra**: Evaluating a saved model 
- Make sure the models is saved as model.weights.h5 in the project root (a saved model can be found [here](https://www.kaggle.com/models/abdhrubo/retinopathy)).
- Run everything other than the cells under "Training" section of the notebook.

---

## 📊 Results
- Model trained on [Eyepacks, APTOS 2019, Messidor2](https://www.kaggle.com/datasets/ascanipek/eyepacs-aptos-messidor-diabetic-retinopathy) Datasets.  
- Final results are evaluated on **unseen test data**.  
- Performance metrics and sample predictions are provided in the notebook.  
- Model State is saved as model.weights.h5

---

## 🔮 Future Work
- Explore larger architectures (EfficientNet, Vision Transformers).  
- Ensembling multiple models.  

---

## 👩‍💻 Authors 
- **[Shahrin Hossain](https://github.com/shahrinhossain) — 210041125**
- **[Sadman Ahmed Siam](https://github.com/Sadman7890) — 210041135**
- **[Md. Abu Bakor Siddique](https://github.com/abdhrubo) — 210041137**

---

## 📜 License
This project is released under the MIT License, making it freely available for academic and research use
