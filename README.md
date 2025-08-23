# Flowers-Project-and-deplo
🌸 Flower Classification with CNN
📌 Overview

A Convolutional Neural Network (CNN) for flower image classification using the Kaggle Flowers Recognition dataset
.
Built with TensorFlow/Keras, the model achieves ~69% validation accuracy after 30 epochs.

📂 Dataset

Total images: 4,317

Classes: Daisy, Dandelion, Rose, Sunflower, Tulip

Images are resized to 240×240 and augmented with rotation, zoom, shift, and flips.

🧠 Model

3× Conv2D + MaxPooling blocks

Dense layers: 128 → 64 → 32 → 5 (Softmax)

Parameters: ~820K

⚙️ Training

Optimizer: Adam

Loss: Categorical Crossentropy

Epochs: 30, Batch size: 32

Results:

Training Accuracy: ~74.5%

Validation Accuracy: ~69.1%

Validation Loss: ~0.799

🚀 Usage

Upload the notebook to Kaggle

Attach the dataset

Run all cells to train the model

🔮 Next Steps

Test transfer learning (VGG16, ResNet, EfficientNet)

Add callbacks (early stopping, learning rate scheduling)

Hyperparameter optimization

Model checkpointing

📜 License

Dataset from Kaggle – see original dataset page for details.