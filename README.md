# GestureAI – AI-Based Assistive Hand Gesture Recognition System

GestureAI is an AI-based hand gesture recognition project developed using **Google Teachable Machine**. It uses a trained image classification model to recognize predefined hand gestures through visual input.

The project aims to demonstrate how Artificial Intelligence can support simple, contactless communication by mapping hand gestures to meaningful messages.

## Project Objective

The main objective of GestureAI is to recognize predefined hand gestures and associate them with simple communication messages.

This project demonstrates a beginner-friendly application of image classification and AI model training.

## Gesture Classes

The model is trained to recognize the following six classes:

| Gesture Class | Meaning |
|---|---|
| Stop | Stop or wait |
| Yes | Yes / Agree |
| No | No / Disagree |
| Need help | I need help |
| Next | Continue |
| No gesture | No gesture detected |

**Note:** These are custom gesture-to-message mappings created for this project. They are not standardized sign-language translations.

## Technologies Used

- Google Teachable Machine
- Artificial Intelligence
- Machine Learning
- Image Classification
- TensorFlow.js (exported model format)

## Dataset Information

The project uses images collected through a webcam using Google Teachable Machine.

| Dataset Detail | Value |
|---|---:|
| Number of classes | 6 |
| Images per class | 120 |
| Total training images | 720 |

Images were collected with variations in hand position, angle, distance, and lighting to introduce some variation into the training data.

## Model Information

The trained model was exported from Google Teachable Machine in TensorFlow.js format.

The exported model files are:

- `model.json` – Model architecture and configuration
- `metadata.json` – Class labels and model metadata
- `weights.bin` – Trained model weights

All three files are required for loading the exported model.

## Initial Testing Results

The model was tested using 120 reported independent test attempts.

| Evaluation | Result |
|---|---:|
| Total test attempts | 120 |
| Correct predictions | 120 |
| Incorrect predictions | 0 |
| Observed accuracy | 100% |

These results represent the initial testing reported for this project. They do not guarantee the same performance for different people, lighting conditions, or backgrounds.

Further testing is required to evaluate generalization.

## Project Structure

```text
GestureAI/
│
├── Model/
│   ├── model.json
│   ├── metadata.json
│   └── weights.bin
│
├── Screenshots/
│
├── Dataset_Info/
│
├── Results/
│   └── evaluation_results.txt
│
├── Documentation/
│
└── README.md
```

## Limitations

- The model recognizes only the six predefined gesture classes.
- Recognition performance may change with different users and environments.
- The current gesture mappings are not a complete sign-language system.
- The project is an educational prototype and is not a replacement for established assistive communication tools.

## Future Improvements

- Build a real-time webcam interface.
- Add text-to-speech output for recognized gestures.
- Collect images from different users.
- Improve recognition under different lighting and background conditions.
- Expand the number of supported gestures.

## Project Status

Initial model training, export, and testing completed.

## Author

**Kalagarla Pavan**

Developed as an AI-based assistive hand gesture recognition project.
