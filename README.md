# Speech Emotion Recognition

## Project Overview
This project uses Deep Learning to recognize human emotions from speech audio recordings.

## Dataset
RAVDESS (Ryerson Audio-Visual Database of Emotional Speech and Song).

Dataset: https://zenodo.org/records/1188976

## Technologies
- Python
- TensorFlow and Keras
- Librosa
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Methodology
1. Load speech audio files.
2. Extract MFCC features.
3. Encode emotion labels.
4. Split the dataset into training and testing sets.
5. Build and train a CNN model.
6. Evaluate model performance.

## Emotion Categories
- Neutral
- Calm
- Happy
- Sad
- Angry
- Fearful
- Disgust
- Surprised

## Model
Convolutional Neural Network (CNN).

## Disclaimer
This is an educational machine learning project and its predictions are not a reliable assessment of a person's actual emotional state.

## Dataset Attribution
RAVDESS dataset by Livingstone and Russo (2018). Please follow the dataset's CC BY-NC-SA 4.0 license and attribution requirements.




## Trained Model

Download the trained model here:

[Emotion Recognition Model]([PASTE_YOUR_GOOGLE_DRIVE_LINK_HERE](https://drive.google.com/file/d/1WONUDbdJORZGhNAY3TFoP04Aa1H9njJw/view?usp=sharing))














## Project Results

The CNN model was trained using MFCC features extracted from the RAVDESS speech dataset.

Evaluation metrics include:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Project Structure

- `CodeAlpha_Emotion_Recognition_from_Speech.ipynb` — Project implementation
- `requirements.txt` — Required Python libraries
- `emotion_recognition_model.keras` — Trained model (Google Drive link)

## Future Improvements

- Test with additional speech datasets.
- Improve model generalization.
- Develop a simple audio-upload prediction interface.

## Author

Machine Learning Internship Project — CodeAlpha


