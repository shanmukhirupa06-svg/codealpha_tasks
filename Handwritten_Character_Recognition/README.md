Handwritten Character Recognition

Project Description

This project uses Machine Learning and Deep Learning to recognize handwritten digits and English alphabets from images.

Datasets

- MNIST: 70,000 handwritten digit images (0–9).
- EMNIST Letters: 145,600 handwritten alphabet images (A–Z).

Technologies Used

- Python
- NumPy
- Matplotlib
- Scikit-learn
- PyTorch
- Torchvision
- Jupyter Notebook

Models Implemented

1. MLP Classifier for digit recognition.
2. Convolutional Neural Network (CNN) for digit recognition.
3. CNN for alphabet recognition.

Data Preprocessing

- Normalized pixel values.
- Reshaped images into the required input format.
- Divided data into training and testing sets.

Results

Model| Dataset| Accuracy
MLP Classifier| MNIST| 97.54%
CNN| MNIST| 98.95%
Alphabet CNN| EMNIST Letters| 92.86%

Conclusion

The project successfully recognizes handwritten digits and uppercase English letters using CNN models.

Future Scope

The system can be extended to recognize complete words and sentences using sequence models such as CRNN.