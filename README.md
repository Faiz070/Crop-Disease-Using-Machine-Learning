🧠 Project Title:

Crop Disease Detection using UAV and Machine Learning

📘 Description:

AgriScan is an intelligent crop disease detection system that integrates machine learning and UAV (drone) technology to assist farmers in monitoring crop health efficiently.
The system uses two separate algorithms — K-Means Clustering for segmenting diseased regions and Convolutional Neural Network (CNN - MobileNetV2) for classifying the type of disease in crops like grapes, sugarcane, and turmeric.

Images captured (or simulated) through UAVs are preprocessed by removing the background, resized to 256×256 pixels, and normalized. The K-Means algorithm helps visualize where the infection exists on the leaf, while the CNN model identifies what disease is present (Black Rot, ESCA, Leaf Blight, or Healthy).

A Graphical User Interface (GUI) built using Tkinter allows users to easily upload leaf images and view results, including the disease type and confidence score. This system aims to support early disease detection, reduce crop loss, and promote precision farming, especially for rural farmers.

🚀 Features

UAV-based or simulated image collection

Background removal for clean data processing

K-Means segmentation for detecting diseased regions

CNN (MobileNetV2) for disease classification

Tkinter GUI for easy user interaction

Achieved 97.7% accuracy on the validation dataset

Scalable for other crops beyond grapes, sugarcane, and turmeric

🧩 Tech Stack

Languages: Python

Libraries: TensorFlow, Keras, OpenCV, scikit-learn, rembg, Pillow, matplotlib, numpy

Environment: Jupyter Notebook, Tkinter GUI

Dataset: Kaggle crop leaf dataset (Sangli, Maharashtra)

🧪 Project Workflow

Image Collection (UAV/Kaggle)

Preprocessing (background removal, resizing, normalization)

K-Means Clustering (segment diseased regions)

CNN (MobileNetV2) Classification (detect disease type)

GUI-based Output Display

📊 Results

CNN Model Accuracy: 97.7%

K-Means Segmentation successfully highlights disease regions

Effective in identifying Black Rot, ESCA, and Leaf Blight in grape leaves

🧑‍💻 How to Run

Clone the repository:

git clone https://github.com/yourusername/AgriScan-Crop-Disease-Detection.git


Install dependencies:

pip install -r requirements.txt


Run the Jupyter Notebook or Python file for CNN/K-Means.

Launch the Tkinter GUI:

python gui_cnn.py


Upload a crop leaf image and view predictions.

🌾 Impact

Helps farmers identify diseases early using affordable RGB UAV images.

Reduces pesticide misuse and prevents large-scale crop loss.

Promotes smart, data-driven, and sustainable agriculture.

👥 Team Members

Faiz Ansari
Shreyash Admuthe
Vedant Kangale

📜 License

This project is released under the MIT License — feel free to modify and extend it for educational or research purposes.
