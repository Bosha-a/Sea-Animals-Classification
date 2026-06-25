<!-- @format -->

# Sea Animals Classification

Sea Animals Classification is a Streamlit app that uses a trained TensorFlow image classifier to identify sea animals from uploaded photos. The app loads a local Keras model from `models/model.keras`, preprocesses the image with EfficientNet-compatible input formatting, and returns the predicted class with a confidence score.

The model currently predicts 23 classes:
Clams, Corals, Crabs, Dolphin, Eel, Fish, Jelly Fish, Lobster, Nudibranchs, Octopus, Otter, Penguin, Puffers, Sea Rays, Sea Urchins, Seahorse, Seal, Sharks, Shrimp, Squid, Starfish, Turtle_Tortoise, and Whale.

## Features

- Upload a JPG, JPEG, or PNG image through a simple Streamlit interface.
- Run inference locally with a saved TensorFlow/Keras model.
- Display the predicted sea-animal class and model confidence.
- Keep the trained model separate from the UI code for easy reuse.
- Include a notebook workspace for experimentation and model development.

## Tech Stack

- Python
- Streamlit
- TensorFlow / Keras
- NumPy
- Pillow

## Getting Started

### Prerequisites

- Python 3.10
- pip

### Installation

```bash
git clone <repository-url>
cd Sea-Animals-Classification
pip install -r requirements.txt
```

### Run the app

```bash
streamlit run app/main.py
```

Open the local Streamlit URL shown in the terminal, then upload an image to get a prediction.

## How It Works

1. The app loads `models/model.keras` with `tf.keras.models.load_model`.
2. An uploaded image is converted to RGB, resized to `224 x 224`, and preprocessed with `preprocess_input` from EfficientNet.
3. The model returns class probabilities.
4. The app displays the top predicted class and its confidence.

## Project Structure

```text
Sea-Animals-Classification/
├── app/
│   └── main.py          # Streamlit application entrypoint
├── models/
│   └── model.keras      # Trained classification model
├── notebooks/
│   └── main.ipynb       # Training / experimentation notebook
├── requirements.txt     # Python dependencies
├── README.md
└── LICENSE
```

## Notes

- The app expects the model file to remain at `models/model.keras`.
- If you retrain or replace the model, keep the output class order aligned with the `classes` list in `app/main.py`.
- The notebook has not been executed in this workspace yet, so treat it as the source for experimentation rather than a verified training record.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
