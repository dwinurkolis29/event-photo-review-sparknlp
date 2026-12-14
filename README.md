# Analisis Sentimen & Emosi Ulasan Aplikasi Fotoyu (Spark NLP) — Studi Validasi Kebutuhan Deteksi Nomor BIB Pelari

Proyek ini mengimplementasikan pipeline **Spark NLP Open Source** untuk menganalisis ulasan pengguna aplikasi **Fotoyu** (`com.supergiga.generasi`, 1M+ unduhan) di Google Play Store.

Fokus analisis adalah mengevaluasi pengalaman pengguna terhadap pencarian foto event lari/olahraga berbasis **deteksi wajah & verifikasi selfie**, sebagai validasi masalah riil (*problem validation*) untuk pengembangan aplikasi alternatif berbasis **Runner BIB Number Recognition** (terkait proyek `runner-bib-recognition`).

## Hasil Riset Aplikasi Pembanding (Mengapa Fokus ke Fotoyu?)
Berdasarkan penelusuran langsung di Google Play Store:
- **Fotoyu (`com.supergiga.generasi`)**: Satu-satunya aplikasi marketplace foto event lari/trail run/olahraga berskala besar di Google Play Store dengan ratusan ulasan aktif (622 ulasan unik >= 4 kata dalam bahasa Inggris).
- **Aplikasi khusus foto lari lain di Play Store** masih minim ulasan: *FindMyShots* (`com.symph.findmyshots`, 2 ulasan), *FindmyBIB* (`com.runtizen.findmybib`, 1 ulasan), *RaceTale* (`com.racetale.app`, 0 ulasan).
- **Platform global populer** (*Sportograf, MarathonFoto, FinisherPix, GeoSnapShot, GOTAG.me*): beroperasi lewat portal web, bukan aplikasi Play Store.
- **Aplikasi photo sharing umum** (*Kwikpic, Kamero, Piufoto*): lebih mengarah ke *event photo sharing* umum/pernikahan, bukan ekosistem event lari seperti Fotoyu.

## Sumber Resmi Rujukan Spark NLP
- Portal Demo: https://nlp.johnsnowlabs.com/detect_sentiment_emotion
- Notebook Sentiment Analysis resmi: https://github.com/JohnSnowLabs/spark-nlp-workshop/blob/master/tutorials/streamlit_notebooks/SENTIMENT_EN.ipynb
- Notebook Emotion Detection resmi: https://github.com/JohnSnowLabs/spark-nlp-workshop/blob/master/tutorials/streamlit_notebooks/SENTIMENT_EN_EMOTION.ipynb
- Library Inti: https://github.com/JohnSnowLabs/spark-nlp

## Struktur Folder
- `BDA_Tugas_2_Event_photo_sentiment_emotion_sparknlp.ipynb` — Notebook Google Colab *self-contained* beserta output hasil eksekusi (menjawab poin 1–4 tugas).
- `data/fotoyu_reviews.csv` — Salinan lokal 622 ulasan asli Fotoyu dari Google Play Store (berbahasa Inggris).
- `requirements.txt` — Daftar dependensi Python.
