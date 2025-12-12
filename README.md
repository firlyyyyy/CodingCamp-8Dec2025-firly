# 📝 To-Do List App

Sebuah aplikasi daftar tugas (To-Do List) modern dan responsif yang dibangun menggunakan **HTML**, **CSS**, dan **JavaScript** murni. Aplikasi ini memungkinkan pengguna untuk menambahkan tugas dengan tanggal jatuh tempo dan menyaring tugas berdasarkan tanggal.

## ✨ Fitur Utama

* **Tambah Tugas:** Mudah menambahkan tugas baru dengan deskripsi dan tanggal jatuh tempo.
* **Penyaringan Tanggal:** Saring daftar tugas secara instan dengan memilih tanggal tertentu.
* **Hapus Tugas:** Hapus tugas yang sudah selesai atau tidak diperlukan lagi.
* **Antarmuka Responsif:** Desain yang menyesuaikan dengan baik di berbagai ukuran layar (desktop, tablet, dan ponsel).
* **Desain Modern:** Menggunakan gaya minimalis dengan transisi yang halus untuk pengalaman pengguna yang menyenangkan.

## 🛠️ Teknologi yang Digunakan

| Teknologi | Deskripsi |
| :--- | :--- |
| **HTML5** | Struktur dasar aplikasi. |
| **CSS3** | Penataan gaya, layout, dan desain responsif. |
| **JavaScript (ES6+)** | Logika aplikasi, manipulasi DOM, dan pengelolaan data tugas. |
| **Google Fonts (Poppins)** | Font yang digunakan untuk tampilan yang bersih dan modern. |

## 🚀 Cara Menggunakan

1.  **Buka File:** Buka file `index.html` di browser favorit Anda (Chrome, Firefox, dll.).
2.  **Tambahkan Tugas:** Masukkan deskripsi tugas pada kolom input teks dan pilih tanggal jatuh tempo, lalu klik tombol **Add**.
3.  **Saring Tugas:** Gunakan kolom input **Filter by Date** untuk menampilkan hanya tugas-tugas pada tanggal yang dipilih.
4.  **Hapus Tugas:** Klik tombol **Delete** pada item tugas untuk menghapusnya dari daftar.

## 📂 Struktur Proyek

Struktur file proyek ini sederhana dan terorganisir:
## 🧠 Detail Implementasi

### File: `index.html`
Menyediakan struktur formulir untuk input tugas (`#todo-form`, `#todo-input`, `#todo-date`), input filter (`#filter-date`), dan container untuk daftar tugas (`#todo-list`).

### File: `style.css`
* Menggunakan `linear-gradient` untuk latar belakang yang menarik.
* Mengatur tata letak form dengan `flex` dan `gap`.
* Menerapkan desain responsif menggunakan `@media (max-width: 600px)` untuk tata letak kolom tunggal pada perangkat seluler.

### File: `script.js`
* Array `let todos = []` digunakan untuk menyimpan daftar tugas secara in-memory.
* **Menambahkan Tugas:** Event listener `form.addEventListener("submit", ...)` membuat objek tugas baru dengan `id: Date.now()`, `text`, dan `date`, lalu menambahkannya ke array `todos`.
* **Menghapus Tugas:** Fungsi `deleteTodo(id)` memfilter array `todos` untuk mengecualikan tugas dengan ID yang cocok.
* **Penyaringan:** Event listener `filterDate.addEventListener("change", ...)` membandingkan tanggal tugas (`t.date`) dengan tanggal yang dipilih (`selectedDate`) untuk menampilkan daftar yang difilter.
* **Rendering:** Fungsi `renderTodos(list)` bertanggung jawab memperbarui tampilan DOM, membuat elemen `<li>` baru untuk setiap tugas.

## 🤝 Kontribusi

Jika Anda memiliki saran untuk fitur atau peningkatan, jangan ragu untuk membuat *Issue* atau mengirimkan *Pull Request*.
