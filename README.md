# 🍚 Detektor Makanan Basi Berbasis IoT & Machine Learning (ESP32 + Blynk)

Sistem monitoring kesegaran makanan (nasi) secara *real-time* menggunakan mikrokontroler **ESP32**, array sensor gas (**MQ-135** & **MQ-3**), sensor suhu dan kelembapan (**DHT22**), serta klasifikasi cerdas menggunakan algoritma **Decision Tree** yang telah dilatih pada dataset eksperimen dan terintegrasi dengan dashboard **Blynk IoT**.

---

## ✨ Fitur Utama
* **Klasifikasi Berbasis Machine Learning (*Decision Tree*):** Menggunakan model pohon keputusan yang telah dikalibrasi dari 755 sampel pengujian nyata untuk mengklasifikasikan kondisi makanan ke dalam 3 status: **`SEGAR`**, **`WASPADA`**, dan **`BASI`**.
* **Peredam Noise (*Rolling Window* 5 Sampel):** Menghitung rata-rata bergerak (*moving average*) dari 5 pembacaan terakhir (`MQ135_mean5`, `MQ3_mean5`, dan `Gas_total_mean5`) agar prediksi stabil terhadap fluktuasi sinyal sesaat.
* **Sistem Cadangan Otomatis (*Fallback Mode*):** Jika sensor MQ-3 tidak aktif atau terlepas, sistem otomatis beralih menggunakan ambang batas terkalibrasi dari sensor MQ-135.
* **Monitoring Real-Time via Blynk IoT:** Mengirimkan data sensor, grafik tren, status kesegaran, dan indikator status buzzer setiap 2 detik ke aplikasi smartphone.
* **Peringatan Audio Non-Blocking:** Menggunakan *state machine* tanpa `delay()` sehingga proses pembacaan sensor dan komunikasi Wi-Fi/Blynk tetap berjalan mulus saat alarm berbunyi:
  * **`SEGAR`:** Buzzer diam.
  * **`WASPADA`:** Bunyi bip ganda (*"tit... tit..."*) secara berkala.
  * **`BASI`:** Melodi peringatan (*Coffin Dance / Astronomia*).

---

## 🛠️ Komponen Perangkat Keras & Pinout ESP32

| Komponen | Fungsi | Pin ESP32 |
| :--- | :--- | :---: |
| **ESP32 DevKit V1** | Mikrokontroler utama & konektivitas Wi-Fi 2.4 GHz | — |
| **Sensor Gas MQ-135** | Mendeteksi gas amonia ($\text{NH}_3$), $\text{CO}_2$, dan senyawa organik volatil | `GPIO 35` (ADC) |
| **Sensor Gas MQ-3** | Mendeteksi uap alkohol hasil fermentasi bakteri pembusukan | `GPIO 34` (ADC) |
| **Sensor DHT22** | Mengukur suhu ($^\circ\text{C}$) dan kelembapan relatif ($\text{RH}\%$) ruang wadah | `GPIO 4` (Digital) |
| **Active/Passive Buzzer** | Indikator peringatan audio untuk status `WASPADA` dan `BASI` | `GPIO 15` (PWM) |

---

## 🧠 Model AI & Ambang Batas (Threshold)

Model dilatih menggunakan algoritma **Pruned Decision Tree (`max_depth = 2`)** pada dataset hasil akuisisi 8 skenario pengujian (wadah kosong, nasi segar, nasi hangat *magic com*, 8 jam, 12 jam, 24 jam, basi 2 hari, hingga basi 1 bulan) dengan akurasi pengujian sebesar **99,34%** (5-Fold Cross-Validation: **97,75%**).

### Aturan Klasifikasi (ADC 12-Bit `0–4095`)
1. **Mode Utama (MQ-135 + MQ-3 Aktif):**
   * **`SEGAR` (`0`):** `MQ3_mean5 <= 122.50`
   * **`WASPADA` (`1`):** `MQ3_mean5 > 122.50` **dan** `Gas_total_mean5 <= 517.40`
   * **`BASI` (`2`):** `MQ3_mean5 > 122.50` **dan** `Gas_total_mean5 > 517.40`
2. **Mode Cadangan (Jika `MQ3_mean5 < 10`):**
   * **`SEGAR` (`0`):** `MQ135_mean5 <= 174.70`
   * **`WASPADA` (`1`):** `174.70 < MQ135_mean5 <= 312.90`
   * **`BASI` (`2`):** `MQ135_mean5 > 312.90`

---

## 📱 Konfigurasi Datastream Blynk IoT

Buat template di **Blynk Console** dengan pengaturan *Virtual Pin* berikut:

| Virtual Pin | Nama Datastream | Tipe Data | Rentang Nilai | Keterangan |
| :---: | :--- | :---: | :---: | :--- |
| **`V0`** | MQ135 | Integer | `0 – 4095` | Nilai mentah ADC sensor MQ-135 |
| **`V1`** | MQ3 | Integer | `0 – 4095` | Nilai mentah ADC sensor MQ-3 |
| **`V2`** | Suhu | Double | `0 – 60` | Suhu ruangan/wadah ($^\circ\text{C}$) |
| **`V3`** | Kelembapan | Double | `0 – 100` | Kelembapan relatif ($\text{RH}\%$) |
| **`V4`** | Status Teks | String | — | Teks status (`SEGAR`, `WASPADA`, `BASI`) |
| **`V5`** | Level Status | Integer | `0 – 2` | Kode numerik status (`0`, `1`, `2`) |
| **`V6`** | Status Buzzer | Integer | `0 – 1` | Indikator LED buzzer di dashboard (`0` = Mati, `1` = Nyala) |

---

## 💻 Instalasi & Cara Penggunaan

1. **Persiapan Arduino IDE:**
   * Pasang *board package* **ESP32 by Espressif Systems** melalui *Boards Manager*.
   * Pasang *library* berikut melalui *Library Manager*:
     * `Blynk` by Volodymyr Shymanskyy
     * `DHT sensor library` by Adafruit (beserta `Adafruit Unified Sensor`)
2. **Konfigurasi Kredensial:**
   Buka file kode `.ino` dan sesuaikan bagian konfigurasi berikut dengan kredensial milikmu:
   ```cpp
   #define BLYNK_TEMPLATE_ID   "TMPL685UsbiF-"
   #define BLYNK_TEMPLATE_NAME "Detektor Makanan Basi"
   #define BLYNK_AUTH_TOKEN    "AUTHENTICATION_TOKEN_BLYNK"

   const char* WIFI_SSID = "USERNAME_WIFI";
   const char* WIFI_PASS = "PASSWORD_WIFI";
   ```
   *(Pastikan menggunakan jaringan Wi-Fi **2.4 GHz**, karena ESP32 tidak mendukung frekuensi 5 GHz).*
3. **Upload & Pengujian:**
   * Pilih board **DOIT ESP32 DEVKIT V1**, pilih *Port* yang sesuai, lalu klik **Upload**.
   * Buka **Serial Monitor** pada baud rate **`115200`** untuk memantau pembacaan sensor.
   * *(Opsional)* Gunakan perintah berikut pada Serial Monitor untuk menguji alarm dan sinkronisasi dashboard tanpa menunggu sampel makanan:
     * `SIM:SEGAR` — Simulasi status segar
     * `SIM:WASPADA` — Simulasi alarm waspada
     * `SIM:BASI` — Simulasi alarm basi (*Coffin Dance*)
     * `SIM:OFF` — Kembali ke mode prediksi AI otomatis

---
