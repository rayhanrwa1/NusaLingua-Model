# 🌸 NusaLingua — Local Language LoRA Model (Javanese & Sundanese)

NusaLingua adalah proyek fine-tuning model bahasa lokal Indonesia, khususnya
Bahasa Jawa dan Bahasa Sunda, menggunakan metode **QLoRA** di atas model dasar
**Qwen2.5-1.5B-Instruct**. Tujuan proyek ini adalah menyediakan model kecil yang
mampu memahami dan menghasilkan bahasa daerah untuk riset, eksperimen NLP,
hingga integrasi ke aplikasi backend ringan.

Repository ini berisi hasil model LoRA, notebook training, script inferensi,
serta dokumentasi yang menjelaskan kondisi dan keterbatasan model saat ini.

---

## 🚀 Model Overview

- **Base Model**: Qwen/Qwen2.5-1.5B-Instruct  
- **Fine-Tuning Method**: QLoRA (Low-Rank Adaptation)  
- **Languages Target**:
  - Bahasa Jawa  
  - Bahasa Sunda  
- **Dataset**: Kalimat tunggal (non-dialogue), masih terbatas  
- **Platform Training**: Google Colab  
- **Framework**: HuggingFace Transformers + PEFT  

---

## ⚠️ Current Model Limitations (Bias Explanation)

Model saat ini masih menunjukkan beberapa bias dan ketidakstabilan, terutama
ketika menghasilkan teks dalam Bahasa Sunda atau ketika diberikan prompt
tertentu. Hal ini disebabkan oleh beberapa faktor:

### 🔸 1. Dataset belum berbentuk dialog (instruction format)
Dataset yang digunakan saat ini berisi **kalimat tunggal**, bukan
pasangan **user → assistant**, sehingga model tidak belajar struktur jawaban.

### 🔸 2. Jumlah dataset sangat kecil
Jumlah data terlalu sedikit untuk “mengalahkan prior multilingual” dari model dasar
Qwen2.5-Instruct yang jauh lebih besar.

### 🔸 3. LoRA tidak mengubah keseluruhan model
LoRA hanya menambahkan *adapter*, sehingga efeknya terbatas ketika dataset kecil.

### 🔸 4. Akibatnya, model masih:
- Mengulang kata  
- Keluar konteks  
- Mencampur Bahasa Jawa, Sunda, dan Indonesia  
- Membuat token acak seperti “ngantung”, “siku-siku dideh”, dan sebagainya  

### 🔸 5. Rencana Perbaikan (Next Version)
- Menambah dataset 1000+ contoh  
- Menggunakan **instruction tuning format**  
- Menambahkan **few-shot dialog**  
- Melatih ulang LoRA dengan dataset yang lebih besar  

---

## 📈 Training Metrics (Loss & Progress)

Model ini dilatih sebanyak **1 epoch** dan menunjukkan penurunan training loss,
seperti pada tabel berikut:

| Step | Loss        |
|------|-------------|
| 10   | 7.1971      |
| 20   | 6.8784      |
| 30   | 6.2857      |
| 40   | 5.7900      |
| 50   | 5.5674      |
| 60   | 5.4904      |
| 70   | 5.3292      |
| 80   | 4.9748      |
| 90   | 5.2836      |
| 100  | 5.1582      |
| 110  | 5.2086      |
| 120  | 5.0097      |
| 130  | 4.8239      |
| 140  | 4.8349      |
| 150  | 4.8509      |
| 160  | 4.6584      |
| 170  | 4.6765      |
| 180  | 4.8663      |
| 190  | 4.6820      |
| 200  | 4.7160      |

### 📌 Training (Loss Curve)

Berikut adalah grafik training loss dari proses QLoRA:

![Training Loss Curve](Assets/image/training-part1.png)

Berikut adalah Response Model QLoRA:
![Training Loss Curve 2](Assets/image/postman.png)


## 🔮 Pengembangan Lanjutan

Proyek NusaLingua pada tahap awal ini baru menggunakan dataset terbatas dan
format data yang belum sepenuhnya optimal untuk kebutuhan *instruction tuning*.
Meskipun demikian, hasil awal model menunjukkan bahwa pendekatan LoRA pada
model kecil seperti Qwen2.5-1.5B tetap mampu menangkap pola dasar bahasa daerah.

Ke depannya, kualitas model dapat ditingkatkan secara signifikan melalui beberapa
langkah:

### 1. Menambah jumlah dataset secara besar-besaran  
Semakin banyak contoh kalimat dan dialog yang disediakan (terutama dalam format
`system → user → assistant`), semakin baik model memahami struktur bahasa Jawa
dan Sunda. Dataset dapat diperluas dengan:
- dialog tanya-jawab,
- percakapan sehari-hari,
- teks panjang seperti artikel pendek,
- data paralel (Jawa/Indonesia, Sunda/Indonesia),
- kumpulan percakapan multi-turn.

### 2. Menggunakan dataset instruction tuning  
Contoh berbentuk:

```json
{
  "messages": [
    {"role": "system", "content": "..."},
    {"role": "user", "content": "..."},
    {"role": "assistant", "content": "..."}
  ]
}
```


akan membuat model lebih stabil ketika digunakan sebagai chatbot.

### 3. Menambah variasi gaya bahasa  
- Jawa ngoko  
- Jawa krama  
- Sunda loma  
- Sunda lemes  

Masing-masing gaya dapat dibuatkan dataset terpisah untuk meningkatkan kontrol output model.

### 4. Melatih ulang dengan LoRA yang lebih dalam  
Pengaturan rank dan target modules bisa dioptimalkan untuk hasil yang lebih
akurat dan lebih sedikit halusinasi.

### 5. Menyediakan set evaluasi khusus  
Sehingga model dapat diukur secara konsisten dari versi ke versi.

---

## 🌱 Kesimpulan

Proyek ini masih berada pada tahap awal dan menyimpan potensi besar. Dengan
penambahan dataset yang lebih banyak dan lebih terstruktur, model NusaLingua
dapat berkembang menjadi model bahasa daerah Indonesia yang jauh lebih akurat,
stabil, dan mendekati penggunaan dunia nyata. Proyek ini sangat terbuka untuk
kontribusi, pengembangan, serta kolaborasi lanjutan.

