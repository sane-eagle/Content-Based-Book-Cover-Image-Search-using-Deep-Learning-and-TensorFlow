# 📚 Book Cover Image Search

**Deep learning–based visual search system** that retrieves similar books by analyzing uploaded book cover images.

Instead of text-based search, this project uses **CNN feature extraction + cosine similarity** to perform **content-based image retrieval**.

---

## 🚀 How It Works

```
Upload Image
    ↓
Preprocess
    ↓
Pretrained CNN (Feature Extraction)
    ↓
Embedding Vector
    ↓
Similarity Matching
    ↓
Top-K Similar Books
```

---

## 🛠 Tech Stack

* **TensorFlow / Keras**
* **MobileNetV2 / ResNet** (Transfer Learning)
* **NumPy**
* **scikit-learn**
* **Streamlit / Flask** (UI)

---

## 📂 Folder Structure

```
book-cover-image-search/
│
├── dataset/              # Book cover images
├── embeddings/           # Saved feature vectors
├── models/               # Saved CNN model
├── src/
│   ├── preprocess.py
│   ├── extract_features.py
│   ├── build_embeddings.py
│   └── search.py
│
├── app.py                # Web app
├── requirements.txt
└── README.md
```

---

## ⚙️ Setup

### 1️⃣ Clone the Repository

```bash
git clone <repo-url>
cd book-cover-image-search
```

### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 3️⃣ Generate Embeddings

```bash
python src/build_embeddings.py
```

### 4️⃣ Run the App

```bash
streamlit run app.py
```

---

## 🎯 Features

* 📤 **Upload book cover image**
* 🔍 **Retrieve Top-K similar books**
* ⚡ **Fast embedding-based search**
* 🚀 **Easily extendable to mobile/web apps**

---

## 🧠 Technical Details

### Feature Extraction
* Uses pre-trained **CNN models** (MobileNetV2/ResNet)
* Extracts **high-dimensional feature vectors** from images
* **Transfer learning** leverages ImageNet weights

### Similarity Search
* **Cosine similarity** between query and database embeddings
* Efficient **nearest neighbor search**
* Returns **Top-K most similar** book covers

### Performance
* ⚡ **Fast retrieval** using pre-computed embeddings
* 📊 **Scalable** to thousands of book covers
* 🎯 **High accuracy** with deep learning features

---

## 📊 Model Architecture

```
Input Image (224x224)
    ↓
MobileNetV2/ResNet (Pretrained)
    ↓
Global Average Pooling
    ↓
Feature Vector (1280/2048 dims)
    ↓
L2 Normalization
    ↓
Saved Embedding
```

---

## 🔧 Usage Example

```python
from src.search import search_similar_books

# Upload and search
query_image = "path/to/book_cover.jpg"
results = search_similar_books(query_image, top_k=5)

# Display results
for book, similarity in results:
    print(f"{book}: {similarity:.2f}")
```

---

## 📈 Future Improvements

* 🎨 **Add color histogram** features
* 📝 **Combine with text metadata** (hybrid search)
* 🌐 **Deploy as web API**
* 📱 **Mobile app integration**
* 🔍 **Add filtering** by genre/author

---

## 🤝 Contributing

Contributions are welcome! Feel free to:

* 🐛 **Report bugs**
* 💡 **Suggest features**
* 🔧 **Submit pull requests**
* ⭐ **Star the repository**

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 👨‍💻 Author

**Your Name**  
📧 yashsawant868@gmail.com  
🌐 GitHub: [https://github.com/yourusername](https://github.com/yourusername)

---

**Made with ❤️ using Deep Learning**
