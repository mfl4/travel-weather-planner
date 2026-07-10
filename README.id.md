# travel-weather-planner

Sebuah alat Python yang ringan yang menentukan apakah suatu perjalanan dapat dilakukan atau tidak, dengan mempertimbangkan jarak ke tujuan, cuaca, dan pilihan transportasi yang tersedia. Alat ini mengembalikan nilai boolean sederhana dimana `True` jika perjalanan dapat dilanjutkan, `False` jika tidak, berdasarkan seperangkat aturan perjalanan yang sederhana.

## Isi Folder

| Berkas          | Keterangan                                                    |
| --------------- | ------------------------------------------------------------- |
| `main.py`       | Program yang mengevaluasi kelayakan perjalanan & cetak hasil. |
| `LICENSE`       | Dedikasi domain publik CC0 1.0 Universal.                     |
| `.gitignore`    | Aturan abaikan standar Python untuk version control.          |

## Cara Memulai

1. Pastikan Python 3 telah terpasang.
2. Jalankan program dari dalam folder proyek:

   ```bash
   python main.py
   ```

## Cara Kerja

Skrip membaca beberapa input — jarak perjalanan `distance_mi`, flag `is_raining`,
dan opsi transportasi yang tersedia (`has_bike`, `has_car`,
`has_ride_share_app`) — lalu memilih cabang berdasarkan rentang jarak:

```python
distance_mi = 5
is_raining = False
has_bike = True
has_car = False
has_ride_share_app = False

if not distance_mi:
    print(False)

elif distance_mi <= 1:
    if not is_raining:
        print(True)
    else:
        print(False)

elif distance_mi <= 6:
    if has_bike and not is_raining:
        print(True)
    else:
        print(False)

else:
    if has_car or has_ride_share_app:
        print(True)
    else:
        print(False)
```

### Aturan yang Dijelaskan

- **Jarak nol** (`not distance_mi`): perjalanan 0 mil dianggap bukan perjalanan
  nyata, sehingga hasilnya `False`.
- **Sangat dekat** (`<= 1` mil): dapat berjalan kaki — hanya diperbolehkan bila
  **tidak** sedang hujan.
- **Jarak pendek** (`<= 6` mil): sepeda dapat digunakan, tetapi hanya saat
  **tidak** hujan (`has_bike and not is_raining`).
- **Jarak jauh** (`> 6` mil): membutuhkan mobil atau aplikasi ride-share
  (`has_car or has_ride_share_app`) — sepeda tidak lagi cukup.

### Konfigurasi

Ubah variabel di bagian atas `main.py` untuk memodelkan perjalanan lain:

- `distance_mi` — jarak ke tujuan dalam mil.
- `is_raining` — flag cuaca `True`/`False`.
- `has_bike`, `has_car`, `has_ride_share_app` — transportasi yang Anda miliki.

## Output yang Diharapkan

Dengan nilai default di atas (`distance_mi = 5`, tidak hujan, sepeda tersedia):

```
True
```

## Konsep Utama

- Menggunakan `if` / `elif` / `else` untuk memilih satu cabang dari beberapa kasus.
- Menggabungkan kondisi dengan `and`, `or`, dan `not`.
- Menyusun kondisi bersarang di dalam suatu cabang (mis. cek cuaca dalam rentang jarak).
- Mengembalikan satu keputusan boolean dari seperangkat aturan kecil.

## Lisensi

Dirilis di bawah [CC0 1.0](LICENSE), menempatkan karya ini ke dalam domain
publik.
