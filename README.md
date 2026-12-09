Berikut program **Sistem Absensi RFID berbasis ESP32** menggunakan komponen:

1. ESP32 sebagai mikrokontroler.
2. RFID RC522 (MFRC522) untuk membaca kartu atau tag RFID.
3. OLED 0.96 inci I2C untuk menampilkan informasi presensi.
4. RTC DS3231 untuk mendapatkan tanggal dan waktu secara akurat.
5. Micro SD Card Module untuk menyimpan data presensi.

### **1. Konsep kerja sistem**

Sistem dirancang agar satu kartu RFID dapat melakukan presensi beberapa kali dalam satu hari.

**Aturan presensi:**

- Presensi pertama pada tanggal tersebut dianggap sebagai **WAKTU KEDATANGAN**.
- Presensi kedua dan seterusnya tetap dicatat sebagai riwayat presensi.
- Presensi dengan waktu paling akhir dianggap sebagai **WAKTU KEPULANGAN**.
- Semua aktivitas presensi disimpan di SD Card.
- Data presensi dibedakan berdasarkan ID RFID dan tanggal.

Contoh hasil pencatatan:

| ID RFID  | Nama | Tanggal    | Waktu    |
| -------- | ---- | ---------- | -------- |
| A1234567 | Andi | 09-12-2026 | 07:05:12 |
| A1234567 | Andi | 09-12-2026 | 09:30:15 |
| A1234567 | Andi | 09-12-2026 | 12:15:20 |
| A1234567 | Andi | 09-12-2026 | 15:45:10 |

Hasil rekapitulasi:

- Kedatangan: 07:05:12
- Kepulangan: 15:45:10
- Total presensi: 4 kali.

### **2. Rangkaian pin ESP32**

Berikut konfigurasi pin yang digunakan. SPI digunakan bersama oleh RFID dan SD Card, tetapi masing-masing perangkat mempunyai pin CS tersendiri.

| Komponen       | Pin ESP32 |
| -------------- | --------- |
| RFID SDA / SS  | GPIO 5    |
| RFID SCK       | GPIO 18   |
| RFID MOSI      | GPIO 23   |
| RFID MISO      | GPIO 19   |
| RFID RST       | GPIO 27   |
| SD Card CS     | GPIO 4    |
| SD Card SCK    | GPIO 18   |
| SD Card MOSI   | GPIO 23   |
| SD Card MISO   | GPIO 19   |
| OLED SDA       | GPIO 21   |
| OLED SCL       | GPIO 22   |
| RTC DS3231 SDA | GPIO 21   |
| RTC DS3231 SCL | GPIO 22   |

