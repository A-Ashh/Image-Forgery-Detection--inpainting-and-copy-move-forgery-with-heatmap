Image Forgery Detection - inpainting and copy move with heatmaps 📸🔍
A deep learning-based system to detect and localize two common types of image forgeries: copy-move and inpainting. 
This project demonstrates a comprehensive approach from custom dataset generation to model deployment with explainability.

Key Features 💡
Dual-Model Approach: Utilizes a fine-tuned ResNet-18 model for copy-move forgery detection and a custom Convolutional Neural Network (CNN) for inpainting forgery.
Transfer Learning: Leverages a pre-trained ResNet-18 as a powerful feature extractor to achieve high performance with a smaller, custom-built dataset.
Custom Dataset: A large-scale dataset was generated from COCO and CASIA 2.0 images to train the models on diverse forgery types.
Copy-Move: 60,000 images generated using affine transformations and alpha blending.
Inpainting: 25,000 images created using the EdgeConnect semantic inpainting technique.
Robust Training: Addressed dataset imbalance with a class-weighted loss and a weighted random sampler to ensure the models learned from the minority "fake" class effectively.
Model Interpretability: Integrated Grad-CAM (Gradient-weighted Class Activation Mapping) to generate heatmaps that highlight the regions most influential in the model's decision, providing a crucial layer of trust and explainability.
Interactive Web Application: Deployed a user-friendly frontend using Streamlit, allowing users to upload an image and receive real-time forgery detection results and visualizations.

Technical Stack 💻
Framework: PyTorch
Libraries: torchvision, scikit-learn, numpy, matplotlib, seaborn, opencv-python, streamlit

Project Structure 📂
.
├── app.py                   # Main Streamlit application
├── models/                  # Directory for trained models (.pth files)
│   ├── copy_move_model.pth  # Fine-tuned ResNet-18 weights
│   └── inpainting_model.pth # Custom SimpleCNN weights
├── dataset/                 # Placeholder for the dataset (not included in repo)
├── train_inpainting.py      # Script to train the inpainting model
├── train_copymove.py        # Script to train the copy-move model
├── requirements.txt         # All Python dependencies
└── README.md                # Project description

How to Run the App 🚀
Clone the repository:

git clone [your_repo_link]
cd [your_repo_name]

Install dependencies:

pip install -r requirements.txt

Run the Streamlit application:

streamlit run app.py
The web application will launch in your browser, and you can start uploading images for forgery detection!

OUTPUTS 🟢 Real 🔴 Fake (on untrained data) : 
For real image 🟢 Real with no forgery 
<img width="1366" height="768" alt="Screenshot (12)" src="https://github.com/user-attachments/assets/149ba0e5-5652-46d2-8aa1-ffd9363dd342" />
<img width="1366" height="768" alt="Screenshot (11)" src="https://github.com/user-attachments/assets/17dc182e-9ae0-4c81-97c6-58241e5f5dc4" />

🔴 inpainting foegery
<img width="1366" height="768" alt="Screenshot (10)" src="https://github.com/user-attachments/assets/e881450b-9a76-4a39-bd3e-d49997f42d95" />
<img width="1366" height="768" alt="Screenshot (9)" src="https://github.com/user-attachments/assets/77fcd4ac-8b0c-4a73-8833-08720925d4b4" />

🔴 Copy-Move forgery
<img width="1366" height="768" alt="Screenshot (8)" src="https://github.com/user-attachments/assets/ad1b5a54-378e-4fb3-86b9-794f128ca15b" />
<img width="1366" height="768" alt="Screenshot (7)" src="https://github.com/user-attachments/assets/a89ca414-42c5-4b78-9989-9be7b084b81e" />

CLASSIFICATION REPORT 📝 :
Inpainting forgery:
<img width="1366" height="768" alt="Screenshot (6)" src="https://github.com/user-attachments/assets/bd5a4b87-c1e9-4ffe-86d7-1cafaaeab685" />

Copy-Move forgery:
<img width="1366" height="768" alt="2025-07-21 (15)" src="https://github.com/user-attachments/assets/ba12ed9a-7371-4a65-9c8a-f3cebc55b57e" />

CONFUSION MATRIX 📊 :
Inpainting forgery:
<img width="600" height="400" alt="hghgfjhfj" src="https://github.com/user-attachments/assets/8fb114c2-5a00-4565-840f-7a785e9cbcd0" />

Copy-move forgery:
<img width="600" height="500" alt="confusion_matrix" src="https://github.com/user-attachments/assets/1466a298-6662-4453-8cc1-4230b3820a21" />

