# Hidrologi Data Indonesia

Paket data terbuka per petak 1 x 1 derajat untuk analisis hidrologi di Indonesia. Tiap petak dinamai menurut sudut barat dayanya, misalnya `S07E106`. Repo ini hanya berisi data turunan dari sumber terbuka, bukan data resmi lembaga mana pun.

| Folder | Isi | Format |
|---|---|---|
| `dem/` | Elevasi, 1 detik busur | GeoTIFF int16 (int32 untuk petak yang puncaknya di atas 3.270 m), satuan 0,1 m, nodata -32768 |
| `lahan/` | Tutupan lahan 2021, 0,9 detik busur | GeoTIFF uint8, kode kelas ESA WorldCover |
| `tanah/` | Pasir (pita 1) dan liat (pita 2), rata-rata tertimbang 0-100 cm, 0,0025 derajat | GeoTIFF int16, satuan 0,1%, nodata -1 |
| `hujan/` | Hujan harian 2001-2025 (UTC), 10 x 10 sel 0,1 derajat | LZMA (.xz), uint16 satuan 0,01 mm, kosong 65535 |

Susunan `hujan/`: larik byte `[2, 10, 10, 9131]` (byte rendah, byte tinggi; lintang dari selatan; bujur dari barat; hari sejak 1 Januari 2001).

## Mengambil satu petak saja

```bash
git clone --depth 1 --filter=blob:none --no-checkout <alamat repo ini> data
cd data && git checkout HEAD -- dem/S07E106.tif
```

## Sumber, lisensi, dan perubahan

Lisensi mengikuti sumber masing-masing. Cantumkan atribusi berikut bila memakai datanya.

- **`dem/`**: Copernicus DEM GLO-30. Produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved. The organisations in charge of the Copernicus programme by law or by delegation do not incur any liability for any use of the Copernicus WorldDEM-30. Perubahan: dibulatkan ke 0,1 m dan dikompresi ulang.
- **`lahan/`**: © ESA WorldCover project 2021 / Contains modified Copernicus Sentinel data (2021) processed by ESA WorldCover consortium, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Perubahan: disampel satu dari tiap 3 x 3 piksel.
- **`tanah/`**: SoilGrids 2.0, ISRIC World Soil Information, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Poggio dkk. (2021), SOIL 7, 217-240. Perubahan: rata-rata tertimbang lima lapisan, diproyeksikan ke lintang-bujur.
- **`hujan/`**: GPM IMERG melalui NASA Langley Research Center (LaRC) POWER Project, funded through the NASA Earth Science/Applied Science Program. Perubahan: dipotong per petak dan dikompresi ulang.

Data disediakan apa adanya, tanpa jaminan. Pemilik sumber data tidak mendukung atau mengesahkan repo ini.
