Encapsulation atau enkapsulasi adalah proses pembungkusan data dan method dalam class, yang juga dikenal sebagai information hiding. Tujuannya adalah membatasi akses langsung terhadap data dan melindungi integritas data objek.

Materi yang dibahas:
- Class: blueprint yang mendefinisikan variabel dan method.
- Object: turunan atau instance dari suatu class yang berisi variabel dan method terkait.
- Abstraction: menggunakan objek tanpa harus mengetahui seluruh detail cara kerjanya.
- Encapsulation: menyembunyikan detail implementasi dari pengguna.
- Access modifier:
  - private: hanya dapat diakses oleh class yang memilikinya.
  - protected: dapat diakses oleh class itu sendiri dan class turunannya.
  - public: dapat diakses dari bagian lain program.
- Getter: method untuk mengambil nilai atribut private.
- Setter: method untuk mengubah nilai atribut private.
- Constructor: method khusus yang namanya sama dengan class dan tidak memiliki tipe nilai balik; biasanya digunakan untuk menginisialisasi objek.
Penerapan pada Project
Class bimbell digunakan untuk menyimpan data pendaftaran. Atribut seperti nama, paket, harga, dan bulan dibuat private.

Akses dan perubahan data dilakukan melalui getter dan setter, seperti getNama(), setNama(), getHarga(), dan setHarga().
