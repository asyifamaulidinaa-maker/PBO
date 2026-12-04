Memory Management membahas pengelolaan memori ketika program Java berjalan.

Materi yang dibahas:
- Static method: method yang dapat dipanggil melalui nama class atau objek.
- Static variable: variabel milik class yang digunakan bersama oleh objek-objek dari class tersebut.
- Memory allocation: pembagian area memori untuk class, interface, object, dan method yang sedang berjalan.
- Call Stack / Runtime Stack: area yang menyimpan informasi method yang sedang dijalankan, termasuk variabel lokal, parameter formal, nilai balik, dan alamat kembali.
- Call Frame: catatan untuk setiap pemanggilan method yang berisi informasi yang diperlukan selama method berjalan.
- Heap: area memori untuk informasi objek dan informasi static sesuai pembahasan materi.
- Object creation: objek dibuat menggunakan new; variabel referensi berada pada call frame, sedangkan objek berada di heap.
- Memory deallocation: call frame dilepas ketika method selesai.
- Garbage Collection: Java mengidentifikasi objek yang tidak lagi memiliki referensi dan membebaskan memorinya.
Penerapan pada Project
Materi static diterapkan pada class mainbimbell melalui:
- static int jumlahPendaftar untuk menyimpan jumlah pendaftar.
- static void tampilkanData(bimbell data) untuk menampilkan data pendaftaran.
Jumlah pendaftar bertambah setiap kali data pendaftaran berhasil dibuat.
