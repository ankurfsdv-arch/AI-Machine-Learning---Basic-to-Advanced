# 🐍 Python for AI & Machine Learning - Complete Guide

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen.svg)](CONTRIBUTING.md)

A comprehensive guide to Python libraries and their uses in Artificial Intelligence and Machine Learning.

---

## 📚 Table of Contents

- [Why Python for AI/ML?](#why-python-for-aiml)
- [Python Use Cases in AI/ML](#python-use-cases-in-aiml)
- [Essential Libraries](#essential-libraries)
- [Library Categories](#library-categories)
- [Installation Guide](#installation-guide)
- [Code Examples](#code-examples)
- [Best Practices](#best-practices)
- [Resources](#resources)

---

## 🎯 Why Python for AI/ML?

### Advantages

✅ **Easy to Learn** - Simple, readable syntax  
✅ **Rich Ecosystem** - 200,000+ libraries on PyPI  
✅ **Community Support** - Largest AI/ML community  
✅ **Cross-Platform** - Works on Windows, Mac, Linux  
✅ **Integration** - Easy to integrate with C/C++, Java  
✅ **Rapid Prototyping** - Quick development cycles  
✅ **Industry Standard** - Used by Google, Facebook, Netflix, Amazon  

### Python vs Other Languages

| Feature | Python | R | Java | C++ |
|---------|--------|---|------|-----|
| Ease of Learning | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐ |
| ML Libraries | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| Speed | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| Community | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| Deployment | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |

---

## 🚀 Python Use Cases in AI/ML

### 1. Machine Learning
- Predictive Analytics
- Classification & Regression
- Clustering & Segmentation
- Recommendation Systems
- Anomaly Detection

### 2. Deep Learning
- Image Recognition
- Speech Recognition
- Natural Language Processing
- Autonomous Vehicles
- Medical Diagnosis

### 3. Computer Vision
- Object Detection
- Face Recognition
- Image Segmentation
- OCR (Optical Character Recognition)
- Video Analysis

### 4. Natural Language Processing
- Sentiment Analysis
- Chatbots & Virtual Assistants
- Machine Translation
- Text Summarization
- Named Entity Recognition

### 5. Data Science
- Data Analysis
- Data Visualization
- Statistical Modeling
- A/B Testing
- Time Series Forecasting

### 6. Robotics & Automation
- Robot Control Systems
- Path Planning
- Sensor Data Processing
- Automation Scripts

### 7. Research & Academia
- Scientific Computing
- Simulations
- Experiment Tracking
- Paper Implementations

---

## 📦 Essential Libraries

### Core Libraries (Must-Know)

#### 1. **NumPy** - Numerical Computing
```python
import numpy as np

# Array creation
arr = np.array([1, 2, 3, 4, 5])

# Mathematical operations
mean = np.mean(arr)
std = np.std(arr)

# Matrix operations
matrix = np.array([[1, 2], [3, 4]])
inverse = np.linalg.inv(matrix)

# Random numbers
random_array = np.random.randn(100, 100)
```

**Uses:**
- Fast array operations
- Linear algebra computations
- Random number generation
- Foundation for other libraries

---

#### 2. **Pandas** - Data Manipulation
```python
import pandas as pd

# Load data
df = pd.read_csv('data.csv')

# Data exploration
print(df.head())
print(df.describe())
print(df.info())

# Data cleaning
df.dropna(inplace=True)  # Remove missing values
df['column'] = df['column'].fillna(0)  # Fill missing

# Data filtering
filtered = df[df['age'] > 25]

# Grouping
grouped = df.groupby('category').mean()

# Save data
df.to_csv('cleaned_data.csv', index=False)
```

**Uses:**
- Data loading and saving (CSV, Excel, SQL)
- Data cleaning and preprocessing
- Data transformation
- Time series analysis

---

#### 3. **Matplotlib** - Data Visualization
```python
import matplotlib.pyplot as plt

# Line plot
plt.plot([1, 2, 3, 4], [1, 4, 9, 16])
plt.xlabel('X-axis')
plt.ylabel('Y-axis')
plt.title('Simple Line Plot')
plt.show()

# Histogram
plt.hist(data, bins=30, alpha=0.7)
plt.show()

# Scatter plot
plt.scatter(x, y, c=colors, s=sizes, alpha=0.5)
plt.colorbar()
plt.show()

# Multiple subplots
fig, axes = plt.subplots(2, 2, figsize=(12, 8))
axes[0, 0].plot(x1, y1)
axes[0, 1].scatter(x2, y2)
plt.tight_layout()
plt.show()
```

**Uses:**
- Creating plots and charts
- Data visualization
- Result presentation
- Exploratory data analysis

---

#### 4. **Seaborn** - Statistical Visualization
```python
import seaborn as sns

# Set style
sns.set_style("whitegrid")

# Distribution plot
sns.histplot(data, kde=True)

# Box plot
sns.boxplot(x='category', y='value', data=df)

# Heatmap
correlation = df.corr()
sns.heatmap(correlation, annot=True, cmap='coolwarm')

# Pair plot
sns.pairplot(df, hue='species')

plt.show()
```

**Uses:**
- Statistical plots
- Beautiful visualizations
- Correlation analysis
- Distribution analysis

---

### Machine Learning Libraries

#### 5. **Scikit-learn** - Traditional ML
```python
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, classification_report

# Split data
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# Scale features
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)

# Train model
model = RandomForestClassifier(n_estimators=100, random_state=42)
model.fit(X_train_scaled, y_train)

# Predictions
y_pred = model.predict(X_test_scaled)

# Evaluation
accuracy = accuracy_score(y_test, y_pred)
print(f"Accuracy: {accuracy:.2f}")
print(classification_report(y_test, y_pred))

# Feature importance
importances = model.feature_importances_
```

**Algorithms Available:**
- Linear Models (Linear/Logistic Regression, Ridge, Lasso)
- Tree-based (Decision Trees, Random Forest, Gradient Boosting)
- Support Vector Machines
- K-Nearest Neighbors
- Naive Bayes
- Clustering (K-Means, DBSCAN, Hierarchical)
- Dimensionality Reduction (PCA, t-SNE)

---

#### 6. **TensorFlow** - Deep Learning
```python
import tensorflow as tf
from tensorflow import keras

# Build model
model = keras.Sequential([
    keras.layers.Dense(128, activation='relu', input_shape=(784,)),
    keras.layers.Dropout(0.2),
    keras.layers.Dense(64, activation='relu'),
    keras.layers.Dropout(0.2),
    keras.layers.Dense(10, activation='softmax')
])

# Compile
model.compile(
    optimizer='adam',
    loss='sparse_categorical_crossentropy',
    metrics=['accuracy']
)

# Train
history = model.fit(
    X_train, y_train,
    epochs=10,
    batch_size=32,
    validation_split=0.2,
    callbacks=[
        keras.callbacks.EarlyStopping(patience=3),
        keras.callbacks.ModelCheckpoint('best_model.h5')
    ]
)

# Evaluate
test_loss, test_accuracy = model.evaluate(X_test, y_test)

# Save model
model.save('final_model.h5')

# Load model
loaded_model = keras.models.load_model('final_model.h5')
```

**Uses:**
- Neural Networks
- Computer Vision (CNN)
- Natural Language Processing (RNN, LSTM)
- Deployment (TensorFlow Lite, TensorFlow.js)
- Production ML systems

---

#### 7. **PyTorch** - Deep Learning & Research
```python
import torch
import torch.nn as nn
import torch.optim as optim

# Define model
class NeuralNetwork(nn.Module):
    def __init__(self):
        super(NeuralNetwork, self).__init__()
        self.fc1 = nn.Linear(784, 128)
        self.fc2 = nn.Linear(128, 64)
        self.fc3 = nn.Linear(64, 10)
        self.relu = nn.ReLU()
        self.dropout = nn.Dropout(0.2)
    
    def forward(self, x):
        x = self.relu(self.fc1(x))
        x = self.dropout(x)
        x = self.relu(self.fc2(x))
        x = self.dropout(x)
        x = self.fc3(x)
        return x

# Initialize
model = NeuralNetwork()
criterion = nn.CrossEntropyLoss()
optimizer = optim.Adam(model.parameters(), lr=0.001)

# Training loop
for epoch in range(10):
    for batch_idx, (data, target) in enumerate(train_loader):
        optimizer.zero_grad()
        output = model(data)
        loss = criterion(output, target)
        loss.backward()
        optimizer.step()
    
    print(f'Epoch {epoch+1}, Loss: {loss.item():.4f}')

# Save model
torch.save(model.state_dict(), 'model.pth')
```

**Uses:**
- Research and experimentation
- Custom neural networks
- Computer vision
- NLP (with torchtext)
- Dynamic computation graphs

---

#### 8. **Keras** - High-Level Deep Learning
```python
from keras.models import Sequential
from keras.layers import Dense, Conv2D, MaxPooling2D, Flatten
from keras.optimizers import Adam

# CNN for image classification
model = Sequential([
    Conv2D(32, (3, 3), activation='relu', input_shape=(64, 64, 3)),
    MaxPooling2D(pool_size=(2, 2)),
    
    Conv2D(64, (3, 3), activation='relu'),
    MaxPooling2D(pool_size=(2, 2)),
    
    Flatten(),
    Dense(128, activation='relu'),
    Dense(1, activation='sigmoid')
])

model.compile(
    optimizer=Adam(learning_rate=0.001),
    loss='binary_crossentropy',
    metrics=['accuracy']
)

# Image data augmentation
from keras.preprocessing.image import ImageDataGenerator

datagen = ImageDataGenerator(
    rotation_range=20,
    width_shift_range=0.2,
    height_shift_range=0.2,
    horizontal_flip=True
)

model.fit(datagen.flow(X_train, y_train, batch_size=32),
          epochs=50)
```

**Uses:**
- Quick prototyping
- Image classification
- Transfer learning
- User-friendly API

---

### Computer Vision Libraries

#### 9. **OpenCV** - Computer Vision
```python
import cv2

# Read image
img = cv2.imread('image.jpg')

# Convert to grayscale
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

# Resize image
resized = cv2.resize(img, (300, 300))

# Detect edges
edges = cv2.Canny(gray, 100, 200)

# Face detection
face_cascade = cv2.CascadeClassifier('haarcascade_frontalface_default.xml')
faces = face_cascade.detectMultiScale(gray, 1.1, 4)

for (x, y, w, h) in faces:
    cv2.rectangle(img, (x, y), (x+w, y+h), (255, 0, 0), 2)

# Video capture
cap = cv2.VideoCapture(0)
while True:
    ret, frame = cap.read()
    cv2.imshow('Video', frame)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break
cap.release()
cv2.destroyAllWindows()

# Save image
cv2.imwrite('output.jpg', img)
```

**Uses:**
- Image processing
- Video analysis
- Face/object detection
- Real-time computer vision

---

#### 10. **Pillow (PIL)** - Image Processing
```python
from PIL import Image, ImageFilter, ImageEnhance

# Open image
img = Image.open('image.jpg')

# Resize
resized = img.resize((300, 300))

# Rotate
rotated = img.rotate(45)

# Apply filter
blurred = img.filter(ImageFilter.BLUR)
edges = img.filter(ImageFilter.FIND_EDGES)

# Enhance
enhancer = ImageEnhance.Brightness(img)
brighter = enhancer.enhance(1.5)

# Convert format
img.save('output.png')

# Crop
cropped = img.crop((100, 100, 400, 400))

# Create thumbnail
img.thumbnail((128, 128))
```

**Uses:**
- Image manipulation
- Format conversion
- Batch processing
- Thumbnail generation

---

### Natural Language Processing Libraries

#### 11. **NLTK** - Natural Language Toolkit
```python
import nltk
from nltk.tokenize import word_tokenize, sent_tokenize
from nltk.corpus import stopwords
from nltk.stem import PorterStemmer, WordNetLemmatizer

# Download required data
nltk.download('punkt')
nltk.download('stopwords')
nltk.download('wordnet')

text = "Natural Language Processing is amazing! It helps computers understand human language."

# Tokenization
words = word_tokenize(text)
sentences = sent_tokenize(text)

# Remove stopwords
stop_words = set(stopwords.words('english'))
filtered_words = [w for w in words if w.lower() not in stop_words]

# Stemming
stemmer = PorterStemmer()
stemmed = [stemmer.stem(w) for w in words]

# Lemmatization
lemmatizer = WordNetLemmatizer()
lemmatized = [lemmatizer.lemmatize(w) for w in words]

# POS tagging
pos_tags = nltk.pos_tag(words)

# Named Entity Recognition
from nltk import ne_chunk
entities = ne_chunk(pos_tags)
```

**Uses:**
- Text preprocessing
- Tokenization
- Part-of-speech tagging
- Named entity recognition
- Text classification

---

#### 12. **spaCy** - Industrial NLP
```python
import spacy

# Load model
nlp = spacy.load('en_core_web_sm')

# Process text
doc = nlp("Apple is looking at buying U.K. startup for $1 billion")

# Tokens and attributes
for token in doc:
    print(token.text, token.pos_, token.dep_)

# Named Entity Recognition
for ent in doc.ents:
    print(ent.text, ent.label_)

# Similarity
doc1 = nlp("I love machine learning")
doc2 = nlp("I enjoy deep learning")
similarity = doc1.similarity(doc2)

# Custom entity recognition
from spacy.matcher import Matcher
matcher = Matcher(nlp.vocab)
pattern = [{"LOWER": "machine"}, {"LOWER": "learning"}]
matcher.add("ML", [pattern])
matches = matcher(doc)
```

**Uses:**
- Production NLP pipelines
- Named entity recognition
- Dependency parsing
- Fast and efficient
- Pre-trained models

---

#### 13. **Transformers (Hugging Face)** - State-of-the-Art NLP
```python
from transformers import pipeline, AutoTokenizer, AutoModel

# Sentiment analysis
sentiment_analyzer = pipeline("sentiment-analysis")
result = sentiment_analyzer("I love this product!")
print(result)

# Text generation
generator = pipeline("text-generation", model="gpt2")
output = generator("Machine learning is", max_length=50)

# Named Entity Recognition
ner = pipeline("ner", grouped_entities=True)
entities = ner("Apple CEO Tim Cook announced new products")

# Question Answering
qa = pipeline("question-answering")
context = "Python is a programming language created by Guido van Rossum"
question = "Who created Python?"
answer = qa(question=question, context=context)

# Translation
translator = pipeline("translation_en_to_fr")
translation = translator("Hello, how are you?")

# Custom model loading
tokenizer = AutoTokenizer.from_pretrained("bert-base-uncased")
model = AutoModel.from_pretrained("bert-base-uncased")

inputs = tokenizer("Hello world", return_tensors="pt")
outputs = model(**inputs)
```

**Uses:**
- BERT, GPT, T5 models
- Transfer learning
- Fine-tuning pre-trained models
- State-of-the-art NLP
- 100,000+ pre-trained models

---

### Data Visualization Libraries

#### 14. **Plotly** - Interactive Visualizations
```python
import plotly.express as px
import plotly.graph_objects as go

# Interactive scatter plot
fig = px.scatter(df, x='x', y='y', color='category',
                 hover_data=['name', 'value'])
fig.show()

# 3D plot
fig = px.scatter_3d(df, x='x', y='y', z='z', color='category')
fig.show()

# Time series
fig = px.line(df, x='date', y='value', title='Time Series')
fig.show()

# Custom plot
fig = go.Figure(data=[
    go.Bar(name='Series 1', x=['A', 'B', 'C'], y=[1, 3, 2]),
    go.Bar(name='Series 2', x=['A', 'B', 'C'], y=[2, 1, 3])
])
fig.update_layout(barmode='group')
fig.show()

# Save as HTML
fig.write_html('plot.html')
```

**Uses:**
- Interactive dashboards
- Web-based visualizations
- 3D plots
- Financial charts

---

#### 15. **Bokeh** - Interactive Web Visualizations
```python
from bokeh.plotting import figure, show, output_file
from bokeh.models import HoverTool

# Create plot
p = figure(title="Interactive Plot", width=800, height=400)

# Add data
p.circle(x, y, size=10, color='navy', alpha=0.5)

# Add hover tool
hover = HoverTool(tooltips=[("Index", "$index"), ("(X,Y)", "($x, $y)")])
p.add_tools(hover)

# Save and show
output_file("plot.html")
show(p)
```

**Uses:**
- Interactive web plots
- Real-time streaming
- Dashboard creation
- Large datasets

---

### Advanced Libraries

#### 16. **XGBoost** - Gradient Boosting
```python
import xgboost as xgb
from sklearn.model_selection import train_test_split

# Prepare data
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)

# Create DMatrix
dtrain = xgb.DMatrix(X_train, label=y_train)
dtest = xgb.DMatrix(X_test, label=y_test)

# Set parameters
params = {
    'max_depth': 6,
    'eta': 0.1,
    'objective': 'binary:logistic',
    'eval_metric': 'logloss'
}

# Train
model = xgb.train(params, dtrain, num_boost_round=100,
                  evals=[(dtest, 'test')],
                  early_stopping_rounds=10)

# Predict
predictions = model.predict(dtest)

# Feature importance
xgb.plot_importance(model)

# Using sklearn API
from xgboost import XGBClassifier
clf = XGBClassifier(n_estimators=100, max_depth=6)
clf.fit(X_train, y_train)
```

**Uses:**
- Winning Kaggle competitions
- High-performance ML
- Structured data
- Tabular data prediction

---

#### 17. **LightGBM** - Fast Gradient Boosting
```python
import lightgbm as lgb

# Create dataset
train_data = lgb.Dataset(X_train, label=y_train)
test_data = lgb.Dataset(X_test, label=y_test, reference=train_data)

# Parameters
params = {
    'objective': 'binary',
    'metric': 'binary_logloss',
    'learning_rate': 0.05,
    'num_leaves': 31
}

# Train
model = lgb.train(params, train_data, 
                  valid_sets=[test_data],
                  num_boost_round=100,
                  callbacks=[lgb.early_stopping(10)])

# Predict
predictions = model.predict(X_test)

# Using sklearn API
from lightgbm import LGBMClassifier
clf = LGBMClassifier(n_estimators=100)
clf.fit(X_train, y_train)
```

**Uses:**
- Large datasets
- Fast training
- Memory efficient
- Better accuracy than XGBoost on some tasks

---

#### 18. **CatBoost** - Categorical Boosting
```python
from catboost import CatBoostClassifier, Pool

# Specify categorical features
cat_features = [0, 1, 2]

# Create model
model = CatBoostClassifier(
    iterations=100,
    learning_rate=0.1,
    depth=6,
    cat_features=cat_features,
    verbose=True
)

# Train
model.fit(X_train, y_train, eval_set=(X_test, y_test))

# Predict
predictions = model.predict(X_test)
probabilities = model.predict_proba(X_test)

# Feature importance
feature_importance = model.get_feature_importance()

# Save model
model.save_model('catboost_model.cbm')
```

**Uses:**
- Handling categorical features
- No feature engineering needed
- High accuracy
- GPU support

---

#### 19. **Statsmodels** - Statistical Modeling
```python
import statsmodels.api as sm
from statsmodels.tsa.arima.model import ARIMA

# Linear Regression
X = sm.add_constant(X)  # Add intercept
model = sm.OLS(y, X)
results = model.fit()
print(results.summary())

# Logistic Regression
logit_model = sm.Logit(y, X)
logit_results = logit_model.fit()

# Time Series - ARIMA
model = ARIMA(time_series_data, order=(1, 1, 1))
results = model.fit()
forecast = results.forecast(steps=10)

# Statistical tests
from scipy import stats
t_statistic, p_value = stats.ttest_ind(group1, group2)
```

**Uses:**
- Statistical analysis
- Hypothesis testing
- Time series modeling
- Econometrics

---

#### 20. **SciPy** - Scientific Computing
```python
from scipy import optimize, integrate, stats, signal

# Optimization
def objective(x):
    return x**2 + 5*x + 4

result = optimize.minimize(objective, x0=0)
print(result.x)

# Integration
result, error = integrate.quad(lambda x: x**2, 0, 1)

# Statistical tests
t_stat, p_value = stats.ttest_ind(sample1, sample2)

# Signal processing
filtered = signal.medfilt(noisy_signal)

# Linear algebra
from scipy import linalg
eigenvalues = linalg.eig(matrix)
```

**Uses:**
- Optimization problems
- Integration and differentiation
- Signal processing
- Linear algebra
- Statistical functions

---

### Web Scraping & Data Collection

#### 21. **Beautiful Soup** - Web Scraping
```python
from bs4 import BeautifulSoup
import requests

# Get webpage
url = 'https://example.com'
response = requests.get(url)
soup = BeautifulSoup(response.content, 'html.parser')

# Find elements
title = soup.find('title').text
all_links = soup.find_all('a')

# Extract data
for link in all_links:
    href = link.get('href')
    text = link.text
    print(f"{text}: {href}")

# Find by class
divs = soup.find_all('div', class_='content')

# CSS selectors
elements = soup.select('.class-name')
```

**Uses:**
- Web scraping
- HTML parsing
- Data extraction
- Building datasets

---

#### 22. **Scrapy** - Web Crawling Framework
```python
import scrapy

class MySpider(scrapy.Spider):
    name = 'myspider'
    start_urls = ['https://example.com']
    
    def parse(self, response):
        for article in response.css('div.article'):
            yield {
                'title': article.css('h2::text').get(),
                'link': article.css('a::attr(href)').get(),
                'date': article.css('span.date::text').get()
            }
        
        # Follow pagination
        next_page = response.css('a.next::attr(href)').get()
        if next_page:
            yield response.follow(next_page, self.parse)

# Run: scrapy crawl myspider -o output.json
```

**Uses:**
- Large-scale web scraping
- Crawling websites
- Data mining
- Building datasets

---

### Model Deployment & MLOps

#### 23. **Flask** - Web Framework
```python
from flask import Flask, request, jsonify
import joblib

app = Flask(__name__)

# Load model
model = joblib.load('model.pkl')

@app.route('/predict', methods=['POST'])
def predict():
    data = request.get_json()
    features = data['features']
    prediction = model.predict([features])
    
    return jsonify({
        'prediction': prediction[0],
        'status': 'success'
    })

if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0', port=5000)
```

**Uses:**
- ML model deployment
- REST APIs
- Web applications
- Microservices

---

#### 24. **FastAPI** - Modern API Framework
```python
from fastapi import FastAPI
from pydantic import BaseModel
import uvicorn

app = FastAPI()

class PredictionRequest(BaseModel):
    features: list

class PredictionResponse(BaseModel):
    prediction: float
    confidence: float

@app.post("/predict", response_model=PredictionResponse)
async def predict(request: PredictionRequest):
    prediction = model.predict([request.features])
    confidence = model.predict_proba([request.features]).max()
    
    return PredictionResponse(
        prediction=float(prediction[0]),
        confidence=float(confidence)
    )

# Run: uvicorn main:app --reload
```

**Uses:**
- Fast API development
- Automatic documentation
- Type checking
- Async support

---

#### 25. **Streamlit** - Data Apps
```python
import streamlit as st
import pandas as pd
import numpy as np

# Title
st.title('Machine Learning Dashboard')

# Sidebar
option = st.sidebar.selectbox(
    'Choose Model',
    ['Linear Regression', 'Random Forest', 'Neural Network']
)

# File upload
uploaded_file = st.file_uploader("Choose a CSV file")
if uploaded_file:
    df = pd.read_csv(uploaded_file)
    st.write(df.head())

# Slider
threshold = st.slider('Select Threshold', 0.0, 1.0, 0.5)

# Button
if st.button('Train Model'):
    with st.spinner('Training...'):
        # Train model
        st.success('Model trained!')

# Plot
chart_data = pd.DataFrame(
    np.random.randn(20, 3),
    columns=['a', 'b', 'c']
)
st.line_chart(chart_data)

# Run: streamlit run app.py
```

**Uses:**
- Data dashboards
- ML demos
- Interactive reports
- Rapid prototyping

---

## 📊 Library Comparison Table

### Machine Learning Frameworks

| Library | Best For | Difficulty | Speed | Community |
|---------|----------|-----------|-------|-----------|
| Scikit-learn | Traditional ML | Easy | Fast | ⭐⭐⭐⭐⭐ |
| TensorFlow | Production DL | Medium | Very Fast | ⭐⭐⭐⭐⭐ |
| PyTorch | Research DL | Medium | Very Fast | ⭐⭐⭐⭐⭐ |
| Keras | Prototyping | Easy | Fast | ⭐⭐⭐⭐ |
| XGBoost | Tabular Data | Medium | Very Fast | ⭐⭐⭐⭐ |
| LightGBM | Large Data | Medium | Fastest | ⭐⭐⭐⭐ |

### NLP Libraries

| Library | Best For | Features | Performance |
|---------|----------|----------|-------------|
| NLTK | Learning | Basic NLP | Slow |
| spaCy | Production | Industrial | Fast |
| Transformers | SOTA Models | Pre-trained | Medium |
| Gensim | Topic Modeling | Word2Vec | Medium |

---

## 🔧 Installation Guide

### Basic Setup

```bash
# Create virtual environment
python -m venv ml_env

# Activate (Linux/Mac)
source ml_env/bin/activate

# Activate (Windows)
ml_env\Scripts\activate

# Upgrade pip
pip install --upgrade pip
```

### Install Core Libraries

```bash
# Data manipulation
pip install numpy pandas

# Visualization
pip install matplotlib seaborn plotly

# Machine Learning
pip install scikit-learn

# Deep Learning
pip install tensorflow torch torchvision

# NLP
pip install nltk spacy transformers

# Computer Vision
pip install opencv-python pillow

# Boosting
pip install xgboost lightgbm catboost

# Utils
pip install jupyter notebook ipython
```

### All-in-One Installation

```bash
pip install numpy pandas matplotlib seaborn scikit-learn \
            tensorflow torch torchvision nltk spacy \
            transformers opencv-python pillow xgboost \
            lightgbm catboost jupyter plotly streamlit
```

---

## 💻 Complete Code Examples

### Example 1: Image Classification with CNN

```python
import tensorflow as tf
from tensorflow.keras import layers, models
from tensorflow.keras.datasets import cifar10
import matplotlib.pyplot as plt

# Load data
(X_train, y_train), (X_test, y_test) = cifar10.load_data()

# Normalize
X_train = X_train / 255.0
X_test = X_test / 255.0

# Build model
model = models.Sequential([
    layers.Conv2D(32, (3, 3), activation='relu', input_shape=(32, 32, 3)),
    layers.MaxPooling2D((2, 2)),
    layers.Conv2D(64, (3, 3), activation='relu'),
    layers.MaxPooling2D((2, 2)),
    layers.Conv2D(64, (3, 3), activation='relu'),
    layers.Flatten(),
    layers.Dense(64, activation='relu'),
    layers.Dropout(0.5),
    layers.Dense(10, activation='softmax')
])

# Compile
model.compile(
    optimizer='adam',
    loss='sparse_categorical_crossentropy',
    metrics=['accuracy']
)

# Train
history = model.fit(
    X_train, y_train,
    epochs=10,
    validation_data=(X_test, y_test),
    batch_size=64
)

# Evaluate
test_loss, test_acc = model.evaluate(X_test, y_test)
print(f'Test accuracy: {test_acc:.4f}')

# Plot training history
plt.plot(history.history['accuracy'], label='train')
plt.plot(history.history['val_accuracy'], label='validation')
plt.xlabel('Epoch')
plt.ylabel('Accuracy')
plt.legend()
plt.show()
```

---

### Example 2: Sentiment Analysis with Transformers

```python
from transformers import pipeline, AutoTokenizer, AutoModelForSequenceClassification
import torch

# Load pre-trained model
model_name = "distilbert-base-uncased-finetuned-sst-2-english"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForSequenceClassification.from_pretrained(model_name)

# Create pipeline
sentiment_analyzer = pipeline(
    "sentiment-analysis",
    model=model,
    tokenizer=tokenizer
)

# Analyze sentiments
texts = [
    "I love this product! It's amazing!",
    "This is terrible. Waste of money.",
    "It's okay, nothing special."
]

results = sentiment_analyzer(texts)

for text, result in zip(texts, results):
    print(f"Text: {text}")
    print(f"Sentiment: {result['label']}, Score: {result['score']:.4f}\n")

# Custom prediction
def predict_sentiment(text):
    inputs = tokenizer(text, return_tensors="pt", truncation=True, padding=True)
    outputs = model(**inputs)
    predictions = torch.nn.functional.softmax(outputs.logits, dim=-1)
    
    sentiment = "Positive" if predictions[0][1] > predictions[0][0] else "Negative"
    confidence = max(predictions[0]).item()
    
    return sentiment, confidence

text = "This is an excellent library for NLP!"
sentiment, confidence = predict_sentiment(text)
print(f"Sentiment: {sentiment}, Confidence: {confidence:.4f}")
```

---

### Example 3: Object Detection with YOLO

```python
from ultralytics import YOLO
import cv2

# Load model
model = YOLO('yolov8n.pt')  # nano model

# Predict on image
results = model('image.jpg')

# Process results
for result in results:
    boxes = result.boxes
    for box in boxes:
        # Get box coordinates
        x1, y1, x2, y2 = box.xyxy[0]
        confidence = box.conf[0]
        class_id = box.cls[0]
        
        print(f"Object: {model.names[int(class_id)]}")
        print(f"Confidence: {confidence:.2f}")
        print(f"Box: ({x1}, {y1}, {x2}, {y2})")

# Predict on video
cap = cv2.VideoCapture('video.mp4')

while cap.isOpened():
    ret, frame = cap.read()
    if not ret:
        break
    
    # Run detection
    results = model(frame)
    
    # Visualize
    annotated_frame = results[0].plot()
    
    cv2.imshow('YOLOv8', annotated_frame)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```

---

## 🎯 Best Practices

### 1. Code Organization

```python
# Good structure
project/
├── data/
│   ├── raw/
│   ├── processed/
│   └── external/
├── notebooks/
│   └── exploratory/
├── src/
│   ├── __init__.py
│   ├── data/
│   │   └── data_loader.py
│   ├── features/
│   │   └── feature_engineering.py
│   ├── models/
│   │   ├── train.py
│   │   └── predict.py
│   └── utils/
│       └── helpers.py
├── tests/
├── requirements.txt
└── README.md
```

### 2. Version Control for Models

```python
import joblib
from datetime import datetime

# Save model with version
version = datetime.now().strftime("%Y%m%d_%H%M%S")
model_name = f"model_v{version}.pkl"
joblib.dump(model, f"models/{model_name}")

# Log model metadata
metadata = {
    'version': version,
    'accuracy': 0.95,
    'features': feature_names,
    'hyperparameters': model.get_params()
}
```

### 3. Configuration Management

```python
# config.py
class Config:
    # Data
    DATA_PATH = 'data/raw/'
    PROCESSED_PATH = 'data/processed/'
    
    # Model
    MODEL_TYPE = 'random_forest'
    N_ESTIMATORS = 100
    MAX_DEPTH = 10
    
    # Training
    BATCH_SIZE = 32
    EPOCHS = 50
    LEARNING_RATE = 0.001
    
    # Evaluation
    TEST_SIZE = 0.2
    RANDOM_STATE = 42
```

### 4. Logging

```python
import logging

# Setup logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('training.log'),
        logging.StreamHandler()
    ]
)

logger = logging.getLogger(__name__)

# Use in code
logger.info("Starting training...")
logger.warning("Low accuracy detected")
logger.error("Training failed")
```

### 5. Error Handling

```python
try:
    # Load data
    df = pd.read_csv('data.csv')
    
    # Train model
    model.fit(X_train, y_train)
    
except FileNotFoundError:
    logger.error("Data file not found")
except ValueError as e:
    logger.error(f"Invalid data format: {e}")
except Exception as e:
    logger.error(f"Unexpected error: {e}")
finally:
    # Cleanup
    logger.info("Process completed")
```

---

## 📚 Additional Resources

### Official Documentation
- [NumPy Docs](https://numpy.org/doc/)
- [Pandas Docs](https://pandas.pydata.org/docs/)
- [Scikit-learn Docs](https://scikit-learn.org/stable/)
- [TensorFlow Docs](https://www.tensorflow.org/api_docs)
- [PyTorch Docs](https://pytorch.org/docs/)
- [Hugging Face Docs](https://huggingface.co/docs)

### Learning Platforms
- [Kaggle Learn](https://www.kaggle.com/learn)
- [Google Colab](https://colab.research.google.com/)
- [Coursera ML Courses](https://www.coursera.org/courses?query=machine%20learning)
- [Fast.ai](https://www.fast.ai/)

### Community
- [Stack Overflow](https://stackoverflow.com/questions/tagged/python)
- [Reddit r/MachineLearning](https://www.reddit.com/r/MachineLearning/)
- [PyTorch Forums](https://discuss.pytorch.org/)
- [TensorFlow Forums](https://discuss.tensorflow.org/)

---

## 📄 License

MIT License - Feel free to use for learning and projects!

---

**Happy Learning! 🚀**

*Last Updated: April 2026*