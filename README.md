# 🧩 Tugas 2 — Error-First Callback

## 📖 Deskripsi
Tugas ini bertujuan untuk memahami **konsep Error-First Callback** yang umum digunakan dalam **Node.js**.  
Fungsi `doTask(data, cb)` akan memanggil callback (`cb`) setelah 100ms:
- Jika `data` **bukan string**, maka callback dikembalikan dengan **error** di argumen pertama.
- Jika `data` **bertipe string**, maka callback dikembalikan dengan hasil `data.toUpperCase()` di argumen kedua.

---

## 💻 Kode Lengkap

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Tugas 2 — Error-First Callback</title>
</head>
<body>
  <script>
    // ===== Jawaban Anda =====
    function doTask(data, cb) {
      // TODO: callback(err, result) setelah 100ms
      setTimeout(() => {
        // Jika bukan string, kirim error di argumen pertama
        if (typeof data !== 'string') {
          return cb(new Error('not string'));
        }
        // Jika string, kirim hasil uppercase di argumen kedua
        cb(null, data.toUpperCase());
      }, 100);
    }

    // ===== Contoh Pengujian Manual =====
    doTask("halo", (err, result) => {
      if (err) {
        console.error("Error:", err.message);
      } else {
        console.log("Hasil:", result); // Output: HALO
      }
    });

    doTask(123, (err, result) => {
      if (err) {
        console.error("Error:", err.message); // Output: Error: not string
      } else {
        console.log("Hasil:", result);
      }
    });
  </script>
</body>
</html>

🧠 Penjelasan
1. Konsep Error-First Callback

Callback pada Node.js biasanya memiliki format seperti ini:

cb(error, result);


error → Berisi objek Error jika terjadi kesalahan.

result → Berisi nilai hasil jika tidak ada error.

Dengan pola ini, developer bisa dengan mudah menangani error dan hasil dalam satu callback.

2. Langkah Kerja Fungsi doTask

Jalankan proses asynchronous menggunakan setTimeout selama 100 ms.

Cek tipe data data.

Jika bukan string, kirim callback dengan new Error('not string').

Jika string, kirim callback dengan null (tidak ada error) dan hasil data.toUpperCase().

3. Contoh Alur Eksekusi
Input	Output (Setelah 100ms)	Keterangan
"halo"	HALO	Data valid, diubah jadi huruf besar
123	Error: not string	Data tidak valid (bukan string)
4. Kenapa Pakai setTimeout?

setTimeout di sini berfungsi untuk mensimulasikan proses asynchronous, seperti:

Membaca file dari sistem,

Mengambil data dari server,

Atau menjalankan proses yang memakan waktu.