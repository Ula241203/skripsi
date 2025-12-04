# 🧠 Sistem Analisis Sentimen Review Game Genshin Impact Menggunakan Metode Naïve Bayes & Support Vector Machine (SVM)

Repository ini berisi proyek skripsi yang mengembangkan sistem analisis sentimen untuk mengklasifikasikan ulasan pengguna pada **Game Genshin Impact di Google Play Store** ke dalam tiga kategori: **Positif, Negatif, dan Netral**. Proyek ini memanfaatkan metode Machine Learning untuk menghasilkan analisis yang akurat dan objektif.

---

## 👨‍💻 Tentang Pembuat
**Nama:** M. Misbahul Fuadil Ula  
**Program Studi:** Teknik Informatika  
**Perguruan Tinggi:** Universitas Nahdlatul Ulama Sunan Giri Bojonegoro  
Proyek ini diselesaikan sebagai salah satu syarat untuk memperoleh gelar Sarjana Komputer (S.Kom).

---

## 📌 Ringkasan Proyek
Sistem analisis sentimen ini dibangun melalui tahapan:

1. Pengumpulan data ulasan Google Play Store
2. Preprocessing teks (case folding, tokenizing, stopword removal, stemming)
3. Balancing dataset dengan Random Under Sampling (RUS)
4. Pembobotan kata menggunakan TF-IDF
5. Pelatihan algoritma Machine Learning:
   - Naïve Bayes
   - Support Vector Machine (SVM)
6. Evaluasi model untuk mendapatkan performa terbaik
7. Implementasi ke sistem berbasis web untuk input review & tampilan hasil

---

## 🚀 Fitur Utama Sistem Web
- Analisis sentimen otomatis berdasarkan input user
- Sistem login & register
- Visualisasi hasil analisis
- Riwayat analisis per pengguna
- Database penyimpanan hasil sentimen
- Tampilan UI responsif dan user-friendly

---

## 🛠️ Teknologi yang Digunakan
| Komponen | Teknologi |
|---------|-----------|
| Machine Learning | Python, Scikit-Learn, TF-IDF |
| Preprocessing & Balancing | RapidMiner & Python |
| Web Backend | (Sesuaikan: Laravel / Flask / Node.js) |
| Frontend | HTML, CSS, Bootstrap |
| Database | MySQL |
| Tools Tambahan | Google Play Scraper |