[RFID RC522 Interfacing with ESP32 | ESP32](https://images.openai.com/static-rsc-4/RAZBTdtNr6vRwwf1GmhzF3Jo14pl6zb0snl_ahG5NiThpprLQI1WEgG1oXrGZo-T4lG1OSGoOEqbuo0evT5zvt9OaR4kidp19xiOgne8Yhe4vQ4E7d4dED7nvZJ-L1pmd8pfG68e5_OTWuph_jGRhQgf0J3f5NGjbFSX9EaSPQo?purpose=inline)

[Blog of Wei-Hsiung Huang: ESP32 - Working with SD Card](https://images.openai.com/static-rsc-4/NFfbdhBoxJJwMn3a34WSQBn6c8nBHOmbckJnxJFoabwmwOygtLoxmitbUlmNSlct3_cTRZhcR-G2T9MMUoqwyLSdL8jDkPbpp_UM6_CoB2tGWNe3uJyy-5VNrs0PvA088dwz3VTPi3Bt8_IO5_N1TX2mT2a0fThaxfz7INXbHBs?purpose=inline)

[0.96| Inch OLED Display Screen Module I2C IIC 128x64 SS - D - 1306 3.3V-5V Blue/blue Yellow/White for Arduino ESP32 ESP8266 | Daraz.com.bd](https://images.openai.com/static-rsc-4/lG83VtfH6NDWZ6Kc4gRJBL19QIRX5acNi2sI6pBzEYyz8XQ9R7IXZt3dMZyyXC33tifU-XZ93F3yaYStQecNmOX3kvAMfp5tDU97MyuX_DjXRzOmK4A5oAK_ibheRYymgmEPr9DAoH2sYWHyiyNDL8M7LSfVnQv48fflprH_caw?purpose=inline)

5

**Catatan rangkaian:**

- OLED dan DS3231 menggunakan jalur I2C yang sama.
- RFID dan SD Card menggunakan jalur SPI yang sama.
- Gunakan SD Card module yang kompatibel dengan logika 3,3 V ESP32.
- Pastikan catu daya dan level tegangan modul RFID sesuai spesifikasi.

### **3. Library Arduino IDE**

Instal library berikut melalui Library Manager:

1. `MFRC522` — Miguel Balboa.
2. `RTClib` — Adafruit.
3. `Adafruit GFX Library`.
4. `Adafruit SSD1306`.
5. `SD`, `SPI`, dan `Wire` (sudah tersedia pada ESP32 Arduino Core).

### **4. Program ESP32**

Program berikut menyimpan setiap pemindaian ke file `absensi.csv`. Program juga membaca kembali data dari SD Card untuk menghitung jumlah presensi pada tanggal yang sama, sehingga data tetap benar meskipun ESP32 dimatikan atau di-reset.

```

#include <WiFi.h>
#include <SPI.h>
#include <SD.h>
#include <Wire.h>
#include <MFRC522.h>
#include <RTClib.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

// ================= PIN ESP32 =================

#define RFID_SS     5
#define RFID_RST    27

#define SD_CS       4

#define OLED_SDA    21
#define OLED_SCL    22

#define SPI_SCK     18
#define SPI_MISO    19
#define SPI_MOSI    23

// ================= OBJEK =================

MFRC522 rfid(RFID_SS, RFID_RST);
RTC_DS3231 rtc;

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64

Adafruit_SSD1306 display(
  SCREEN_WIDTH,
  SCREEN_HEIGHT,
  &Wire,
  -1
);

// ================= FILE SD CARD =================

const char *fileAbsensi = "/absensi.csv";

bool sdReady = false;
bool rtcReady = false;

// Debounce pembacaan kartu
String lastUID = "";
unsigned long lastScan = 0;
const unsigned long scanDelay = 2000;

// ================= DATABASE RFID =================

// Ganti UID dan nama sesuai kartu RFID yang digunakan.

struct DataSiswa {
  String uid;
  String nama;
};

DataSiswa siswa[] = {
  {"A1234567", "ANDI"},
  {"B1234567", "BUDI"},
  {"C1234567", "SITI"},
  {"D1234567", "RINA"}
};

const int jumlahSiswa =
  sizeof(siswa) / sizeof(siswa[0]);

// ================= OLED =================

void tampilkan(String baris1, String baris2,
               String baris3, String baris4) {

  display.clearDisplay();
  display.setTextColor(SSD1306_WHITE);

  display.setTextSize(1);

  display.setCursor(0, 0);
  display.println(baris1);

  display.setCursor(0, 16);
  display.println(baris2);

  display.setCursor(0, 28);
  display.println(baris3);

  display.setCursor(0, 44);
  display.println(baris4);

  display.display();
}

// ================= FORMAT UID =================

String bacaUID() {

  String uid = "";

  for (byte i = 0; i < rfid.uid.size; i++) {

    if (rfid.uid.uidByte[i] < 0x10) {
      uid += "0";
    }

    uid += String(
      rfid.uid.uidByte[i],
      HEX
    );
  }

  uid.toUpperCase();

  return uid;
}

// ================= CARI NAMA =================

String cariNama(String uid) {

  for (int i = 0; i < jumlahSiswa; i++) {

    if (siswa[i].uid == uid) {
      return siswa[i].nama;
    }
  }

  return "TIDAK TERDAFTAR";
}

// ================= JUMLAH PRESENSI HARI INI =================

// Membaca file CSV untuk mengetahui
// berapa kali kartu digunakan hari ini.

int hitungPresensi(String uid, String tanggal) {

  int jumlah = 0;

  File file = SD.open(fileAbsensi, FILE_READ);

  if (!file) {
    return 0;
  }

  while (file.available()) {

    String data = file.readStringUntil('\n');
    data.trim();

    if (data.length() == 0) {
      continue;
    }

    // Format:
    // tanggal,waktu,nama,id_rfid

    int p1 = data.indexOf(',');
    int p2 = data.indexOf(',', p1 + 1);
    int p3 = data.indexOf(',', p2 + 1);

    if (p1 < 0 || p2 < 0 || p3 < 0) {
      continue;
    }

    String tanggalData = data.substring(0, p1);
    String uidData = data.substring(p3 + 1);

    if (tanggalData == tanggal && uidData == uid) {
      jumlah++;
    }
  }

  file.close();

  return jumlah;
}

// ================= SIMPAN DATA =================

bool simpanPresensi(String tanggal,
                    String waktu,
                    String nama,
                    String uid) {

  File file = SD.open(fileAbsensi, FILE_APPEND);

  if (!file) {
    Serial.println("Gagal membuka file SD Card");
    return false;
  }

  file.print(tanggal);
  file.print(",");
  file.print(waktu);
  file.print(",");
  file.print(nama);
  file.print(",");
  file.println(uid);

  file.close();

  return true;
}

// ================= SETUP =================

void setup() {

  Serial.begin(115200);

  // I2C
  Wire.begin(OLED_SDA, OLED_SCL);

  // OLED
  if (!display.begin(
        SSD1306_SWITCHCAPVCC,
        0x3C)) {

    Serial.println("OLED ERROR");

    while (1);
  }

  tampilkan(
    "SISTEM ABSENSI RFID",
    "Inisialisasi...",
    "Mohon tunggu",
    ""
  );

  // SPI
  SPI.begin(
    SPI_SCK,
    SPI_MISO,
    SPI_MOSI
  );

  // Pastikan semua CS tidak aktif
  pinMode(RFID_SS, OUTPUT);
  pinMode(SD_CS, OUTPUT);

  digitalWrite(RFID_SS, HIGH);
  digitalWrite(SD_CS, HIGH);

  // RFID
  rfid.PCD_Init();

  // SD CARD
  if (SD.begin(SD_CS, SPI)) {

    sdReady = true;

    Serial.println("SD CARD OK");

    if (!SD.exists(fileAbsensi)) {

      File file = SD.open(
        fileAbsensi,
        FILE_WRITE
      );

      if (file) {
        file.println(
          "tanggal,waktu,nama,id_rfid"
        );

        file.close();
      }
    }

  } else {

    Serial.println("SD CARD ERROR");
  }

  // RTC
  if (rtc.begin()) {

    rtcReady = true;

    Serial.println("RTC OK");

    if (rtc.lostPower()) {

      Serial.println(
        "RTC kehilangan daya!"
      );

      // Atur waktu RTC sesuai waktu komputer
      // saat proses upload program.
      rtc.adjust(DateTime(F(__DATE__), F(__TIME__)));
    }

  } else {

    Serial.println("RTC ERROR");
  }

  if (!sdReady || !rtcReady) {

    tampilkan(
      "SISTEM ERROR",
      sdReady ? "SD CARD OK" : "SD CARD ERROR",
      rtcReady ? "RTC OK" : "RTC ERROR",
      "Periksa perangkat"
    );

    return;
  }

  tampilkan(
    "ABSENSI RFID",
    "Sistem Siap",
    "Tempelkan Kartu",
    "Menunggu RFID..."
  );

  Serial.println("Sistem Absensi Siap");
}

// ================= LOOP =================

void loop() {

  if (!sdReady || !rtcReady) {
    delay(1000);
    return;
  }

  DateTime now = rtc.now();

  // Format tanggal
  char tanggalBuffer[11];

  sprintf(
    tanggalBuffer,
    "%02d-%02d-%04d",
    now.day(),
    now.month(),
    now.year()
  );

  // Format waktu
  char waktuBuffer[9];

  sprintf(
    waktuBuffer,
    "%02d:%02d:%02d",
    now.hour(),
    now.minute(),
    now.second()
  );

  String tanggal = String(tanggalBuffer);
  String waktu = String(waktuBuffer);

  // Tampilan waktu berjalan
  static unsigned long updateOLED = 0;

  if (millis() - updateOLED >= 1000) {

    updateOLED = millis();

    tampilkan(
      "SISTEM ABSENSI",
      tanggal,
      waktu,
      "Tempelkan RFID"
    );
  }

  // Periksa kartu RFID
  if (!rfid.PICC_IsNewCardPresent()) {
    return;
  }

  if (!rfid.PICC_ReadCardSerial()) {
    return;
  }

  String uid = bacaUID();

  // Debounce kartu
  if (uid == lastUID &&
      millis() - lastScan < scanDelay) {

    rfid.PICC_HaltA();
    rfid.PCD_StopCrypto1();

    return;
  }

  lastUID = uid;
  lastScan = millis();

  Serial.println("==================");
  Serial.println("UID : " + uid);

  // Cari nama
  String nama = cariNama(uid);

  if (nama == "TIDAK TERDAFTAR") {

    tampilkan(
      "KARTU TIDAK DIKENAL",
      "UID:",
      uid,
      "Hubungi Admin"
    );

    Serial.println("RFID tidak terdaftar");

  } else {

    // Hitung jumlah presensi sebelumnya
    int jumlah = hitungPresensi(
      uid,
      tanggal
    );

    String status;

    if (jumlah == 0) {

      status = "KEDATANGAN";

    } else {

      status = "PRESENSI KE-" +
               String(jumlah + 1);
    }

    // Simpan data ke SD Card
    bool berhasil = simpanPresensi(
      tanggal,
      waktu,
      nama,
      uid
    );

    if (berhasil) {

      tampilkan(
        "PRESENSI BERHASIL",
        nama,
        status,
        waktu
      );

      Serial.println("Nama : " + nama);
      Serial.println("Tanggal : " + tanggal);
      Serial.println("Waktu : " + waktu);
      Serial.println("Status : " + status);

    } else {

      tampilkan(
        "GAGAL MENYIMPAN",
        nama,
        "Periksa SD Card",
        ""
      );
    }
  }

  rfid.PICC_HaltA();
  rfid.PCD_StopCrypto1();

  delay(2000);
}

```

### **5. Format penyimpanan SD Card**

Program menghasilkan dua file:

**A.&#x20;**`absensi.csv`**&#x20;— Riwayat semua presensi**

Contoh isi file

```
tanggal,waktu,nama,id_rfid
09-12-2026,07:05:12,ANDI,A1234567
09-12-2026,09:30:15,ANDI,A1234567
09-12-2026,12:15:20,ANDI,A1234567
09-12-2026,15:45:10,ANDI,A1234567
```

**B.&#x20;**`rekap.csv`**&#x20;— Rekap kedatangan dan kepulangan**

Agar waktu kepulangan selalu mengikuti presensi paling akhir, tambahkan fungsi berikut ke program.

```
struct Rekap {
  String tanggal;
  String nama;
  String uid;
  String datang;
  String pulang;
  int jumlah;
};

void buatRekap() {

  Rekap data[100];
  int total = 0;

  File file = SD.open(fileAbsensi, FILE_READ);

  if (!file) return;

  while (file.available()) {

    String baris = file.readStringUntil('\n');
    baris.trim();

    int p1 = baris.indexOf(',');
    int p2 = baris.indexOf(',', p1 + 1);
    int p3 = baris.indexOf(',', p2 + 1);

    if (p1 < 0 || p2 < 0 || p3 < 0) continue;

    String tgl = baris.substring(0, p1);
    String jam = baris.substring(p1 + 1, p2);
    String nama = baris.substring(p2 + 1, p3);
    String uid = baris.substring(p3 + 1);

    if (tgl == "tanggal") continue;

    int index = -1;

    for (int i = 0; i < total; i++) {
      if (data[i].tanggal == tgl &&
          data[i].uid == uid) {
        index = i;
        break;
      }
    }

    if (index == -1 && total < 100) {

      index = total++;

      data[index].tanggal = tgl;
      data[index].nama = nama;
      data[index].uid = uid;
      data[index].datang = jam;
      data[index].pulang = jam;
      data[index].jumlah = 1;

    } else if (index >= 0) {

      if (jam < data[index].datang) {
        data[index].datang = jam;
      }

      if (jam > data[index].pulang) {
        data[index].pulang = jam;
      }

      data[index].jumlah++;
    }
  }

  file.close();

  SD.remove("/rekap.csv");

  File rekap = SD.open("/rekap.csv", FILE_WRITE);

  if (!rekap) return;

  rekap.println(
    "tanggal,nama,id_rfid,kedatangan,kepulangan,jumlah_presensi"
  );

  for (int i = 0; i < total; i++) {

    rekap.print(data[i].tanggal);
    rekap.print(",");
    rekap.print(data[i].nama);
    rekap.print(",");
    rekap.print(data[i].uid);
    rekap.print(",");
    rekap.print(data[i].datang);
    rekap.print(",");
    rekap.print(data[i].pulang);
    rekap.print(",");
    rekap.println(data[i].jumlah);
  }

  rekap.close();
}
```

Kemudian tambahkan pemanggilan fungsi berikut setelah proses penyimpanan berhasil:

```
if (berhasil) {

  buatRekap();

  tampilkan(
    "PRESENSI BERHASIL",
    nama,
    status,
    waktu
  );
}
```

Dengan demikian, setiap kali kartu ditempelkan:

- `absensi.csv` menyimpan seluruh riwayat pemindaian.
- `rekap.csv` memperbarui waktu kedatangan dan kepulangan.
- Waktu kedatangan adalah waktu paling awal.
- Waktu kepulangan adalah waktu paling akhir.
- Jumlah presensi dihitung otomatis.

### **6. Contoh hasil rekapitulasi**

**REKAP ABSENSI SISWA**

Tanggal: 09 Desember 2026

**ANDI**

Kedatangan

# **07:05:12**

Kepulangan

# **15:45:10**

Total presensi

**4 kali**

**Catatan pengembangan:** Fungsi rekap di atas menampung maksimal 100 kombinasi tanggal dan ID RFID dalam satu kali proses pembuatan rekap. Untuk penggunaan sekolah dengan jumlah siswa besar dan penyimpanan jangka panjang, kapasitas tersebut sebaiknya ditingkatkan atau rekap dibuat secara bertahap.

Satu hal penting: program ini menggunakan daftar UID dan nama siswa yang dimasukkan secara manual pada bagian database RFID. Jadi, setiap kartu harus didaftarkan terlebih dahulu.

Dengan rancangan ini, sistem sudah dapat digunakan sebagai dasar **mesin absensi siswa SMK berbasis ESP32, RFID, RTC, OLED, dan SD Card**.
