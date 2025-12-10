# HARDWARE-JITTER-INJECTION-ATTACK
HARDWARE JITTER INJECTION ATTACK

DISUSUN OLEH:
Hapribel Arta	: 09030282327043
Khoirunisa	: 09030282327067
Ika Deanasari	: 09030282327067

Dosen Pengampu:
Nurul Afifah M.Kom

FAKULTAS ILMU KOMPUTER
PROGRAM STUDI TEKNIK KOMPUTER
UNIVERSITAS SRIWIJAYA
2025
 
A.	Pengertian Hardware Jitter Injection Attack
Hardware Jitter Injection Attack adalah serangan fisik yang dilakukan dengan cara menyuntikkan gangguan cepat, tidak stabil, dan berulang ke sebuah pin input digital pada perangkat target (misalnya Arduino Nano). Tujuan serangan ini adalah membuat sensor atau sistem kontrol salah membaca kondisi, sehingga perangkat:
•	menganggap ada hujan padahal tidak ada,
•	atau membaca perubahan palsu secara cepat (fake transitions), sehingga servo bergerak salah, alarm aktif, atau sistem masuk ke mode kacau.

B.	Cara Kerja Normal Jemuran Otomatis
Sistem jemuran otomatis menggunakan sensor hujan FC-37 untuk mendeteksi kondisi cuaca. Ketika sensor mendeteksi hujan (LOW), Arduino mengirim perintah ke motor servo untuk menarik jemuran masuk. Saat kondisi kering (HIGH), servo menggerakkan jemuran keluar. Proses ini berjalan otomatis dan berulang sehingga jemuran selalu menyesuaikan posisi sesuai kondisi lingkungan tanpa intervensi manual.
Kondisi Awal Jemuran Otomatis

Code	Penjelasa

int currentPos = 0;
bool isRetracted = false;	
•	currentPos , menyimpan posisi servo saat ini
•	isRetracted,  menandai kondisi jemuran:
•	false = keluar
•	true = masuk

Baca Sensor

int rainValue = digitalRead(rainPin);
bool isRaining = (rainValue == LOW);	•	Membaca kondisi sensor hujan
•	Menentukan status:
•	LOW →hujan
•	HIGH → kering
Logika Kontrol

bool shouldRetract = isRaining;
bool shouldExtend = !isRaining;
•	 Hujan → jemuran harus masuk
•	Kering → jemuran harus keluar

