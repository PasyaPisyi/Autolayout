# Auto Layout (Geode mod)

Tombol **Auto** di editor Geometry Dash untuk membuat pola objek otomatis:
Spiral, Wave, Circle, Grid.

## Cara build

1. Install Geode CLI + SDK: https://docs.geode-sdk.org/getting-started/
2. Pastikan variabel environment `GEODE_SDK` sudah diset.
3. Di folder project ini:

```
geode build
```

File `.geode` hasilnya ada di folder `build/`. Taruh di folder `geode/mods` game, atau pakai `geode package install`.

## Cara pakai

1. Buka editor level, tekan tombol **Auto** (pojok kanan atas).
2. Tap tombol pola untuk ganti Spiral / Wave / Circle / Grid.
3. Isi Object ID (1 = block biasa), jumlah, dan parameter pola.
4. Tekan **Generate**. Pola berpusat di objek yang sedang dipilih (atau tengah layar).
5. Salah, tinggal Ctrl+Z (undo) per objek.

## Parameter per pola

| Pola   | Param 1       | Param 2        | Param 3        |
|--------|---------------|----------------|----------------|
| Spiral | radius awal   | tambah/langkah | sudut/langkah  |
| Wave   | jarak X       | amplitudo      | sudut/langkah  |
| Circle | radius        | sudut awal     | (tidak dipakai)|
| Grid   | jumlah kolom  | jarak X        | jarak Y        |

## Catatan

- Kode ditulis untuk Geode 4.x. Kalau versi Geode/GD kamu beda, sesuaikan `geode` dan `gd` di `mod.json`
  (cara gampang: buat project baru dengan `geode new`, lalu salin `src/main.cpp`).
- Batas maksimal 1000 objek per generate biar editor tidak lag.
