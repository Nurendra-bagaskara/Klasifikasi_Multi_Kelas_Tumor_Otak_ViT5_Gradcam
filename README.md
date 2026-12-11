# Klasifikasi Multi-Kelas Tumor Otak pada Citra MRI Menggunakan ViT-5 Berbasis Explainable AI

Nama : Nurendra Bagaskara
NIM : [isi NIM]
Kode dan hasil penelitian Tugas Akhir, Universitas Telkom.

## Dataset

Brain Tumor MRI Dataset (Nickparvar). [isi tautan, versi, dan tanggal akses]

Dataset tidak disertakan di folder ini. Unduh dari tautan di atas (`archive_brainTumor.zip`).
Data latih 5.600 citra dan data uji 1.600 citra (400 per kelas).

## Isi folder

| Folder | Isi |
|---|---|
| `Audit_Data` | Audit berkas identik (MD5) pada data mentah. |
| `training` | Notebook pelatihan, lima run per konfigurasi: ViT-5 (model utama), tanpa augmentasi, tanpa Register Tokens, dan ViT-B/16. Hasil tiap run (`hasil.json`, `config.json`, `y_pred.npy`, `best_model.pth`, dan lainnya) tersimpan di folder run masing-masing. |
| `Rekap` | Notebook rekapitulasi per konfigurasi: tabel hasil, rata-rata ± SD, dan pemeriksaan konsistensi. |
| `Gradcam` | Notebook Grad-CAM dan analisis norma token, serta gambar hasilnya (`Vit5`, `Vit5_noRegis`, `Vitb16`). |

## Urutan menjalankan

1. `Audit_Data`: audit dataset mentah.
2. `training`: pembersihan (MD5), pembagian data, dan pelatihan, lima run per konfigurasi.
3. `Rekap`: rekapitulasi hasil tiap konfigurasi.
4. `Gradcam`: Grad-CAM dan norma token (ganti pilihan `MODEL` di sel pengaturan).

## Pengaturan utama

- **Pembersihan data:** MD5 pada folder Training, sebelum pembagian data.
- **Pembagian data:** 80:20 per kelas, seed 42 (tetap untuk semua run); 4.341 latih, 1.088 validasi, 1.600 uji.
- **Seed pelatihan:** 1 sampai 5 (satu per run).
- **Pelatihan:** fine-tuning penuh, AdamW (learning rate 1e-4, weight decay 0,01), CosineAnnealingLR, batch 32, maksimum 25 epoch, early stopping (patience 5, berdasarkan akurasi validasi).
- **Metrik utama:** Macro F1-score.
- **Grad-CAM:** run representatif (akurasi validasi tertinggi), 24 sampel citra uji per model.

## Lingkungan

Google Colab (GPU). Python, PyTorch, timm 0.4.12, einops.
Kode ViT-5: https://github.com/wangf3014/ViT-5
Bobot pretrained ViT-5-Base: [isi tautan]

## Catatan

- Jalur di notebook mengarah ke `/content/drive/MyDrive/TA - Final/...`. Sesuaikan jalur tersebut jika dijalankan dari lokasi lain.
- [Opsional: tambahkan hal lain yang perlu diketahui pembaca, misalnya letak folder hasil run atau berkas yang tidak disertakan karena ukurannya besar.]
