mkdir -p dis-unite
cat << 'EOF' > dis-unite/fonksiyon-modlari.md
# LG Multi V 5 — Tüm Fonksiyon Modları (Fd / Fn / SE / Id)

| Kod | Fonksiyon | Kapsam / Seçenekler | Sahadaki Kritik Kullanım Notu |
| :--- | :--- | :--- | :--- |
| **Fd 1 / Fd 2** | Otomatik Gaz Şarjı (Soğutma / Isıtma) | FDD | Servis amaçlı; soğutma ODU 0–43°C / ısıtma -10–24°C |
| **Fd 3 / Fd 4** | Otomatik Gaz Miktarı Kontrolü | FDD | Soğutma / ısıtma çevriminde doluluk analizi |
| **Fd 7** | Otomatik ITR | FDD | İlk devreye almada zorunlu; IDU/ODU EEV ve gaz sapması |
| **Fd 8 / Fd 9** | Tüm IDU Çalıştırma (1 Saat) | FDD | Termo-off engelleyip drenaj veya ısıtma/EEV kontrolü için |
| **Fn 1** | Cool & Heat Selector | Heat Pump, `oFF, op1–op2` | Sezon geçişi mod kilidi (max 300 m, 1.25 mm kablo) |
| **Fn 2** | Yüksek Statik Basınç Telafisi | `oFF, op1–op7` | Dış ünite atışına kanal bağlandığında RPM artırımı (UXA 880→950, UXB 1000→1100) |
| **Fn 3** | Gece Düşük Ses | `oFF, op1–op12` | Soğutmada pik yük sonrası kademeli fan RPM kısma |
| **Fn 4** | Komple Defrost | `on, oFF` | Kısmi defrost yerine tüm üniteleri tek seferde buz çözmeye alma |
| **Fn 5** | ODU Adresleme | `0–254` | Merkezi kontrol bağlıysa dış ünite adresi |
| **Fn 6** | Kar Temizleme & Hızlı Defrost | `oFF, op1–op3` | Kapalıyken kar engeli ve erken buzlanma tespiti |
| **Fn 7** | IDU Hava Debisi Ayarı | `on, oFF` | >%130 kapasite aşımı/yetersiz ısıtmada geçici düşük debi modu |
| **Fn 8** | Hedef Basınç Ayarı | `oFF, op1–op6` | Uzun borulama/aşırı kapasitede LP/HP hedef kaydırma |
| **Fn 9** | Low Ambient Kit | `on, oFF` | Soğutma alt limitini -15°C'den -25°C'ye çekme |
| **Fn 10** | High Efficiency Mode | `on, oFF` | Aşırı sıcak soğutmada hedef LP düşürerek kapasite desteği |
| **Fn 11** | Auto Dust Removal | `oFF, op1–op5` | Kuru/tozlu sahada fanı ters çevirerek serpantin temizliği |
| **Fn 12** | Kompresör Max Hz Limiti | `oFF, op1–op9` | 83–143 Hz arası sınır |
| **Fn 13** | ODU Fan Max RPM Limiti | `oFF, op1–op7` | Gürültü şikayetinde üst devir sınırı |
| **Fn 14** | Smart Load Control | `oFF, op1–op3` | Smooth / Normal / Peak çıkış eğrisi |
| **Fn 16** | Nem Referansı | `on, oFF` | Nem sensörü ile SLC ve buzlanma geciktirme mantığı |
| **Fn 19** | IDU Terminalinde Merkezi Kontrol | `on, oFF` | AC-EZ bağlantısı için |
| **Fn 20** | Kompresör Giriş Akımı Limiti | `oFF, op1–op10` | MFA'yı %95'ten %50'ye kademeli sınırlama |
| **Fn 21** | Smart Plug | `SPL0, SPL1, Pd10, Pd11` | Enerji tüketimi / PDI dağıtım hesabı |
| **Fn 22** | Düşük Sıcaklık Komple Defrost | `on, oFF` | 10°C altında 3 saatte bir komple defrost |
| **Fn 23** | Opsiyonel Karter/Alt Tava Isıtıcı | `on, oFF` | Donma önleyici alt tava ısıtıcı kontrolü |
| **SE 1** | Pump Down | `Pd / oFF` | LP <307 kPa iken gaz vanasını kapat, <229 kPa'da otomatik durur |
| **SE 2** | Pump Out | `Po / oFF` | Arızalı ODU'daki gazı diğer ünitelere aktarma (LP <307 kPa kritik) |
| **SE 3** | Vacuum | `Vacc / oFF` | Valf ve EEV'leri açarak vakum hattı oluşturma |
| **SE 4** | Back Up | `Unit, Inv1, Inv2` | Arızalı kompresör/ODU'yu geçici yedekleme |
| **SE 5** | Forced Oil Return | `01 / oFF` | Zorunlu yağ dönüşü |
| **SE 6** | Forced Defrost | `Def / oFF` | Zorunlu buz çözme |
| **SE 8** | Cycle Info 7-Segment | `op1–op26` | LGMV olmadan P1/P2, Hz, RPM, SC/SH, T1–T13 ve EEV pulse okuma |
| **SE 9** | Noise Reduction | `oFF, op1–op2` | Sistem geneli gaz sesi azaltma |
| **SE 10** | Entry Heating Oil Return | `on / oFF` | Isıtma giriş yağ dönüşü |
| **SE 11** | Heating Fan Low Noise | `on / oFF` | Isıtmada fan RPM'ini %50–70 bandına çekme |
| **SE 12** | Kısmi Defrost Sayısı | `oFF, op1–op11` | Maksimum kısmi defrost adedi |
| **SE 14 / SE 15** | CH200 / CH53 Seviye Değişimi | `on / oFF` | İletişim/münferit şalter kaynaklı duruş seviyesini ayarlama |
| **Id 1 / Id 8 / Id 9 / Id 10 / Id 11** | IDU EEV, Ses ve Konfor Ayarları | IDU 1–64 | Kapalı IDU EEV darbesi, ilk açılış sesi, soğutma max EEV, Comfort Cooling, subcool |
| **Id 2 / Id 3** | IDU Superheat / Subcool Ofseti | `-9..+9` / `-5..+9` | Tekil veya tüm IDU için ince ayar |
| **Id 5 / Id 6** | Auto Pipe Detection | `Ath/Atc/Nor` + `StA` | HR–IDU boru eşleştirme |
| **Id 7** | Zone Master | Branş/Boru/IDU | Ortak branştaki grup IDU'ların ana modunu belirleme |

## FDD Kodları (7-Segment)
- `E01`: kapasite %80–130 dışı
- `E02`: kararsız çevrim
- `E03`: sıcaklık dışı
- `E04`: buzlanma
- `E05`: sensör
- `E06`: tek IDU
- `E07`: onay butonu bekleniyor
- `E08`: zorla/normal bitiş
- `E09`: kapanma bekleme
- `E10`: ilave gaz gerekli
- `Itr/Inlt`: test yok
- `PrEs/Butn`: gaz/buton uyarısı
EOF
git add dis-unite/fonksiyon-modlari.md
git commit -m "Add dis-unite function modes reference"
git push
