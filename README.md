
---

# 🐶🐱 Dog vs Cat Classifier using CNN

This project implements a **Convolutional Neural Network (CNN)** using **TensorFlow/Keras** to classify images of dogs and cats.
The model has been trained on labeled image data and achieves reliable accuracy in distinguishing between the two classes.

---

## 📌 Model Architecture

The classifier is built using **Sequential CNN layers** with **Batch Normalization, MaxPooling, Dropout, and Dense layers**.



---
## 🛠️ Requirements

* Python 3.x
* TensorFlow / Keras
* NumPy
* OpenCV
* Matplotlib
---
## 🚀 How to Use

1. **Clone this repository**

   ```bash
   git clone https://github.com/your-username/dog-vs-cat-classifier.git
   cd dog-vs-cat-classifier
   ```

2. **Install dependencies**

   ```bash
   pip install tensorflow opencv-python matplotlib numpy
   ```

3. **Load the pre-trained model**

   ```python
   from tensorflow.keras.models import load_model

   model = load_model("dog_cat_classifier.h5")
   ```

4. **Test the model with your own images**

   ```python
   import cv2
   import matplotlib.pyplot as plt
    
    # Load and preprocess test image
    test_img = cv2.imread('/content/dog_test.jpg')
    test_img = cv2.resize(test_img, (256, 256))
    test_input = test_img.reshape((1, 256, 256, 3)) / 255.0   # normalize if trained with normalization
    
    # Prediction
    prediction = model.predict(test_input)
    
    if prediction[0][0] == 1:
        print("🐶 Dog")
    else:
        print("🐱 Cat")
    
    plt.imshow(cv2.cvtColor(test_img, cv2.COLOR_BGR2RGB))
    plt.show()
   

---

## 📊 Training Details

* **Input shape**: (256, 256, 3)
* **Optimizer**: Adam
* **Loss Function**: Binary Crossentropy
* **Activation**: ReLU (hidden layers), Sigmoid (output)
* **Regularization**: Dropout layers

---

## 📜 License

This project is open-source and available under the **MIT License**.

---
