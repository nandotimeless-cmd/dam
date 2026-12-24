# Dam bareng teman

Game dam (checkers) untuk dua orang di browser. Buat link, kirim ke teman, langsung main. Tanpa daftar.

**Main:** https://nandotimeless-cmd.github.io/dam/

## Fitur

- Undangan lewat link, orang ketiga bisa menonton
- Papan 8×8 atau 10×10
- Aturan bisa diatur: raja jalan jauh, wajib makan, biji makan mundur
- Ulang langkah, ajak seri, menyerah, dan main lagi dengan warna bertukar
- Permainan berlanjut setelah halaman di-refresh
- Mode berdua di satu HP

## Teknis

Semuanya ada di `index.html`, tanpa proses build dan tanpa server sendiri.

- Sambungan utama: WebRTC langsung antar browser, dengan [PeerJS](https://peerjs.com).
- Sambungan cadangan: [ntfy.sh](https://ntfy.sh), dipakai kalau sambungan langsung gagal. Nama panggilan dan langkah permainan lewat layanan ini tanpa enkripsi ujung ke ujung, jadi jangan pakai nama yang bersifat rahasia.

Untuk mencoba di komputer sendiri: `npx serve` lalu buka alamat yang muncul.
