# 🏋️ Prediksi Churn Member Gym

Aplikasi web berbasis **Streamlit** untuk memprediksi apakah seorang member gym akan **berhenti berlangganan (churn)** atau tetap bertahan, menggunakan model *Machine Learning* (Logistic Regression) yang dilatih di Google Colab.

> Tugas Besar – Part 3

---

## 📌 Deskripsi Proyek

Churn (member berhenti) adalah masalah utama bagi bisnis berbasis langganan seperti pusat kebugaran. Dengan memprediksi member yang berisiko churn lebih awal, pihak gym dapat memberikan penawaran atau pendekatan khusus untuk mempertahankan mereka.

Proyek ini memuat model hasil training (`model/model_churn_gym.pth`) ke dalam antarmuka web sederhana sehingga prediksi dapat dilakukan tanpa menulis kode, baik untuk **satu member** maupun **banyak member sekaligus** lewat file CSV.

## ✨ Fitur

- **Prediksi satu member** – isi formulir data member, lalu lihat hasil prediksi dan probabilitas churn.
- **Prediksi batch dari CSV** – upload file CSV, hasil prediksi ditampilkan dalam tabel beserta jumlah member berisiko churn.
- **Unduh hasil** – hasil prediksi batch dapat diunduh dalam format CSV.
- **Validasi input** – aplikasi memeriksa kelengkapan kolom CSV dan keberadaan file model.

## 🧠 Model

| Komponen | Detail |
|---|---|
| Algoritma | Logistic Regression (`class_weight='balanced'`, penalti L2, `max_iter=3000`, `random_state=42`) |
| Preprocessing | scikit-learn `Pipeline` + `ColumnTransformer` (imputasi & scaling untuk fitur numerik) |
| Target | `1` = churn, `0` = bertahan |
| Format file | Disimpan dengan `joblib` (berekstensi `.pth`, **bukan** PyTorch) |
| Versi scikit-learn | `1.6.1` (sama dengan saat training di Colab) |

### Fitur Input

| Fitur | Keterangan |
|---|---|
| `gender` | Jenis kelamin (1 = laki-laki, 0 = perempuan) |
| `Near_Location` | Tinggal/bekerja dekat gym (1 = ya, 0 = tidak) |
| `Partner` | Member dari perusahaan partner (1 = ya, 0 = tidak) |
| `Promo_friends` | Mendaftar lewat promo ajak teman (1 = ya, 0 = tidak) |
| `Phone` | Menyediakan nomor telepon (1 = ya, 0 = tidak) |
| `Contract_period` | Durasi kontrak dalam bulan (1, 6, atau 12) |
| `Group_visits` | Mengikuti kelas grup (1 = ya, 0 = tidak) |
| `Age` | Usia member |
| `Avg_additional_charges_total` | Total pengeluaran tambahan di luar keanggotaan |
| `Month_to_end_contract` | Sisa bulan hingga kontrak berakhir |
| `Lifetime` | Lama menjadi member (bulan) |
| `Avg_class_frequency_total` | Rata-rata kunjungan per minggu selama seluruh masa keanggotaan |
| `Avg_class_frequency_current_month` | Rata-rata kunjungan per minggu pada bulan berjalan |

### Output

- `prediksi` – label `0` (bertahan) atau `1` (churn)
- `probabilitas_churn` – peluang member churn (0–1)

## 🗂️ Struktur Proyek

```
gym-churn-app/
├── app.py                      # Antarmuka web (User Interface) Streamlit
├── predictor.py                # Pemuatan model & fungsi prediksi
├── model/
│   └── model_churn_gym.pth     # Model hasil training (scikit-learn Pipeline)
├── requirements.txt            # Daftar dependensi
└── README.md
```

## 🛠️ Teknologi

- [Python](https://www.python.org/)
- [Streamlit](https://streamlit.io/) – antarmuka web
- [scikit-learn](https://scikit-learn.org/) – model & pipeline
- [pandas](https://pandas.pydata.org/) & [NumPy](https://numpy.org/) – pengolahan data
- [joblib](https://joblib.readthedocs.io/) – memuat model

## 🚀 Cara Menjalankan

1. **Clone repository**
   ```bash
   git clone https://github.com/USERNAME/NAMA-REPO.git
   cd NAMA-REPO
   ```

2. **(Opsional) Buat virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate      # Windows: venv\Scripts\activate
   ```

3. **Install dependensi**
   ```bash
   pip install -r requirements.txt
   ```

4. **Jalankan aplikasi**
   ```bash
   streamlit run app.py
   ```

5. Buka alamat yang tampil di terminal (biasanya `http://localhost:8501`).

> ⚠️ Versi scikit-learn dipatok `1.6.1` agar sama dengan saat training di Colab. Versi berbeda dapat menimbulkan peringatan atau hasil yang tidak valid saat memuat model.

## 📄 Format CSV untuk Prediksi Batch

File CSV harus memiliki kolom berikut (nama kolom harus persis sama):

```text
gender, Near_Location, Partner, Promo_friends, Phone, Contract_period,
Group_visits, Age, Avg_additional_charges_total, Month_to_end_contract,
Lifetime, Avg_class_frequency_total, Avg_class_frequency_current_month
```

Contoh isi file:

```csv
gender,Near_Location,Partner,Promo_friends,Phone,Contract_period,Group_visits,Age,Avg_additional_charges_total,Month_to_end_contract,Lifetime,Avg_class_frequency_total,Avg_class_frequency_current_month
1,1,0,0,1,1,0,29,135.0,1.0,3,1.8,1.7
0,1,1,1,1,12,1,31,200.5,11.0,7,2.4,2.5
```

## ☁️ Deploy Gratis (Opsional)

1. Push repository ini ke GitHub.
2. Buka [share.streamlit.io](https://share.streamlit.io) dan hubungkan dengan akun GitHub.
3. Pilih repository ini, lalu tentukan `app.py` sebagai *main file*.
4. Klik **Deploy**.

## 📤 Upload ke GitHub

```bash
git init
git add .
git commit -m "Aplikasi prediksi churn member gym"
git branch -M main
git remote add origin https://github.com/USERNAME/NAMA-REPO.git
git push -u origin main
```

## 👤 Author

- **Nama** : DHIMAS AJIE EKA PRASETYA
- **NIM** : 202343501601
- **Mata Kuliah** : MACHINE LEARNING

---

⭐ Jika proyek ini bermanfaat, jangan lupa beri bintang pada repository ini!
