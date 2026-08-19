# ✍️ Regional Handwriting Character Recognition Using CNN

A deep learning-based system for recognizing **handwritten characters from regional scripts** using a **Convolutional Neural Network (CNN)**.

The project provides an interactive **Streamlit web application** where users can upload an image of a handwritten character and receive the predicted character along with a confidence score.

---
live server
https://rmz9dy-nqiwy4zwr-arcadawebapps8.vercel.app

## 📌 Project Overview

Handwriting recognition is an important application of computer vision and artificial intelligence.

While many handwriting-recognition systems focus on English characters, regional scripts can have unique character shapes, curves, strokes, and writing styles that require specialized datasets and models.

This project aims to recognize handwritten characters from a selected regional script using a CNN.

### Workflow

```text id="x7qj5a"
       Handwritten Character Image
                    │
                    ▼
          Image Preprocessing
                    │
                    ▼
             CNN Model
                    │
                    ▼
          Feature Extraction
                    │
                    ▼
            Classification
                    │
                    ▼
        Predicted Character
                    │
                    ▼
           Confidence Score
                    │
                    ▼
           Streamlit Web App
```

---

## ✨ Features

* ✍️ Handwritten character recognition
* 🧠 CNN-based deep learning model
* 🖼️ Image upload support
* 🔤 Recognition of regional-script characters
* 📊 Prediction confidence
* 🌐 Interactive Streamlit web application
* ⚡ Fast character prediction
* 📈 Model performance evaluation
* 💾 Optional prediction history

---

## 🗣️ Supported Regional Script

The project can be adapted to different regional scripts.

For example:

```text
Tamil
Telugu
Kannada
Malayalam
Hindi
Bengali
Gujarati
Marathi
Punjabi
Odia
```

The actual supported script depends on the dataset used for training.

For example, if this project is built for Tamil handwriting:

```text
தமிழ் எழுத்து
```

the model can be trained to classify individual Tamil characters.

---

# 🧠 CNN Architecture

A Convolutional Neural Network is used to learn visual features from handwritten character images.

### Architecture

```text id="9o3k2x"
Input Image
     │
     ▼
Resize & Normalize
     │
     ▼
Conv2D
     │
     ▼
ReLU
     │
     ▼
MaxPooling
     │
     ▼
Conv2D
     │
     ▼
ReLU
     │
     ▼
MaxPooling
     │
     ▼
Conv2D
     │
     ▼
ReLU
     │
     ▼
Flatten
     │
     ▼
Dense
     │
     ▼
Dropout
     │
     ▼
Softmax
     │
     ▼
Predicted Character
```

---

# 📊 Dataset

The model requires labeled handwritten character images.

Example dataset structure:

```text id="q1j8bz"
dataset/
│
├── character_01/
│   ├── image001.png
│   ├── image002.png
│   └── ...
│
├── character_02/
│   ├── image001.png
│   ├── image002.png
│   └── ...
│
├── character_03/
│   └── ...
│
└── ...
```

Each directory represents one character class.

For example:

```text id="k6m2pv"
dataset/
├── அ/
├── ஆ/
├── இ/
├── ஈ/
├── உ/
└── ...
```

For GitHub, avoid committing a large dataset directly into the repository. Instead, provide dataset download instructions or a dataset reference.

---

# 🔄 Image Preprocessing

Handwritten images are processed before being passed to the CNN.

```text id="6ps6xq"
Original Image
      ↓
Grayscale Conversion
      ↓
Resize
      ↓
Noise Reduction
      ↓
Normalization
      ↓
Data Augmentation
      ↓
CNN
```

Typical configuration:

```text id="4h4w7u"
Image Size : 64 × 64
Channels   : Grayscale
Pixel Range: 0–1
```

---

# 🎨 Data Augmentation

Handwritten characters can have significant variations between writers.

To improve generalization, training images can be augmented using:

* Small rotations
* Width shifting
* Height shifting
* Zoom
* Slight shearing
* Small translations

This helps the model recognize characters written in different styles.

---

# 🏋️ Model Training

Example training configuration:

```text id="5n5p8z"
Optimizer    : Adam
Loss         : Categorical Cross Entropy
Batch Size   : 32
Epochs       : 30
Activation   : ReLU
Output       : Softmax
```

The CNN learns features such as:

* Curves
* Lines
* Strokes
* Corners
* Character structure
* Local patterns

---

# 📈 Model Evaluation

The model can be evaluated using:

* Accuracy
* Precision
* Recall
* F1-score
* Confusion Matrix

Example:

```text id="g9q5b1"
Accuracy  : XX.XX%
Precision : XX.XX%
Recall    : XX.XX%
F1 Score  : XX.XX%
```

> Replace these example values with your actual model results.

A confusion matrix is particularly useful because visually similar regional characters can be confused with each other.

---

# 🔍 Prediction

Example input:

```text id="q8j4wz"
handwritten_character.png
```

Example output:

```text id="p6w3qk"
Predicted Character : அ
Confidence          : 97.32%
```

The web application can display both the uploaded image and the prediction.

---

# 🌐 Web Application

