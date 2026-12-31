# vigenerepy

Program Python sederhana untuk enkripsi dan dekripsi teks dengan Vigenère cipher.

## Cara kerja

- Kunci diulang sepanjang huruf pada pesan. Karakter selain huruf (spasi, angka, tanda baca) tidak diubah dan tidak memakai huruf kunci.
- Huruf besar dan kecil tetap dipertahankan.
- Program meminta pesan dan kunci, lalu menampilkan hasil enkripsi dan hasil dekripsinya kembali.

Kunci sebaiknya hanya berisi huruf.

## Cara menjalankan

Butuh Python 3, tanpa library tambahan.

```bash
python main.py
```

Contoh:

```
Enter a massage: Hello World
Enter a key : key
Ciphertext : Rijvs Uyvjn
Decrypt Plaintext : Hello World
```
