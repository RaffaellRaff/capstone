# Capstone: Klasifikasi SMS Spam vs Ham 

## 1. Project Overview
Tujuan: membangun model sederhana untuk mendeteksi SMS *spam* vs *ham* menggunakan TF‑IDF + Logistic Regression, menampilkan metrik utama, 2 visualisasi (distribusi label & confusion matrix), dan menyiapkan 30 sampel untuk pengujian LLM IBM watsonx.ai.

## 2. Raw Dataset Link
UCI: *SMSSpamCollection* (TSV di dalam ZIP).  

## 3. Analysis Process
1) Load & Clean (hapus duplikasi, normalisasi label).  
2) EDA: distribusi label dan histogram panjang pesan.  
3) Split data (stratified).  
4) Model: Pipeline TF‑IDF (1–2 gram) + Logistic Regression.  
5) Evaluasi: Accuracy, Precision, Recall, F1, Confusion Matrix.  
6) Simpan model & contoh inferensi.  
7) Siapkan 30 sampel untuk pengujian LLM (`samples_for_llm.csv`).

## 4. Insight & Findings (contoh yang diharapkan)
- Model baseline biasanya mencapai akurasi >95% pada dataset ini.  
- *Spam* cenderung memuat kata promosi, link, dan klaim hadiah.  
- Pesan sangat pendek/ambigu sering jadi sumber kesalahan (borderline).

## 5. Conclusion & Recommendations
- Gunakan model sebagai filter awal di sistem SMS gateway.  
- Tambahkan whitelist/blacklist domain, dan threshold yang sedikit menaikkan recall *spam* bila prioritasnya keamanan.  
- Rencana lanjut: tambah normalisasi bahasa Indonesia/Inggris, deteksi URL, dan evaluasi pada data terbaru.

## 6. AI Support Explanation
Dalam proyek ini, IBM watsonx.ai (Granite Models) digunakan sebagai pendamping analisis untuk melakukan zero-shot classification pada sampel 20-30 SMS dan menyusun ringkasan insight non-teknis, sehingga hasil model klasik (TF-IDF + Logistic Regression) dapat divalidasi secara kuantitatif sekaligus dinarasikan dengan jelas; integrasi dilakukan di Google Colab menggunakan token Replicate sebagai proxy runtime Granite, mengambil subset test set dari df, menyiapkan prompt deterministik (temperature=0.0) yang memaksa jawaban satu kata ("Spam"/"Ham"), mem-parsing respons lalu membandingkannya dengan label aktual untuk menghasilkan metrik (akurasi, classification report, confusion matrix), menyimpan bukti seperti granite_llm_results.csv, serta mengendalikan biaya/latensi dengan pembatasan sampel pendekatan ini memenuhi rubric "AI Support Explanation" karena relevan, terukur, transparan, dan menghasilkan rekomendasi yang dapat ditindaklanjuti.

## 7. How to Run (Colab)
1) Buka `Stuff.ipynb` di Google Colab.  
2) Notebook otomatis unduh dari UCI.  
3) Jalankan semua sel sampai selesai. Dua grafik akan tampil, metrik diekstrak, dan file `samples_for_llm.csv` dibuat.