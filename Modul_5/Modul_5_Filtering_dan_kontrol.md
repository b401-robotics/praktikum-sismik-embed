# MODUL 5
# PEMROSESAN DATA DAN DASAR SISTEM KONTROL

---

## Daftar Isi
- [MODUL 5](#modul-5)
- [PEMROSESAN DATA DAN DASAR SISTEM KONTROL](#pemrosesan-data-dan-dasar-sistem-kontrol)
  - [Daftar Isi](#daftar-isi)
  - [A. Capaian Pembelajaran](#a-capaian-pembelajaran)
  - [B. Alat dan Bahan](#b-alat-dan-bahan)
  - [C. Dasar Teori](#c-dasar-teori)
    - [C.1 Pulse Encoder sebagai Sinyal Kendali](#c1-pulse-encoder-sebagai-sinyal-kendali)
    - [C.2 Filtering Sederhana — Low-Pass Filter Alpha](#c2-filtering-sederhana--low-pass-filter-alpha)
    - [C.3 Filtering Lanjut — Kalman Filter](#c3-filtering-lanjut--kalman-filter)
    - [C.4 Sistem Kontrol Closed-Loop](#c4-sistem-kontrol-closed-loop)
    - [C.5 Kontrol PID](#c5-kontrol-pid)
  - [D. Persiapan Sebelum Praktikum](#d-persiapan-sebelum-praktikum)
  - [E. Kegiatan Praktikum](#e-kegiatan-praktikum)
    - [PERCOBAAN 1 — Filtering Low-Pass Alpha pada MPU6500 (Akselerometer)](#percobaan-1--filtering-low-pass-alpha-pada-mpu6500-akselerometer)
    - [PERCOBAAN 2 — Filtering Kalman pada MPU6500 (Akselerometer)](#percobaan-2--filtering-kalman-pada-mpu6500-akselerometer)
    - [PERCOBAAN 3 — Kontrol Closed-Loop: On-Off vs Proportional (P) Berdasarkan Pulse Encoder](#percobaan-3--kontrol-closed-loop-on-off-vs-proportional-p-berdasarkan-pulse-encoder)
    - [PERCOBAAN 4 — Kontrol PID Lengkap \& Tuning Berdasarkan Pulse Encoder](#percobaan-4--kontrol-pid-lengkap--tuning-berdasarkan-pulse-encoder)
  - [F. Tugas Modul](#f-tugas-modul)
  - [G. Referensi](#g-referensi)

---

## A. Capaian Pembelajaran

Setelah menyelesaikan Modul 5, praktikan mampu:
1. Menerapkan filtering sederhana (low-pass filter berbasis alpha) untuk mengurangi noise pada sinyal sensor (akselerometer MPU6500)
2. Mengenal Kalman filter sebagai metode filtering yang lebih lanjut (*advanced*) dibanding filter alpha
3. Menjelaskan konsep sistem kontrol closed-loop, serta mengimplementasikan kontrol on-off dan Proportional (P) berdasarkan laju pulse encoder secara langsung (tanpa konversi ke RPM)
4. Mengimplementasikan kontrol PID lengkap untuk mengatur kecepatan motor DC berdasarkan target laju pulse encoder, serta melakukan tuning parameter

---

## B. Alat dan Bahan

1. ESP32
2. IMU MPU6500
3. Motor DC Brushed + Encoder Quadrature (JGA25-370)
4. Motor Driver (L298N)
5. Button
6. Adapter AC-DC
7. Kabel
8. Laptop
9. Kabel data

---

## C. Dasar Teori

> **Ringkasan Istilah Penting pada Modul Ini:**
> | Istilah | Pengertian Singkat |
> |---|---|
> | **Pulse Rate** | Laju pulse encoder per satuan waktu (pulse/detik) — dipakai langsung sebagai variabel terkendali pada modul ini, tanpa dikonversi ke RPM |
> | **Noise** | Fluktuasi acak yang tidak diinginkan pada pembacaan sensor meskipun kondisi fisik sebenarnya stabil |
> | **Filter** | Algoritma pemrosesan sinyal untuk meredam *noise* sehingga nilai pembacaan menjadi lebih halus |
> | **Setpoint** | Nilai target yang ingin dicapai sistem kontrol (mis. target 150 pulse/detik) |
> | **Error** | Selisih antara nilai target (*setpoint*) dan nilai aktual yang terukur saat ini |
> | **Steady-state error** | Selisih yang tetap tersisa terhadap *setpoint* meskipun respons sistem sudah mencapai kondisi tunak (stabil) |
> | **PID** | Metode kontrol umpan balik yang menggabungkan aksi *Proportional*, *Integral*, dan *Derivative* menjadi satu sinyal koreksi |
> | **Tuning** | Proses penyesuaian parameter kontrol ($K_p$, $K_i$, $K_d$) untuk mendapatkan karakteristik respons sistem yang optimal |
> | **Overshoot** | Lonjakan respons yang melampaui nilai *setpoint* sesaat sebelum akhirnya melandai menuju kondisi stabil |

### C.1 Pulse Encoder sebagai Sinyal Kendali
Setiap kali poros encoder berputar, sejumlah pulse listrik dihasilkan — semakin cepat putarannya, semakin banyak pulse yang terhitung dalam satu satuan waktu. Pendekatan umum adalah mengonversi cacahan pulse ini ke satuan **RPM** (*Revolutions Per Minute*) menggunakan konstanta **CPR** (*Counts Per Revolution*) dan rasio *gearbox*.

**Pada modul ini, konversi ke RPM tersebut tidak dilakukan.** Sistem kontrol langsung menggunakan **laju pulse mentah** sebagai variabel yang diukur dan dikendalikan, dihitung dari pertambahan jumlah pulse ($\Delta\text{Count}$) selama selang waktu pencuplikan ($\Delta t$ dalam detik):

```
pulseRate = deltaCount / deltaTime     // satuan: pulse/detik
```

Pendekatan ini lebih sederhana secara komputasi dan tidak memerlukan kalibrasi CPR/rasio *gearbox* di awal. Satuan pulse/detik tetap dapat dikonversi ke satuan fisis lain (RPM, kecepatan linear roda, dll.) di kemudian hari melalui kalibrasi terpisah — misalnya dengan memetakan hubungan antara pulse/detik dan tegangan keluaran encoder pada kecepatan tertentu — namun kalibrasi semacam itu berada di luar cakupan modul ini.

<img src="../img/anim_quadrature_direction.gif" alt="Gambar 1: Animasi sinyal quadrature encoder Channel A dan Channel B, menunjukkan bagaimana urutan fasa antar kedua channel menentukan arah putaran (maju vs mundur)" width="70%">

*Gambar 1: Animasi sinyal quadrature encoder Channel A dan Channel B — perhatikan urutan fasa antar kedua channel berbalik saat arah putaran berbalik (Channel A mendahului B saat maju/CW, Channel B mendahului A saat mundur/CCW)*

### C.2 Filtering Sederhana — Low-Pass Filter Alpha
Sinyal sensor mentah (misalnya pembacaan akselerometer `rawAccel`, atau laju pulse encoder `rawPulseRate`) yang dihitung langsung dari pembacaan/pencacahan diskret umumnya mengandung **noise** — nilainya berfluktuasi tajam antar periode pencuplikan. Metode paling sederhana untuk menghaluskan sinyal tersebut adalah **Low-Pass Filter berbasis Alpha** (*Exponential Moving Average*), dengan persamaan rekursif:

```
filtered_baru = α × filtered_lama + (1 - α) × raw_baru
```

Koefisien `α` (*alpha*) bernilai antara `0` hingga `1` dan menentukan bobot nilai terfilter sebelumnya terhadap pembacaan baru. Semakin besar nilai `α` (mendekati `1`), sinyal keluaran semakin halus, namun memiliki tundaan fasa (*lag*) yang lebih besar sehingga lebih lambat merespons perubahan yang sesungguhnya. Filter ini sangat ringan secara komputasi dan hanya memerlukan satu parameter (`α`), namun bobotnya bersifat tetap sehingga tidak dapat beradaptasi secara dinamis saat karakteristik *noise* berubah.

<img src="../img/grafik_filter_alpha.png" alt="Gambar 2: Grafik perbandingan sinyal akselerometer mentah (noisy) vs hasil filter alpha pada beberapa nilai α berbeda, menunjukkan trade-off kehalusan vs lag" width="60%">

*Gambar 2: Grafik perbandingan sinyal akselerometer mentah (noisy) vs hasil filter alpha pada beberapa nilai α berbeda, menunjukkan trade-off kehalusan vs lag*

### C.3 Filtering Lanjut — Kalman Filter
**Kalman Filter** mengestimasi keadaan (*state*) suatu sistem dengan menggabungkan dua sumber informasi secara optimal: **prediksi berbasis estimasi sebelumnya** dan **pengukuran baru dari sensor**, dengan memberikan bobot lebih besar pada sumber yang memiliki ketidakpastian lebih kecil.

Berbeda dari filter alpha yang menggunakan faktor pembobotan tetap (`α`), Kalman filter menghitung ulang bobot optimalnya — disebut **Kalman Gain (`K`)** — pada setiap siklus pencuplikan berdasarkan dua parameter kovariansi *noise*:
- **Q (*Process Noise Covariance*):** merepresentasikan seberapa cepat nilai fisik sebenarnya diperkirakan berubah — nilai `Q` yang lebih besar membuat filter lebih responsif mengikuti perubahan cepat.
- **R (*Measurement Noise Covariance*):** merepresentasikan tingkat *noise* atau ketidakpastian sensor — nilai `R` yang lebih besar membuat filter lebih meredam fluktuasi pengukuran sensor.

Untuk sistem 1 dimensi (1D), algoritma Kalman filter bekerja melalui dua tahap pada setiap siklus — **Predict** (memperbarui estimasi ketidakpastian seiring waktu) dan **Update** (mengoreksi estimasi menggunakan data pengukuran terbaru):
```
// Predict
P = P + Q

// Update
K = P / (P + R)
X = X + K × (measurement - X)
P = (1 - K) × P
```
Di sini `X` adalah nilai estimasi terbaik saat ini, dan `P` adalah kovariansi error estimasi (semakin kecil `P`, semakin tinggi tingkat kepercayaan terhadap estimasi `X`). Karena `K` diperbarui setiap siklus, Kalman filter mampu menyeimbangkan peredaman *noise* dan kecepatan respons secara adaptif.

<img src="../img/diagram_kalman_filter.png" alt="Gambar 3: Diagram blok siklus predict-update Kalman filter, beserta grafik perbandingan hasil Kalman filter vs filter alpha pada sinyal akselerometer yang sama" width="85%">

*Gambar 3: Diagram blok siklus predict-update Kalman filter, beserta grafik perbandingan hasil Kalman filter vs filter alpha pada sinyal akselerometer yang sama*

### C.4 Sistem Kontrol Closed-Loop
Sistem kontrol **loop tertutup (*closed-loop*)** bekerja dengan membaca kondisi aktual sistem secara kontinu melalui sensor (**feedback**), membandingkannya dengan nilai target yang diinginkan (**setpoint**), lalu menghitung nilai koreksi untuk aktuator berdasarkan selisih keduanya (**error**):

```
error = setpoint - nilai_terukur
```

Dua metode kontrol *closed-loop* paling dasar adalah:
- **Kontrol On-Off (Bang-Bang Control):** Aktuator diaktifkan penuh ketika nilai aktual berada di bawah *setpoint* (`error > 0`), dan dimatikan sepenuhnya ketika nilai aktual mencapai atau melampaui *setpoint*. Meskipun sangat sederhana, metode ini menyebabkan nilai aktual berosilasi terus-menerus di sekitar *setpoint*.
- **Kontrol Proportional (P):** Besarnya sinyal kendali sebanding lurus dengan nilai *error* saat itu (`output = Kp × error`) — semakin jauh nilai aktual dari target, semakin besar sinyal yang dikirim ke aktuator. Kontrol P menghasilkan respons yang jauh lebih stabil dibanding *on-off*, namun umumnya menyisakan selisih tetap saat tunak (**steady-state error**) karena ketika *error* mengecil, nilai `Kp × error` tidak lagi cukup besar untuk mengimbangi beban/gesekan pada sistem (*plant*).

<img src="../img/diagram_closed_loop.png" alt="Gambar 4: Diagram blok sistem kontrol closed-loop (reference input → error detection → kontroler → proses → output, dengan feedback ke pembanding), beserta ilustrasi perbandingan kurva respons on-off (berosilasi) vs PID (lebih stabil mencapai setpoint)" width="85%">

*Gambar 4: Diagram blok sistem kontrol closed-loop (reference input → error detection → kontroler → proses → output, dengan feedback ke pembanding), beserta ilustrasi perbandingan kurva respons on-off (berosilasi) vs PID (lebih stabil mencapai setpoint)*

### C.5 Kontrol PID
Kontroler **PID (*Proportional–Integral–Derivative*)** menyempurnakan kontrol Proportional dengan menambahkan dua suku koreksi tambahan:
- **Integral (I):** Mengakumulasikan *error* terhadap waktu (`integralError += error × dt`). Selama masih terdapat selisih terhadap *setpoint*, suku Integral akan terus membesar hingga mampu mengeliminasi **steady-state error** yang tidak dapat diatasi oleh kontrol P saja.
- **Derivative (D):** Menghitung laju perubahan *error* (`derivativeError = (error - previousError) / dt`). Suku ini memberikan efek pengereman (*damping*) ketika nilai aktual mendekati *setpoint* dengan cepat, sehingga meredam **overshoot** dan mempercepat waktu tunak (*settling time*).

Ketiga komponen tersebut dijumlahkan menjadi satu sinyal kendali diskret pada setiap interval pencuplikan $\Delta t$:

```
output = (Kp × error) + (Ki × integralError) + (Kd × derivativeError)
```

Tiga aspek praktis yang perlu diperhatikan saat mengimplementasikan PID pada mikrokontroler:
- **Anti-windup (Integral Clamping):** Akumulasi `integralError` dapat tumbuh terlalu besar (*integral windup*) apabila aktuator mengalami saturasi atau terhambat dalam waktu lama. Oleh karena itu, nilai `integralError` wajib dibatasi (*clamped*) pada rentang tertentu.
- **Kompensasi Deadzone Aktuator (Output Minimum):** Banyak aktuator (mis. motor DC) memerlukan ambang sinyal minimum tertentu untuk mulai merespons, karena harus mengatasi gesekan/hambatan statis awal (*deadzone*). Jika keluaran PID bernilai positif kecil tetapi di bawah ambang tersebut, nilainya perlu diangkat ke ambang minimum itu (pada implementasi praktikum disebut `PWM_MIN_RUN`, lihat Percobaan 4) agar aktuator benar-benar merespons.
- **Tuning Parameter:** Penentuan kombinasi $K_p$, $K_i$, dan $K_d$ dilakukan secara bertahap dengan mengamati kurva respons terhadap perubahan *setpoint* (atau menggunakan metode formal seperti *Ziegler-Nichols* di luar cakupan modul ini).

<img src="../img/diagram_blok_pid.png" alt="Gambar 5: Diagram blok kontroler PID (jalur Proportional, Integral, Derivative dijumlahkan menjadi output), beserta grafik respons sistem sebelum dan sesudah tuning" width="85%">

*Gambar 5: Diagram blok kontroler PID (jalur Proportional, Integral, Derivative dijumlahkan menjadi output), beserta grafik respons sistem sebelum dan sesudah tuning*

---

## D. Persiapan Sebelum Praktikum

1. Pastikan PlatformIO sudah terinstal 
2. Instal ekstensi **Serial Plotter** pada VSCode — dibutuhkan untuk memvisualisasikan data pada seluruh Percobaan modul ini, karena VSCode (berbeda dari Arduino IDE) tidak memiliki Serial Plotter bawaan:
   - Buka **Extensions** pada VSCode (`Ctrl+Shift+X`), cari **"Serial Plotter"** (oleh badlogic), klik **Install**
   - Repository resmi: https://github.com/badlogic/serial-plotter
   - Setelah terinstal, buka melalui **Command Palette** (`Ctrl+Shift+P`) → ketik **"Serial Plotter: Open pane"**
   - Pada panel yang terbuka: pilih **port** serial ESP32 dan **baud rate** (115200, sesuai `Serial.begin()` pada kode), lalu klik **Start**
   - Ekstensi ini membaca format baris `>nama_variabel:nilai,nama_variabel2:nilai2` — persis format yang digunakan pada seluruh contoh kode `Serial.print()` di modul ini
   - **Penting:** port serial hanya dapat diakses satu proses dalam satu waktu — klik **Stop** pada Serial Plotter sebelum melakukan Upload program baru, agar proses upload tidak gagal karena port sedang terpakai
3. Pastikan rangkaian motor DC + driver (Modul 2), encoder quadrature (Modul 4 Percobaan 2), dan modul MPU6500 mode I2C (Modul 3) masing-masing sudah berfungsi normal — motor dan encoder berasal dari modul fisik yang sama
4. Buat project baru untuk Modul 5:
   - Name: `modul5-filtering-kontrol`
   - Board: **"Espressif ESP32 Dev Module"**
   - Framework: **Arduino**
5. Pastikan `platformio.ini` berisi:
   ```ini
   [env:esp32dev]
   platform = espressif32@6.5.0
   board = esp32dev
   framework = arduino
   monitor_speed = 115200
   ```
6. Tidak ada library eksternal tambahan yang dibutuhkan — seluruh fitur (interrupt, LEDC PWM) sudah tersedia dalam Arduino-ESP32 core, tidak perlu menambahkan baris `lib_deps` apa pun pada `platformio.ini`
7. **Alur kerja tiap Percobaan:** seluruh Percobaan pada modul ini (1–4) menggunakan **satu project PlatformIO yang sama** dari langkah 4–5 di atas. Setiap kode program pada modul ini bersifat **lengkap dan berdiri sendiri (self-contained)** — untuk berpindah ke Percobaan berikutnya, cukup **hapus seluruh isi** `src/main.cpp` dan **ganti dengan kode program Percobaan yang bersangkutan**, lalu **Build & Upload** ulang. Tidak perlu menggabungkan potongan kode dari beberapa Percobaan secara manual.

---

## E. Kegiatan Praktikum

### PERCOBAAN 1 — Filtering Low-Pass Alpha pada MPU6500 (Akselerometer)

**Tujuan:**
Mahasiswa mampu mengidentifikasi noise pada sinyal sensor mentah dan menerapkan low-pass filter alpha untuk menghaluskannya, sebagai pengantar konsep filtering sebelum diterapkan dengan Kalman filter pada sinyal yang sama di Percobaan 2.

**Skema Rangkaian:**

| Komponen | Pin ESP32 | Keterangan |
|---|---|---|
| MPU6500 — SDA  | GPIO 21 | Mode I2C |
| MPU6500 — SCL  | GPIO 22 | Mode I2C |
| MPU6500 — AD0  | GND | Mengunci alamat I2C pada `0x68` |
| MPU6500 — CS/NCS | 3.3V (ditarik tetap) | Wajib, agar modul beroperasi dalam mode I2C |
| MPU6500 — VCC / GND | 3.3V / GND | — |

<img src="../img/wiring_mpu6500_i2c.svg" alt="Gambar 6: Wiring MPU6500 mode I2C ke ESP32" width="60%">

*Gambar 6: Wiring MPU6500 mode I2C ke ESP32*

**`platformio.ini`:**
```ini
[env:esp32dev]
platform = espressif32@6.5.0
board = esp32dev
framework = arduino
monitor_speed = 115200
```

**Langkah Kerja:**
1. Pasang MPU6500 sesuai skema (mode I2C, pin CS ditarik ke 3.3V)
2. Tulis dan upload kode lengkap di bawah, lalu buka **Serial Plotter** untuk mengamati kurva `Accel_Mentah` dan `Accel_Alpha` secara bersamaan
3. Goyangkan sensor perlahan. Amati perbedaan antara garis `Accel_Mentah` dan garis `Accel_Alpha` yang sudah dihaluskan oleh filter
4. Ubah nilai `FILTER_ALPHA` menjadi `0.3`, lalu `0.7`, lalu `0.9`. Klik Build dan Upload ulang untuk tiap nilai (jangan lupa klik **Stop** pada Serial Plotter sebelum Upload). Analisis untung ruginya: makin besar α makin halus sinyalnya, tetapi makin lambat mengikuti perubahan (*lag*)

**Kode Program (MPU6500 + Low-Pass Filter Alpha):**
```cpp
#include <Arduino.h>
#include <Wire.h>

#define MPU6500_ADDR 0x68
#define PWR_MGMT_1   0x6B
#define ACCEL_XOUT_H 0x3B

#define FILTER_ALPHA 0.7 // sesuaikan: makin besar = makin halus, makin lambat merespons

float rawAccel = 0.0;
float filteredAccel = 0.0;

void writeRegister(uint8_t reg, uint8_t value)
{
    Wire.beginTransmission(MPU6500_ADDR);
    Wire.write(reg);
    Wire.write(value);
    Wire.endTransmission();
}

int16_t read16(uint8_t reg)
{
    Wire.beginTransmission(MPU6500_ADDR);
    Wire.write(reg);
    Wire.endTransmission(false); // repeated start, bus tetap dikuasai

    Wire.requestFrom(MPU6500_ADDR, 2);

    uint8_t high = Wire.read();
    uint8_t low  = Wire.read();

    return (high << 8) | low;
}

void setup()
{
    Serial.begin(115200);
    Wire.begin(21, 22); // SDA, SCL

    writeRegister(PWR_MGMT_1, 0x00); // bangunkan dari sleep mode
    delay(100);
}

void loop()
{
    int16_t az = read16(ACCEL_XOUT_H + 4); // sumbu Z

    // Sensitivitas default +-2g -> 16384 LSB/g
    rawAccel = az / 16384.0;

    // Low-pass filter alpha
    filteredAccel = FILTER_ALPHA * filteredAccel + (1.0 - FILTER_ALPHA) * rawAccel;

    Serial.print(">");
    Serial.print("Accel_Mentah:");
    Serial.print(rawAccel, 3);
    Serial.print(",Accel_Alpha:");
    Serial.print(filteredAccel, 3);
    Serial.println();

    delay(50);
}
```

**Penjelasan Kode:**
| Bagian | Penjelasan |
|---|---|
| `writeRegister()` / `read16()` | Fungsi baca/tulis register MPU6500 via I2C |
| `az / 16384.0` | Konversi nilai mentah 16-bit ke satuan g, sesuai sensitivitas default ±2g |
| `filteredAccel = FILTER_ALPHA * filteredAccel + (1.0 - FILTER_ALPHA) * rawAccel` | Implementasi rumus low-pass filter alpha pada Dasar Teori C.2, filter yang sama dipakai lagi di Percobaan 2 sebagai acuan |
| `delay(50)` | Sampling cukup cepat karena sinyal akselerometer dapat berubah dengan cepat |

---

### PERCOBAAN 2 — Filtering Kalman pada MPU6500 (Akselerometer)

**Tujuan:**
Mahasiswa mengenal Kalman filter 1D sebagai metode filtering yang lebih lanjut dibanding filter alpha. Pada filter alpha, bobot `α` ditentukan manual dan tetap, sedangkan pada Kalman filter bobotnya (*Kalman Gain*) dihitung sendiri oleh algoritma berdasarkan parameter *noise* Q dan R.


<img src="../img/plot_filter_kalman_contoh.png" alt="Gambar 7: Contoh tampilan Serial Plotter dengan tiga garis (Accel_Mentah, Accel_Alpha, Accel_Kalman) pada kondisi sinyal yang sama, untuk perbandingan visual" width="40%">

*Gambar 7: Contoh tampilan Serial Plotter dengan tiga garis (Accel_Mentah, Accel_Alpha, Accel_Kalman) pada kondisi sinyal yang sama, untuk perbandingan visual*

**Skema Rangkaian:**

Sama persis dengan Percobaan 1 (lihat tabel dan Gambar 6 di atas).

**`platformio.ini`:**
```ini
[env:esp32dev]
platform = espressif32@6.5.0
board = esp32dev
framework = arduino
monitor_speed = 115200
```

**Langkah Kerja:**
1. Rangkai sesuai skema percobaan 1 dan Upload kode di bawah. 
2. Perhatikan bagian kelas `KalmanFilter` pada kode, terutama tahap Predict dan Update
3. Buka Serial Plotter, lalu goyangkan sensor seperti pada Percobaan 1
4. Coba nilai awal Q dan R (0.001 dan 0.05), lalu ubah menjadi Q=0.1 dan R=1.0. Lihat perubahan bentuk garis `Accel_Kalman`
5. Analisis pengaruh nilai Q dan R terhadap kehalusan dan kecepatan respons garis `Accel_Kalman`

**Kode Program (MPU6500 + Filter Alpha + Kalman Filter — Program Lengkap):**
```cpp
#include <Arduino.h>
#include <Wire.h>

#define MPU6500_ADDR 0x68
#define PWR_MGMT_1   0x6B
#define ACCEL_XOUT_H 0x3B

#define FILTER_ALPHA 0.7 // filter alpha, sebagai acuan

float rawAccel = 0.0;
float filteredAccel = 0.0; // hasil filter alpha

class KalmanFilter
{
private:
    float Q = 0.001; // process noise - seberapa besar nilai sebenarnya diperkirakan berubah
    float R = 0.05;  // measurement noise - seberapa "berisik" hasil pengukuran sensor
    float X = 0;     // estimasi nilai saat ini
    float P = 1;     // estimasi ketidakpastian (error covariance)
    float K = 0;     // Kalman gain

public:
    float update(float measurement)
    {
        // Predict
        P += Q;

        // Update
        K = P / (P + R);
        X = X + K * (measurement - X);
        P = (1 - K) * P;

        return X;
    }
};

KalmanFilter accelKalman;
float kalmanAccel = 0.0; // hasil Kalman filter

void writeRegister(uint8_t reg, uint8_t value)
{
    Wire.beginTransmission(MPU6500_ADDR);
    Wire.write(reg);
    Wire.write(value);
    Wire.endTransmission();
}

int16_t read16(uint8_t reg)
{
    Wire.beginTransmission(MPU6500_ADDR);
    Wire.write(reg);
    Wire.endTransmission(false); // repeated start, bus tetap dikuasai

    Wire.requestFrom(MPU6500_ADDR, 2);

    uint8_t high = Wire.read();
    uint8_t low  = Wire.read();

    return (high << 8) | low;
}

void setup()
{
    Serial.begin(115200);
    Wire.begin(21, 22); // SDA, SCL

    writeRegister(PWR_MGMT_1, 0x00); // bangunkan dari sleep mode
    delay(100);
}

void loop()
{
    int16_t az = read16(ACCEL_XOUT_H + 4); // sumbu Z

    // Sensitivitas default +-2g -> 16384 LSB/g
    rawAccel = az / 16384.0;

    // Filtering alpha (acuan)
    filteredAccel = FILTER_ALPHA * filteredAccel + (1.0 - FILTER_ALPHA) * rawAccel;

    // Filtering Kalman
    kalmanAccel = accelKalman.update(rawAccel);

    Serial.print(">");
    Serial.print("Accel_Mentah:");
    Serial.print(rawAccel, 3);
    Serial.print(",Accel_Alpha:");
    Serial.print(filteredAccel, 3);
    Serial.print(",Accel_Kalman:");
    Serial.print(kalmanAccel, 3);
    Serial.println();

    delay(50);
}
```

**Penjelasan Kode:**
| Bagian | Penjelasan |
|---|---|
| `P += Q` (tahap Predict) | Menaikkan ketidakpastian estimasi seiring waktu, sebelum ada pengukuran baru yang menguranginya kembali |
| `K = P / (P + R)` | Kalman gain — rasio ketidakpastian model terhadap total ketidakpastian (model + pengukuran); menentukan seberapa besar pengukuran baru "dipercaya" |
| `X = X + K * (measurement - X)` (tahap Update) | Estimasi diperbarui sebagian menuju nilai pengukuran baru, sebesar proporsi `K` |
| `P = (1 - K) * P` | Ketidakpastian berkurang setelah menggabungkan informasi dari pengukuran baru |
| Nilai `Q` dan `R` sebagai parameter tuning | Berbeda dari filter alpha yang hanya punya 1 parameter, Kalman filter punya 2 parameter yang saling memengaruhi — lebih fleksibel namun juga lebih kompleks untuk di-tuning |

---

### PERCOBAAN 3 — Kontrol Closed-Loop: On-Off vs Proportional (P) Berdasarkan Pulse Encoder

**Tujuan:**
Mahasiswa mampu mengimplementasikan dan membandingkan kontrol on-off dengan kontrol Proportional (P) untuk mengatur kecepatan motor DC menuju target laju pulse encoder (pulse/detik), tanpa konversi ke RPM.

<img src="../img/wiring_motor_encoder_gabungan.svg" alt="Gambar 8: Wiring diagram gabungan encoder + driver motor (L298N) + ESP32 dalam satu rangkaian, digunakan pada Percobaan 3 dan 4" width="65%">

*Gambar 8: Wiring diagram gabungan encoder + driver motor (L298N) + ESP32 dalam satu rangkaian, digunakan pada Percobaan 3 dan 4*

<img src="../img/plot_onoff_contoh.png" alt="Gambar 9a: Contoh grafik Serial Plotter mode on-off dengan target 300 pulse/detik, nilai pulse/detik berosilasi di sekitar target" width="70%">

<img src="../img/plot_p_contoh.png" alt="Gambar 9b: Contoh grafik Serial Plotter mode Proportional dengan target 500 pulse/detik, lebih stabil namun menyisakan selisih di bawah target" width="70%">

*Gambar 9: Contoh grafik Serial Plotter (a) mode on-off, target 300 pulse/detik, berosilasi di sekitar target dan (b) mode Proportional, target 500 pulse/detik, lebih stabil namun menyisakan selisih di bawah target (steady-state error)*

**Skema Rangkaian:**

| Komponen | Pin ESP32 / Tujuan | Keterangan |
|---|---|---|
| Encoder — Channel A (C1, kabel Kuning) | GPIO 32 | `INPUT_PULLUP`, dipasang ke interrupt (trigger `RISING`) |
| Encoder — Channel B (C2, kabel Hijau) | GPIO 33 | `INPUT_PULLUP`, dibaca di dalam ISR |
| Encoder — VCC (kabel Biru) | 3.3V–5V | Suplai daya sensor encoder |
| Encoder — GND (kabel Hitam) | GND ESP32 | — |
| Driver motor L298N — ENA | GPIO 25 | Sinyal PWM kecepatan (lepas jumper ENA pada L298N) |
| Driver motor L298N — IN1 | GPIO 26 | Arah putar motor |
| Driver motor L298N — IN2 | GPIO 27 | Arah putar motor |
| Driver motor L298N — +12V | (+) Catu daya eksternal 12V | **Jangan** ambil daya motor dari 5V USB langsung |
| Driver motor L298N — GND | (−) Catu daya 12V **dan** GND ESP32 | Wajib disatukan (*common ground*) |
| Motor DC — M1 (kabel Merah, +) | Driver OUT1 | Menukar M1/M2 membalik arah putar default motor |
| Motor DC — M2 (kabel Putih, −) | Driver OUT2 | — |
| Tombol Start (target 500) | GPIO 14 | Satu kaki ke GPIO 14, kaki lain ke GND (`INPUT_PULLUP`) |
| Tombol Stop (target 0) | GPIO 12 | Satu kaki ke GPIO 12, kaki lain ke GND (`INPUT_PULLUP`) |

**`platformio.ini`:**
```ini
[env:esp32dev]
platform = espressif32@6.5.0
board = esp32dev
framework = arduino
monitor_speed = 115200
```

**Langkah Kerja:**
1. Pasang motor DC, driver, encoder, dan dua tombol. Pakai catu daya terpisah untuk motor dirver.
2. Upload kode dan Buka ``Serial Plotter``.
3. Coba mode **on-off** dulu. Caranya adalah dengan membuat variabel `useProportional` menjadi `false`.
4. Buka **Serial Plotter**, kemudian tekan tombol start (GPIO 14) untuk mengubah **target setpoint** menjadi 500 pulse/detik. Tekan tombol stop (GPIO 12) untuk mengembalikan target ke 0 dan menghentikan motor. Saat setpoint naik, motor berusaha **mengejar** setpoint tersebut, kalian bisa melihat respons motor lewat sensor encodernya. Nilai encoder akan mendekati nilai **target setpoint**.
    - Pastikan grafik encoder di serial plotter searah dengan target setpoint (jangan sampai grafik encoder malah turun ke minus). Jika grafik tidak searah, tukar kabel daya motor pada driver (kabel putih dan merah ditukar)
5. Di Serial Plotter, nilai pulse/detik akan naik turun terus di sekitar target dan motor bergetar. Ini **normal** untuk mode on-off **(bandingkan dengan Gambar 9)**
6. Ganti ke mode **Proportional** (`useProportional = true` dan `Kp = 1.5`). Nilai pulse/detik menjadi lebih stabil, tetapi berhenti sedikit di bawah target (disebut *steady-state error*). Ini juga normal untuk kontrol P (Proportional).
7. Ambil screenshot Serial Plotter untuk kedua mode dan bandingkan grafiknya

**Kode Program (Encoder + Filter + Kontrol On-Off/Proportional — Program Lengkap):**
```cpp
#include <Arduino.h>

// =================================================================
// =================================================================
// =================================================================
// =================================================================
// =================================================================
bool useProportional = false; // ganti false untuk menguji mode on-off
// =================================================================
// =================================================================
// =================================================================
// =================================================================
// =================================================================


// ==================== ENCODER ====================
#define ENCODER_A_PIN 32
#define ENCODER_B_PIN 33

volatile int32_t encoderCount = 0;
portMUX_TYPE encoderMux = portMUX_INITIALIZER_UNLOCKED;

int32_t previousCount = 0;
unsigned long previousMillis = 0;
const unsigned long SAMPLE_INTERVAL_MS = 100;

float rawPulseRate = 0.0;
float filteredPulseRate = 0.0;
#define FILTER_ALPHA 0.7 // filter alpha

// ==================== DRIVER MOTOR (Modul 2) ====================
#define ENA 25
#define IN1 26
#define IN2 27

const int pwmChannel = 0;
const int pwmFreq = 1000;
const int pwmResolution = 8; // 0-255

// ==================== TOMBOL TARGET ====================
#define BUTTON_START_PIN 14
#define BUTTON_STOP_PIN 12


const float TARGET_START = 500.0; // pulse/detik saat tombol start ditekan
const unsigned long DEBOUNCE_MS = 40;

struct Button
{
    uint8_t pin;
    bool lastRawState;
    bool stableState;
    unsigned long lastChangeTime;
};

Button buttonStart = {BUTTON_START_PIN, HIGH, HIGH, 0};
Button buttonStop = {BUTTON_STOP_PIN, HIGH, HIGH, 0};

// ==================== KONTROL ====================
float targetPulseRate = 0.0; // satuan: pulse/detik, diatur lewat tombol
const float Kp = 1.5; // untuk mode Proportional, sesuaikan hasil pengamatan


bool buttonPressed(Button &button)
{
    bool rawState = digitalRead(button.pin);

    if (rawState != button.lastRawState)
    {
        button.lastRawState = rawState;
        button.lastChangeTime = millis();
    }

    if (millis() - button.lastChangeTime >= DEBOUNCE_MS && rawState != button.stableState)
    {
        button.stableState = rawState;
        if (button.stableState == LOW)
        {
            return true;
        }
    }
    return false;
}

void IRAM_ATTR encoderA_ISR()
{
    bool channelB = digitalRead(ENCODER_B_PIN);

    portENTER_CRITICAL_ISR(&encoderMux);
    if (channelB == HIGH)
    {
        encoderCount++;
    }
    else
    {
        encoderCount--;
    }
    portEXIT_CRITICAL_ISR(&encoderMux);
}

void applyControl(float pulseRateInput)
{
    float error = targetPulseRate - pulseRateInput;
    int pwmOutput = 0;

    if (useProportional)
    {
        // Kontrol Proportional
        pwmOutput = (int)(Kp * error);
    }
    else
    {
        // Kontrol On-Off
        pwmOutput = (error > 0) ? 255 : 0;
    }

    pwmOutput = constrain(pwmOutput, 0, 255);
    ledcWrite(pwmChannel, pwmOutput);

    Serial.print(">");
    Serial.print("Target:");
    Serial.print(targetPulseRate, 2);
    Serial.print(",PulseRate:");
    Serial.print(pulseRateInput, 2);
    Serial.print(",PWM:");
    Serial.print(pwmOutput);
    Serial.println();
}

void setup()
{
    Serial.begin(115200);

    pinMode(ENCODER_A_PIN, INPUT_PULLUP);
    pinMode(ENCODER_B_PIN, INPUT_PULLUP);
    attachInterrupt(digitalPinToInterrupt(ENCODER_A_PIN), encoderA_ISR, RISING);

    pinMode(BUTTON_START_PIN, INPUT_PULLUP);
    pinMode(BUTTON_STOP_PIN, INPUT_PULLUP);

    pinMode(IN1, OUTPUT);
    pinMode(IN2, OUTPUT);
    ledcSetup(pwmChannel, pwmFreq, pwmResolution);
    ledcAttachPin(ENA, pwmChannel);

    digitalWrite(IN1, HIGH);
    digitalWrite(IN2, LOW);
}

void loop()
{
    if (buttonPressed(buttonStart))
    {
        targetPulseRate = TARGET_START;
    }

    if (buttonPressed(buttonStop))
    {
        targetPulseRate = 0.0;
    }

    unsigned long currentMillis = millis();

    if (currentMillis - previousMillis >= SAMPLE_INTERVAL_MS)
    {
        float deltaTime = (currentMillis - previousMillis) / 1000.0;
        previousMillis = currentMillis;

        int32_t currentCount;
        portENTER_CRITICAL(&encoderMux);
        currentCount = encoderCount;
        portEXIT_CRITICAL(&encoderMux);

        int32_t deltaCount;
        if (abs(currentCount - previousCount) > 600) // filter noise
        {
            deltaCount = 0;
        }
        else
        {
            deltaCount = currentCount - previousCount;
        }
        previousCount = currentCount;

        // Laju pulse langsung (pulse/detik), tanpa konversi ke RPM
        rawPulseRate = fabsf(deltaCount / deltaTime);

        // Filtering alpha
        filteredPulseRate = FILTER_ALPHA * filteredPulseRate + (1.0f - FILTER_ALPHA) * rawPulseRate;

        // Kontrol on-off / proportional
        applyControl(filteredPulseRate);
    }
}
```

**Penjelasan Kode:**
| Bagian | Penjelasan |
|---|---|
| `rawPulseRate = deltaCount / deltaTime` | Laju pulse encoder langsung dalam pulse/detik — **tidak** dikonversi ke RPM, sesuai Dasar Teori C.1 |
| `useProportional` | Flag sederhana untuk beralih antara mode on-off dan Proportional tanpa mengubah struktur program |
| `buttonPressed()` dan `TARGET_START` | Tombol start langsung mengubah target menjadi 500 pulse/detik, tombol stop mengembalikan target ke 0. Debounce sama seperti Modul 1 |
| `pwmOutput = (error > 0) ? 255 : 0` | Kontrol on-off — hanya dua kemungkinan output, penuh atau mati sama sekali |
| `pwmOutput = (int)(Kp * error)` | Kontrol Proportional — output berskala langsung dengan besar error (dalam satuan pulse/detik) |
| `constrain(pwmOutput, 0, 255)` | Membatasi output PWM agar tetap berada pada rentang valid 8-bit, mencegah nilai negatif atau melebihi batas maksimum |

---

### PERCOBAAN 4 — Kontrol PID Lengkap & Tuning Berdasarkan Pulse Encoder

**Tujuan:**
Mahasiswa mampu mengimplementasikan kontrol PID lengkap untuk mengatur kecepatan motor DC menuju target laju pulse encoder (pulse/detik) yang dapat diubah secara interaktif, serta melakukan tuning parameter Kp, Ki, dan Kd.

<!-- <img src="../img/wiring_pid_lengkap.png" alt="Gambar 10: Wiring diagram sistem lengkap Percobaan 4 — encoder + driver motor + 2 tombol target, seluruhnya terhubung ke satu ESP32" width="60%">

*Gambar 10: Wiring diagram sistem lengkap Percobaan 4 — encoder + driver motor + 2 tombol target, seluruhnya terhubung ke satu ESP32* -->

<!-- <img src="../img/plot_pid_sebelum_sesudah_tuning.png" alt="Gambar 11: Contoh grafik Serial Plotter respons sistem sebelum tuning (lambat/berosilasi/overshoot besar) dibandingkan setelah tuning (cepat stabil, overshoot terkendali), dalam satuan pulse/detik" width="40%">

*Gambar 11: Contoh grafik Serial Plotter respons sistem sebelum tuning (lambat/berosilasi/overshoot besar) dibandingkan setelah tuning (cepat stabil, overshoot terkendali), dalam satuan pulse/detik* -->

**Skema Rangkaian:**

Sama seperti percobaan 3

| Komponen | Pin ESP32 / Tujuan | Keterangan |
|---|---|---|
| Encoder — Channel A (C1, kabel Kuning) | GPIO 32 | `INPUT_PULLUP`, dipasang ke interrupt (trigger `RISING`) |
| Encoder — Channel B (C2, kabel Hijau) | GPIO 33 | `INPUT_PULLUP`, dibaca di dalam ISR |
| Encoder — VCC (kabel Biru) | 3.3V–5V | Suplai daya sensor encoder |
| Encoder — GND (kabel Hitam) | GND ESP32 | — |
| Driver motor L298N — ENA | GPIO 25 | Sinyal PWM kecepatan (lepas jumper ENA pada L298N) |
| Driver motor L298N — IN1 | GPIO 26 | Arah putar motor |
| Driver motor L298N — IN2 | GPIO 27 | Arah putar motor |
| Driver motor L298N — +12V | (+) Catu daya eksternal 12V | **Jangan** ambil daya motor dari 5V USB langsung |
| Driver motor L298N — GND | (−) Catu daya 12V **dan** GND ESP32 | Wajib disatukan (*common ground*) |
| Motor DC — M1 (kabel Merah, +) | Driver OUT1 | Menukar M1/M2 membalik arah putar default motor |
| Motor DC — M2 (kabel Putih, −) | Driver OUT2 | — |
| Tombol Start (target 500) | GPIO 14 | Satu kaki ke GPIO 14, kaki lain ke GND (`INPUT_PULLUP`) |
| Tombol Stop (target 0) | GPIO 12 | Satu kaki ke GPIO 12, kaki lain ke GND (`INPUT_PULLUP`) |


**`platformio.ini`:**
```ini
[env:esp32dev]
platform = espressif32@6.5.0
board = esp32dev
framework = arduino
monitor_speed = 115200
```

**Langkah Kerja:**
1. Pasang encoder, driver motor, dan dua tombol sesuai skema (masih sama dengan percobaan sebelumnya).
2. Upload kode di bawah dan ``Buka serial Plotter``
3. Tekan tombol start (GPIO 14) untuk mengubah target menjadi 500 pulse/detik. Motor akan mengejar target sendiri. Tekan tombol stop (GPIO 12) untuk mengembalikan target ke 0 dan menghentikan motor.
4. Lihat pada ``Serial Plotter`` kemudian Ambil screenshot sebagai **"sebelum tuning"**.
5. Lakukan **tuning** (mencari nilai terbaik), ubah satu parameter (Kp / Ki / Kd) sampai respons dirasa bagus (lihat grafik no.3 pada gambar di bawah). Kalian bisa menggunakan contoh kombinasi nilai PID di bawah:
    - Kp = 1, Ki = 0, Kd = 0
    - Kp = 0.2, Ki = 0.8, Kd = 0
    - Kp = 8, Ki = 1, Kd = 0
    - Kp = 25, Ki = 2, Kd = 0.3
    - Kp = 2, Ki = 1, Kd = 0.02
6. Screenshot setiap grafik yang kalian dapat setiap kali tuning.
7. Jika respons dirasa bagus, ambil screenshot hasil akhir sebagai **"setelah tuning"** (bandingkan dengan Gambar 12 di bawah)
8. Bandingkan bentuk respons yang Anda dapat selama tuning dengan jenis-jenis hasil umum di Gambar 12. Analisis kira-kira kombinasi Kp, Ki, dan Kd apa yang menyebabkan tiap jenis respons.

<img src="../img/jenis_respons_pid.png" alt="Gambar 12: Jenis-jenis hasil respons kontrol PID: overdamped, underdamped, kritis/well-tuned, tidak stabil, steady-state error, dan integral windup" width="90%">

*Gambar 12: Jenis-jenis hasil respons kontrol PID: overdamped, underdamped, kritis/well-tuned, tidak stabil, steady-state error, dan integral windup*

**Kode Program (Kontrol PID Lengkap — Encoder, Filter, PID, Tombol Target):**
```cpp
#include <Arduino.h>

// ==================== ENCODER ====================
constexpr uint8_t ENCODER_A_PIN = 32;
constexpr uint8_t ENCODER_B_PIN = 33;

volatile int32_t encoderCount = 0;
portMUX_TYPE encoderMux = portMUX_INITIALIZER_UNLOCKED;

int32_t previousCount = 0;
uint32_t previousSampleTime = 0;
constexpr uint32_t SAMPLE_INTERVAL_MS = 100;

// ==================== DRIVER MOTOR (L298N) ====================
constexpr uint8_t ENA_PIN = 25;
constexpr uint8_t IN1_PIN = 26;
constexpr uint8_t IN2_PIN = 27;

constexpr int PWM_CHANNEL = 0;
constexpr uint32_t PWM_FREQUENCY = 1000;
constexpr uint8_t PWM_RESOLUTION = 8;

constexpr int PWM_MIN = 0;
constexpr int PWM_MIN_RUN = 55; // PWM minimum agar motor benar-benar berputar
constexpr int PWM_MAX = 255;

// ==================== TOMBOL TARGET ====================
constexpr uint8_t BUTTON_START_PIN = 14;
constexpr uint8_t BUTTON_STOP_PIN = 12;
constexpr float TARGET_START = 500.0f; // pulse/detik saat tombol start ditekan
constexpr uint32_t DEBOUNCE_MS = 40;

float targetPulseRate = 0.0f; // satuan: pulse/detik

struct Button
{
    uint8_t pin;
    bool lastRawState;
    bool stableState;
    uint32_t lastChangeTime;
};

Button buttonStart = {BUTTON_START_PIN, HIGH, HIGH, 0};
Button buttonStop = {BUTTON_STOP_PIN, HIGH, HIGH, 0};

// ==================== FILTER (ALPHA) ====================
constexpr float FILTER_ALPHA = 0.70f;

float rawPulseRate = 0.0f;
float filteredPulseRate = 0.0f;

// ==================== PID ====================
// Nilai awal untuk memulai tuning — BUKAN nilai final
float Kp = 30.2f;
float Ki = 1.5f;
float Kd = 0.01f;

constexpr float INTEGRAL_MIN = -150.0f;
constexpr float INTEGRAL_MAX = 150.0f;

float integralError = 0.0f;
float previousError = 0.0f;
int currentPWM = 0;

// ==================== INTERRUPT ENCODER ====================
void IRAM_ATTR encoderA_ISR()
{
    bool channelB = digitalRead(ENCODER_B_PIN);

    portENTER_CRITICAL_ISR(&encoderMux);
    if (channelB == HIGH)
        encoderCount++;
    else
        encoderCount--;
    portEXIT_CRITICAL_ISR(&encoderMux);
}

// ==================== PEMBACAAN TOMBOL (DEBOUNCE) ====================
bool buttonPressed(Button &button)
{
    bool rawState = digitalRead(button.pin);

    if (rawState != button.lastRawState)
    {
        button.lastRawState = rawState;
        button.lastChangeTime = millis();
    }

    if (millis() - button.lastChangeTime >= DEBOUNCE_MS && rawState != button.stableState)
    {
        button.stableState = rawState;
        if (button.stableState == LOW)
        {
            return true;
        }
    }
    return false;
}

// ==================== KONTROL MOTOR ====================
void applyMotorPWM(int pwm)
{
    pwm = constrain(pwm, PWM_MIN, PWM_MAX);
    currentPWM = pwm;

    if (pwm == 0)
    {
        digitalWrite(IN1_PIN, LOW);
        digitalWrite(IN2_PIN, LOW);
        ledcWrite(PWM_CHANNEL, 0);
        return;
    }

    digitalWrite(IN1_PIN, HIGH);
    digitalWrite(IN2_PIN, LOW);
    ledcWrite(PWM_CHANNEL, pwm);
}

void stopMotor()
{
    applyMotorPWM(0);
    integralError = 0.0f;
    previousError = 0.0f;
}

// ==================== PERHITUNGAN PID ====================
void updatePID(float deltaTime)
{
    if (targetPulseRate <= 0.0f)
    {
        stopMotor();
        return;
    }

    float error = targetPulseRate - filteredPulseRate;
    integralError += error * deltaTime;
    integralError = constrain(integralError, INTEGRAL_MIN, INTEGRAL_MAX);

    float derivativeError = (error - previousError) / deltaTime;

    float pidOutput = (Kp * error) + (Ki * integralError) + (Kd * derivativeError);

    // Jika output PID kecil tapi target belum nol, beri PWM minimum agar motor mulai bergerak
    if (pidOutput > 0.0f && pidOutput < PWM_MIN_RUN)
    {
        pidOutput = PWM_MIN_RUN;
    }

    pidOutput = constrain(pidOutput, (float)PWM_MIN, (float)PWM_MAX);
    applyMotorPWM((int)pidOutput);

    previousError = error;
}

// ==================== SETUP ====================
void setup()
{
    Serial.begin(115200);

    pinMode(ENCODER_A_PIN, INPUT_PULLUP);
    pinMode(ENCODER_B_PIN, INPUT_PULLUP);
    attachInterrupt(digitalPinToInterrupt(ENCODER_A_PIN), encoderA_ISR, RISING);

    pinMode(BUTTON_START_PIN, INPUT_PULLUP);
    pinMode(BUTTON_STOP_PIN, INPUT_PULLUP);

    pinMode(IN1_PIN, OUTPUT);
    pinMode(IN2_PIN, OUTPUT);
    ledcSetup(PWM_CHANNEL, PWM_FREQUENCY, PWM_RESOLUTION); // konfigurasi channel PWM (core 2.x)
    ledcAttachPin(ENA_PIN, PWM_CHANNEL);                   // hubungkan channel ke pin ENA

    stopMotor();
    previousSampleTime = millis();
}

// ==================== LOOP ====================
void loop()
{
    if (buttonPressed(buttonStart))
    {
        targetPulseRate = TARGET_START;
    }

    if (buttonPressed(buttonStop))
    {
        targetPulseRate = 0.0f;
        stopMotor();
    }

    uint32_t currentTime = millis();
    if (currentTime - previousSampleTime >= SAMPLE_INTERVAL_MS)
    {
        float deltaTime = (currentTime - previousSampleTime) / 1000.0f;

        int32_t currentCount;
        portENTER_CRITICAL(&encoderMux);
        currentCount = encoderCount;
        portEXIT_CRITICAL(&encoderMux);

        int32_t deltaCount;
        if (abs(currentCount - previousCount) > 600) // filter noise
        {
            deltaCount = 0;
        }
        else
        {
            deltaCount = currentCount - previousCount;
        }
        previousCount = currentCount;

        // Laju pulse langsung (pulse/detik), tanpa konversi ke RPM
        rawPulseRate = fabsf(deltaCount / deltaTime);

        // Filtering alpha (dapat diganti Kalman filter)
        filteredPulseRate = FILTER_ALPHA * filteredPulseRate + (1.0f - FILTER_ALPHA) * rawPulseRate;

        // Kontrol PID
        updatePID(deltaTime);

        // Output untuk Serial Plotter
        Serial.print(">Target:");
        Serial.print(targetPulseRate, 2);
        Serial.print(",PulseRate:");
        Serial.print(filteredPulseRate, 2);
        Serial.print(",PWM:");
        Serial.print(currentPWM);
        Serial.println();

        previousSampleTime = currentTime;
    }
}
```

**Penjelasan Kode:**
| Bagian | Penjelasan |
|---|---|
| `rawPulseRate = fabsf(deltaCount / deltaTime)` | Laju pulse encoder langsung dalam pulse/detik — **tidak** dikonversi ke RPM, sesuai Dasar Teori C.1 |
| `updatePID()` | Implementasi langsung persamaan PID diskret pada Dasar Teori C.5, termasuk integral clamping dan PWM minimum |
| `integralError = constrain(integralError, INTEGRAL_MIN, INTEGRAL_MAX)` | Mencegah *integral windup* — akumulasi error yang membesar tanpa batas saat sistem tidak dapat mengejar target dalam waktu lama |
| `PWM_MIN_RUN` | Mengatasi *deadzone* motor — output PID kecil namun bukan nol dinaikkan ke ambang minimum agar motor benar-benar mulai berputar |
| `buttonPressed()` dengan `struct Button` | Debouncing berbasis state machine (sama seperti Modul 1) untuk kedua tombol target, mencegah satu kali tekan terhitung berkali-kali |
| Alur `loop()` | Menggabungkan seluruh tahapan modul ini dalam satu siklus sampling: decoding encoder → laju pulse → filtering → kontrol PID → tampilkan hasil |

---

## F. Tugas Modul

1. Jelaskan bagaimana cara kerja quadcopter dalam menyeimbangkan body-nya!
2. Jelaskan bagaimana cara kerja motion control pada 3D printer sehingga dapat bergerak dengan cepat dan akurat!
3. Apakah sistem kontrol secara luas diterapkan pada alat-alat produksi industri? jelaskan!
4. Jika suatu sistem membutuhkan kontrol RPM untuk motor sedangkan hasil dari data encoder merupakan pulse, jelaskan bagaimana cara mengubah pulse tersebut ke RPM!
5. Jelaskan langkah-langkah untuk tuning PID kontrol.
6. Apakah ada metode kontrol yang lebih bagus dari PID? Jelaskan!

---

## G. Referensi
1. sss2022, *Closed-Loop Speed Control of a DC Motor With Encoder Using a Discrete PI Controller on Arduino*, Instructables — rujukan formula filter dan struktur kontrol PI, https://www.instructables.com/Closed-Loop-Speed-Control-of-a-DC-Motor-With-Encod/
2. Greg Welch & Gary Bishop, *An Introduction to the Kalman Filter*, University of North Carolina at Chapel Hill — referensi dasar teori Kalman filter
3. Espressif Systems, *ESP32 Arduino Core Documentation — LEDC*, https://docs.espressif.com/projects/arduino-esp32/
4. Katsuhiko Ogata, *Modern Control Engineering*, Pearson — referensi dasar teori kontrol PID
5. PlatformIO Documentation, https://docs.platformio.org/
6. badlogic, *Serial Plotter — VSCode Extension*, digunakan untuk visualisasi data Serial Plotter pada seluruh Percobaan modul ini, https://github.com/badlogic/serial-plotter
