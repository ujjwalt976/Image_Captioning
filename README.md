# 🖼️ Image Captioning using CLIP (Sentence Transformers)

## 📌 Project Overview
This project demonstrates an Image Captioning and Image-Text Similarity system using the CLIP 
(Contrastive Language-Image Pre-training) model from the Sentence Transformers library. The model compares an input 
image with multiple text descriptions and identifies the most relevant caption based on cosine similarity.

## 🚀 Features
- Load and display images
- Generate image and text embeddings using CLIP
- Compute image-text similarity scores
- Find the best matching caption
- Visualize results using Matplotlib

## 🛠️ Technologies Used
- Python
- Sentence Transformers
- CLIP (ViT-B-32)
- NumPy
- Pillow (PIL)
- Matplotlib
- Pandas

## 📂 Project Workflow
1. Import required libraries.
2. Load the pre-trained CLIP model.
3. Read the input image.
4. Create a list of text descriptions.
5. Generate image and text embeddings.
6. Calculate cosine similarity.
7. Display the image with its best matching caption.

## 📊 Output
The notebook predicts the most relevant caption for an input image by comparing it with predefined text descriptions using semantic similarity.

## 📈 Future Improvements
- Generate captions automatically instead of using predefined text.
- Support multiple images at once.
- Build a web application using Streamlit or Flask.
- Fine-tune the model on custom datasets.

## 👤 Author
**Ujjwal Singh**
