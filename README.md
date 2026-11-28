# Lab 3 – Cyber Activity Classification Using Neural Network

## Project Overview
This project classifies cyber activities as **Normal** or **Attack** using a simple Artificial Neural Network (ANN). It uses login behavior and data-transfer information to identify potentially suspicious activity.

The project also compares the Neural Network with a Decision Tree classifier.

## Dataset Description
The dataset contains 100 records with the following features:

| Feature | Description |
|---|---|
| `failed_logins` | Number of failed login attempts |
| `login_hour` | Hour at which the user logged in |
| `new_device` | Indicates whether a new device was used |
| `data_transfer_mb` | Amount of data transferred in MB |
| `label` | 0 = Normal, 1 = Attack |

The dataset is balanced, containing 50 Normal and 50 Attack records.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- TensorFlow / Keras

## Project Workflow
1. Created and explored the cyber activity dataset.
2. Separated input features