if (shouldRetract && !isRetracted) {
      Serial.print("MASUK");
  } else if (shouldExtend && isRetracted) {
      Serial.print("KELUAR");	Aksi Pakaian masuk dan Keluar

C.	Cara Kerja Serangan Jitter

Program bekerja dengan mengirim sinyal HIGH dan LOW secara bergantian setiap 1900 ms dari Arduino Penyerang ke Arduino Target. Karena waktu pergantian sinyal lebih cepat dari waktu debounce target (2000 ms), maka timer stabilisasi di Arduino Target selalu ter-reset setiap kali sinyal berubah.
1.	Target tidak pernah menerima kondisi sensor yang stabil
2.	Target menjadi bingung menentukan apakah sedang hujan atau kering
3.	Sistem otomatis pada target gagal mengambil Keputusan

Kondisi Saat Diserang

Code	Penjelasan

Konfigurasi Pin Penyerang

const int ATTACK_PIN = 3;	
•	Menetapkan Pin 3 sebagai output penyerang.
•	Pin ini dihubungkan ke Pin 2 Arduino target (sensor hujan) untuk mengirim sinyal palsu.
Interval Serangan

const unsigned long ATTACK_INTERVAL_MS = 1900;
•	Mengatur jarak waktu perubahan sinyal sebesar 1900 ms.
•	Lebih cepat dari debounce target (2000 ms) agar sensor tidak pernah stabil.

Variabel Kontrol

unsigned long lastToggleTime = 0;
bool isSendingLow = false;	
•	lastToggleTime, menyimpan waktu perubahan sinyal terakhir.
•	isSendingLow, menentukan sinyal yang dikirim:
•	true → LOW (hujan palsu)
•	false → HIGH (kering palsu)

pinMode(ATTACK_PIN, OUTPUT);
digitalWrite(ATTACK_PIN, HIGH);
•	Mengatur pin serangan sebagai output.
•	Mengirim sinyal awal HIGH (kering palsu).
•	Menampilkan status serangan di Serial Monitor.

Mekanisme Jitter Attack

if (millis() - lastToggleTime >= ATTACK_INTERVAL_MS)
•	Mengecek apakah 1900 ms telah berlalu.

isSendingLow = !isSendingLow;	Bergantian mengirim:
•	LOW → hujan palsu
•	HIGH → kering palsu

digitalWrite(ATTACK_PIN, LOW/HIGH);	•	Mengirim sinyal hujan/kering palsu ke Arduino target.
•	Membuat pembacaan sensor berubah-ubah cepat.

D.	Cara Mitigasi Serangan Jitter

Sistem menerapkan dua mekanisme utama untuk mencegah gangguan sinyal (jitter attack) pada sensor hujan:
1.	Confirmation Window (Stabilisasi 5 Detik)
Setiap perubahan sinyal sensor tidak langsung dipercaya. Sinyal baru harus stabil selama 5 detik sebelum dianggap valid. Hal ini mencegah jemuran bergerak akibat sinyal palsu atau manipulasi cepat yang dikirim penyerang.
2.	Attack Lock Detector (Deteksi Serangan Cepat)
Jika sensor berubah-ubah dua kali atau lebih dalam waktu 5 detik, sistem mengenali pola tersebut sebagai serangan jitter.
Saat serangan terdeteksi:
•	Sistem mengaktifkan mode LOCK
•	Jemuran langsung masuk untuk keamanan
•	Buzzer berbunyi pelan sebagai tanda adanya gangguan
•	Pergerakan jemuran dibekukan sampai sensor kembali stabil
3.	Keadaan Normal
•	Mode LOCK dilepas secara otomatisSinyal sensor kembali stabil 5 detik penuh
•	Tidak ada perubahan cepat lagi Jemuran kemudian kembali bekerja seperti biasa.

Kondisi Sudah Ada Mitigasi Serangan

Code	Penjelasan
Mitigasi 1 – Confirmation Window (Anti-Jitter)

unsigned long lastStableTime = 0;
bool lastRawState = HIGH;
bool filteredRainState = HIGH;
const unsigned long REQUIRED_STABLE_MS = 5000;
•	Sensor harus stabil 5 detik sebelum status hujan dianggap valid.
•	Mencegah perubahan cepat akibat noise / jitter / serangan palsu.

Mitigasi 2 – Lock Serangan

int changeCount = 0;
bool lockSerangan = false;
unsigned long attackStartTime = 0;
const unsigned long ATTACK_WINDOW = 5000;
•	Mendeteksi perubahan sensor terlalu sering dalam waktu 5 detik.
•	Jika ≥2 kali berubah → dicurigai serangan → aktifkan LOCK.
•	Saat LOCK:
•	Gerakan servo dibatasi
•	Alarm aktif

Buzzer

unsigned long lastBeepTime = 0;
bool buzzerState = false;	
Mengatur pola beep pelan sebagai tanda serangan terdeteksi.
Baca Sensor & Hitung Perubahan

int rawRain = digitalRead(rainPin);

if (rawRain != lastRawState) {
  changeCount++;
  lastRawState = rawRain;
  lastStableTime = millis();
}
•	Membaca sensor.
•	Menghitung jumlah perubahan cepat (indikasi jitter)

Deteksi Serangan (LOCK)

if (changeCount >= 2 && (millis() - attackStartTime <= ATTACK_WINDOW)) {
  lockSerangan = true;
}	Jika sensor bolak-balik dalam waktu singkat, serangan terdeteksiLOCK aktif.
Validasi Sensor Stabil

if (millis() - lastStableTime >= REQUIRED_STABLE_MS) {
  filteredRainState = lastRawState;
}	Status hujan hanya dianggap benar jika tidak berubah 5 detik.
Mode LOCK (Alarm + Proteksi)

digitalWrite(buzzerPin, HIGH/LOW);
•	Buzzer beep pelan sebagai alarm.
•	Servo dipaksa masuk (aman).
• Sistem menunggu sensor stabil untuk membuka LOCK.

