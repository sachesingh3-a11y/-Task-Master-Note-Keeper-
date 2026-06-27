# TaskMaster - Persistent To-Do List App

Aplikasi TaskMaster adalah aplikasi pencatatan tugas harian (To-Do List) berbasis React Native (Expo) yang menggunakan **AsyncStorage** untuk menjaga persistensi data. Data tugas yang dimasukkan tidak akan hilang meskipun aplikasi ditutup total atau perangkat dimuat ulang.

## 🚀 Fitur Aplikasi

### Level 1 — Fitur Wajib (Core)
- [x] **CREATE:** Menambah tugas baru dengan validasi input (menolak teks kosong).
- [x] **READ:** Memuat data dari AsyncStorage secara otomatis saat aplikasi pertama kali dijalankan menggunakan `useEffect`.
- [x] **DELETE:** Menghapus tugas tertentu dan memperbarui isi data di penyimpanan lokal secara tersinkronisasi.
- [x] Menggunakan `JSON.stringify` untuk serialisasi data saat disimpan dan `JSON.parse` saat dimuat kembali.
- [x] Merender daftar tugas secara efisien menggunakan `FlatList`.
- [x] **Empty State:** Menampilkan pesan khusus yang ramah pengguna apabila tidak ada tugas yang tersimpan.

### Level 2 — Pengembangan Fitur (Terpilih)
- [x] **✏️ UPDATE (Toggle Status):** Menandai tugas yang sudah selesai dengan mengetuk tugas tersebut (memicu efek coretan tulisan/strike-through).
- [x] **🗑️ Konfirmasi Hapus:** Menampilkan pop-up `Alert` bawaan sistem untuk mengonfirmasi tindakan sebelum data benar-benar dihapus secara permanen.

---

## 📱 Bukti Persistensi & Antarmuka (Screenshots)
empty set


<img width="1080" height="2372" alt="load" src="https://github.com/user-attachments/assets/ff48b856-a96a-417c-876e-7a0f700b16ea" />









list




<img width="1080" height="2372" alt="list" src="https://github.com/user-attachments/assets/cbf63bbd-e29b-487f-8ed6-73bd9ed59659" />










delete




<img width="1080" height="2372" alt="update" src="https://github.com/user-attachments/assets/ba25776e-8054-4bcd-a163-cc5b92d6a222" />




---

## 🛠️ Tech Stack
- **Framework:** React Native (Expo SDK)
- **Storage:** @react-native-async-storage/async-storage
- **Platform Pengujian:** HP Fisik via Expo Go

---

## 🔗 Link Expo Snack
Uji coba aplikasi interaktif secara langsung melalui tautan berikut:
https://snack.expo.dev/@sache/blessed-red-salsa

link github
[https://github.com/sachesingh3-a11y/-Task-Master-Note-Keeper-]