The project uses **Streamlit** to provide a simple web interface.

### Application Workflow

```text id="v9r2x6"
User
 │
 ▼
Upload Handwriting Image
 │
 ▼
Image Preprocessing
 │
 ▼
CNN Model
 │
 ▼
Character Prediction
 │
 ▼
Confidence Score
 │
 ▼
Display Result
```

### Example Interface

```text id="q3m5x7"
╔════════════════════════════════════╗
║   ✍️ Regional Handwriting AI       ║
╠════════════════════════════════════╣
║                                    ║
║  Upload handwritten character      ║
║                                    ║
║       [ Choose Image ]             ║
║                                    ║
║       Uploaded Image               ║
║                                    ║
║       ┌──────────────┐             ║
║       │      அ       │             ║
║       └──────────────┘             ║
║                                    ║
║  Prediction: அ                     ║
║  Confidence: 97.32%                ║
║                                    ║
╚════════════════════════════════════╝
```

---

# 📁 Project Structure

```text id="s5n9y2"
regional-handwriting-character-recognition-cnn/
│
├── dataset/
│   └── README.md
│
├── models/
│   └── handwriting_cnn.keras
│
├── notebooks/
│   └── model_training.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── model.py
│   ├── train.py
│   └── predict.py
│
├── results/
│   ├── accuracy.png
│   ├── loss.png
│   └── confusion_matrix.png
│
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

---

# ⚙️ Installation

Clone the repository:

```bash id="z5v1x8"
git clone https://github.com/YOUR_USERNAME/regional-handwriting-character-recognition-cnn.git
cd regional-handwriting-character-recognition-cnn
```

Create a virtual environment:

```bash id="k9n3q2"
python -m venv venv
```

### Windows

```bash id="e4f6r1"
venv\Scripts\activate
```

### Linux / macOS

```bash id="m7k2p8"
source venv/bin/activate
```

Install dependencies:

```bash id="h2v5s9"
pip install -r requirements.txt
```

---

# 📦 Requirements

Example `requirements.txt`:

```text id="n7x4c2"
tensorflow
numpy
pandas
opencv-python
pillow
matplotlib
scikit-learn
streamlit
```

---

# 🏋️ Train the Model

Prepare the dataset according to the directory structure.

Then run:

```bash id="x2k7m4"
python src/train.py
```

The trained model will be saved to:

```text id="a6q9z3"
models/handwriting_cnn.keras
```

---

# 🔍 Test the Model

Run:

```bash id="r8m2v6"
python src/predict.py --image sample.png
```

Example:

```text id="y3k6p1"
Image      : sample.png
Prediction : அ
Confidence : 97.32%
```

---

# 🚀 Run the Web Application

Start the Streamlit application:

```bash id="b4x8q5"
streamlit run app.py
```

Upload a handwritten character image and the application will return the predicted regional character.

---

# 🎯 Applications

This system can be used as a foundation for:

* 📚 Digital education
* 📖 Digitization of handwritten documents
* 🏛️ Historical document preservation
* 📝 Regional-language OCR
* 📄 Form digitization
* 🏫 Educational handwriting applications
* 📱 Mobile handwriting recognition
* 🌐 Regional-language applications

---

# 🔮 Future Improvements

Future versions can extend the system to recognize:

### Words

```text
Character → Word
```

### Sentences

```text
Character → Word → Sentence
```

### Full Document OCR

```text
Handwritten Document
        ↓
Character Detection
        ↓
Character Recognition
        ↓
Word Formation
        ↓
Digital Text
```

Other possible improvements:

* Real-time webcam recognition
* Mobile application
* Multi-script recognition
* Handwritten word recognition
* Handwritten sentence recognition
* OCR integration
* Transformer-based recognition
* CNN + LSTM architecture
* Cloud deployment
* Prediction history

---

# ⚠️ Limitations

* Accuracy depends on the quality and size of the dataset.
* Different handwriting styles may reduce accuracy.
* Visually similar characters can be difficult to distinguish.
* Poor-quality or noisy images may produce incorrect predictions.
* The initial version recognizes individual characters rather than complete words or sentences.

---

# 📊 Expected Result

The final application provides an end-to-end handwriting recognition pipeline:

```text id="r7k4z1"
        ✍️ Handwritten Character
                  │
                  ▼
          Image Preprocessing
                  │
                  ▼
               CNN Model
                  │
                  ▼
         Feature Extraction
                  │
                  ▼
           Classification
                  │
                  ▼
       Regional Character
                  │
                  ▼
          Confidence Score
                  │
                  ▼
          🌐 Web Application
```

---

# 👨‍💻 Author

**Your Name**

GitHub: `https://github.com/YOUR_USERNAME`

---

# 📄 License

This project is intended for educational and research purposes.

If an external handwriting dataset is used, follow the dataset's license and attribution requirements.

---

# ⭐ Conclusion

**Regional Handwriting Character Recognition Using CNN** demonstrates how deep learning and computer vision can be used to recognize handwritten characters from regional scripts.

By combining **CNN-based image classification with a Streamlit web application**, the project provides a practical foundation for regional-language handwriting recognition and future OCR systems.
