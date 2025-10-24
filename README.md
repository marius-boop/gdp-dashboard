# :earth_americas: GDP dashboard template

A simple Streamlit app showing the GDP of different countries in the world.

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://gdp-dashboard-template.streamlit.app/)

### How to run it on your own machine

1. Install the requirements

   ```
   $ pip install -r requirements.txt
   ```

2. Run the app

   ```
   $ streamlit run streamlit_app.py
   ```
streamlit
tensorflow
numpy
matplotlib
import streamlit as st
from tensorflow.keras.models import load_model
from tensorflow.keras.preprocessing import image
import numpy as np
import tensorflow as tf
import os

# Paths
MODEL_PATH = "my_image_classifier"  # Path to your saved model
DATASET_PATH = "dataset"            # Dataset folder for dynamic class detection

# Load the model (cached for faster reloads)
@st.cache(allow_output_mutation=True)
def load_model_cached():
    return load_model(MODEL_PATH)

model = load_model_cached()

# Automatically detect class names from dataset folder
class_names = sorted([d for d in os.listdir(DATASET_PATH) if os.path.isdir(os.path.join(DATASET_PATH, d))])

# Streamlit App Title
st.title("Dynamic AI Image Classifier")
st.write("Upload an image and get the top 3 predictions!")

# File uploader
uploaded_file = st.file_uploader("Choose an image...", type=["jpg", "jpeg", "png"])
if uploaded_file is not None:
    # Load and display image
    img = image.load_img(uploaded_file, target_size=(180, 180))
    st.image(img, caption='Uploaded Image', use_column_width=True)

    # Preprocess image
    img_array = image.img_to_array(img)
    img_array = tf.expand_dims(img_array, 0)

    # Make predictions
    predictions = model.predict(img_array)
    scores = tf.nn.softmax(predictions[0])

    # Top 3 predictions
    top_indices = np.argsort(scores)[-3:][::-1]
    st.write("### Top Predictions:")
    for i in top_indices:
        st.write(f"{class_names[i]} : {100 * scores[i]:.2f}% confidence")
# AI Image Classifier Web App

## Features
- Dynamically detects all classes from dataset folder
- Shows top 3 predictions with confidence percentages
- Fully deployable on Streamlit Cloud

## How to Run Locally
1. Install dependencies: `pip install -r requirements.txt`
2. Run the app: `streamlit run app.py`
3. Upload images and see predictions

## How to Deploy Online
1. Push this folder to GitHub
2. Go to [Streamlit Cloud](https://share.streamlit.io/)
3. Click "New App" → Deploy from GitHub → Select repository and branch
# AI Image Classifier Web App

## Features
- Dynamically detects all classes from dataset folder
- Shows top 3 predictions with confidence percentages
- Fully deployable on Streamlit Cloud

## How to Run Locally
1. Install dependencies: `pip install -r requirements.txt`
2. Run the app: `streamlit run app.py`
3. Upload images and see predictions

## How to Deploy Online
1. Push this folder to GitHub
2. Go to [Streamlit Cloud](https://share.streamlit.io/)
3. Click "New App" → Deploy from GitHub → Select repository and branch
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
import streamlit as st
from tensorflow.keras.models import load_model
from tensorflow.keras.preprocessing import image
import numpy as np
import tensorflow as tf
import os

# Paths
MODEL_PATH = "my_image_classifier"
DATASET_PATH = "dataset"

# Load model with caching
@st.cache(allow_output_mutation=True)
def load_model_cached():
    return load_model(MODEL_PATH)

m
