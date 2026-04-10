1. Perbedaan kecepatan akses antara Array dan Singly Linked List berakar pada bagaimana data disusun di dalam memori fisik (RAM). Array menyimpan elemen-elemennya di blok memori yang berurutan atau kontinu, sedangkan Singly Linked List tersebar di lokasi memori yang acak atau non-kontinu.
2. Secara teoritis, Singly Linked List lebih diunggulkan jika dibandingkan dengan Array ketika aplikasi memerlukan operasi penyisipan atau penghapusan data yang sering dan dilakukan di posisi yang bukan di akhir. Linked List lebih unggul ketika biaya manipulasi pointer ($O(1)$) lebih murah daripada biaya pergeseran memori ($O(n)$).
3. Pada Doubly Linked List, struktur datanya sedikit lebih kompleks karena setiap node memiliki kemampuan untuk "melihat" ke dua arah.
   a. Dampak terhadap Fleksibilitas Penelusuran :
      - Penelusuran Dua Arah (Bidirectional)
      - Kemudahan Penghapusan Node
      - Penyembuhan List (Robustness)
   b. Dampak terhadap Penggunaan Memori
      - Overhead Memori yang Lebih Tinggi
      - Kompleksitas Operasi
  4. Perperbedaan utama terletak pada node terakhirnya. Pada Linked List biasa, pointer next pada node terakhir bernilai NULL (menandakan akhir list). Sedangkan pada Circular Linked List, pointer next pada node terakhir diarahkan kembali ke node pertama (head). Hal ini menciptakan jalur tanpa henti, di mana tidak ada elemen yang secara teknis menjadi "ujung" dari struktur data tersebut.
  5. Di balik layar, Python list bekerja dengan cara yang sangat cerdas untuk menyeimbangkan efisiensi memori dan kecepatan. Ketika sebuah Dynamic Array (seperti list di Python) kehabisan kapasitas saat melakukan append, terjadi mekanisme yang disebut Over-allocation dan Resizing.
     Langkah-langkah :
     - Deteksi Kapasitas Penuh
     - Alokasi Memori Baru (Over-allocation)
     - Alokasi Memori Baru (Over-allocation)
     - Analisis Kompleksitas: Amortized $O(1)$
