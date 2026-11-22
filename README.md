# BV Portföy CFTC COT Haftalık Rapor

CFTC Commitments of Traders (COT) verisinden haftalık PDF rapor üreten ve onayla ekibe gönderen otomasyon.

Her Pazartesi 09:00'da (İstanbul) rapor hazırlanır ve önizlemesi onaylayan kişiye gider. Rapor, onay verilmeden ekibe gitmez.

**Teknoloji:** Python 3.11 (requests, pandas, numpy, matplotlib), GitHub Actions, cron-job.org, Gmail SMTP

## Rapor içeriği
- **Kaynak:** CFTC Public Reporting API (`publicreporting.cftc.gov`), 2016'dan bugüne haftalık veri.
  - Emtialar: Disaggregated raporu, **Managed Money** (`kh3c-gbw2`)
  - Döviz, hisse endeksleri, tahviller: TFF raporu, **Leveraged Funds** (`yw9f-hn96`)
- **Kontratlar** (`cot_report.py` içindeki `PAGES`):
  - Emtialar: WTI, Natural Gas, Gold, Silver, Copper, Corn, Wheat (SRW)
  - Döviz: EUR, JPY, GBP, AUD, CAD, MXN
  - Hisse Endeksleri: E-mini S&P 500, E-mini Nasdaq-100, Russell 2000 E-mini
  - Tahviller: UST 2Y, 5Y, 10Y, Bond, Ultra Bond
- **Metodoloji:** net = long − short; net pozisyon ve açık pozisyon (OI) için kontrat bazında 104 haftalık rolling Z-score (min 52 hafta). Görünüm 2023+.
  - Anomali: |Net Z| veya |OI Z| ≥ 2; "eşiğe yakın": 1.75 ≤ |Z| < 2.
  - Notional = net × kontrat çarpanı × fiyat. Fiyat Yahoo Finance'ten canlı alınır (`live_prices.py`); alınamazsa koddaki sabit fiyat kullanılır ve mailde belirtilir. Tahviller par (100).
- **Grafikler:** her kontrat için Z-score paneli + son 2 ayın yakın görünümü. Arka planda tahvillerde FRED CMT yield, endekslerde spot endeks, dövizde spot kur (Yahoo Finance).
- **Çıktı:** `out/BV_Portfoy_CFTC_COT_<YYYYMMDD>.pdf` (4 sayfa, A4 yatay), mail gövdesi için `out/panel_<kod>.png` (WTI, Euro FX, E-mini S&P 500, UST 10Y) ve `out/mail.json` (onaylanacak mailin konusu/metni).

## Onay akışı
1. `1 - COT Rapor Hazırla` (`cot_1_hazirla.yml`, Pazartesi 09:00 veya manuel) raporu üretir, `out/` paketini **şifreli** artifact olarak yükler (`cot-paket`, 7 gün saklanır) ve `SMTP_USER` adresine `[ONAY BEKLİYOR]` konulu önizleme maili atar (PDF ekli, alıcı listesi görünür).
2. Onaylıyorsan maildeki linke tıkla > `2 - COT Ekibe Gönder (ONAY)` (`cot_2_gonder.yml`) > Run workflow. Aynı PDF ve aynı metin ekibe gider, rapor yeniden üretilmez.
3. Onaylamıyorsan hiçbir şey yapma; paket 7 gün sonra artifact ile birlikte düşer.
4. `run_id` alanı boş bırakılırsa en son **başarılı** hazırlık run'ının paketi gönderilir; eski bir paketi göndermek için run id gir.

## Davranış
- Veri doğrulaması başarısızsa (ör. bir kontratta 400'den az haftalık satır, API hatası) ekibe gitmez, sadece sana `[HATA]` maili gelir ve run başarısız olur.
- Son COT haftası 11 günden eskiyse ekibe gitmez, sana `[UYARI]` maili (PDF ekli) gelir, logda `ATLANDI: …` satırı ve Actions uyarısı görünür; run **bilerek** çıkış kodu 1 ile biter (onay paketi oluşmaz).
  - CFTC raporu normalde Cuma 15:30 ET'de (o haftanın Salı pozisyonu) yayınlanır; ABD resmi tatillerinde yayın sonraki iş gün(ler)ine kayar. Tatil haftalarında Pazartesi sabahki run bu yüzden "veri güncel değil" ile düşebilir; bu bir kod hatası değildir. Veri yayınlandıktan sonra `1 - COT Rapor Hazırla`'yı elle tekrar çalıştırmak yeterlidir.
- Canlı fiyat alınamazsa sabit fiyat kullanılır ve mailde belirtilir.
- Loglara e-posta adresi yazılmaz (public repoda Actions logları herkese açıktır).
- Zamanlama cron-job.org'dadır (Pazartesi 09:00 İstanbul, `workflow_dispatch`). Saati değiştirmek için oradaki işi düzenle. GitHub schedule'ı bu hesapta 4-6 saat geciktiği için kullanılmıyor.

## Kurulum
1. Bu klasörü bir GitHub reposuna yükle (public veya private).
2. Gmail: Google Hesabı > Güvenlik > 2 Adımlı Doğrulama açık olmalı > "Uygulama şifreleri" > yeni şifre oluştur (16 hane).
3. Repo > Settings > Secrets and variables > Actions > New repository secret:
   - `SMTP_USER`: gmail adresin (gönderen ve önizleme alıcısı)
   - `SMTP_PASS`: uygulama şifresi
   - `MAIL_TO`: alıcılar, virgülle (ör. `a@bvportfoy.com,b@bvportfoy.com`)
   - `MAIL_CC`: opsiyonel
   - `PACKAGE_KEY`: uzun rastgele bir parola (ör. `openssl rand -base64 32`). Hazırlanan paket artifact'e bu anahtarla şifreli yüklenir; public repoda artifact'leri herkes indirebildiği için zorunludur (tanımlı değilse hazırlık run'ı en başta durur).
4. Actions sekmesi > "1 - COT Rapor Hazırla" > Run workflow ile test et. MAIL_TO'yu ilk testte sadece kendi adresin yap.
5. cron-job.org'da Pazartesi 09:00 (İstanbul) için `cot_1_hazirla.yml` `workflow_dispatch` çağrısı tanımla.

## Lokal çalıştırma
    python3 -m venv .venv && . .venv/bin/activate
    pip install -r requirements.txt
    # Sadece PDF üret, mail atmaz (çıktı: BV_Portfoy_CFTC_COT_Advanced_Report.pdf):
    python cot_report.py
    # Tam hazırlık (out/ paketi + önizleme maili SMTP_USER'a):
    SMTP_USER=... SMTP_PASS=... MAIL_TO=... python send_weekly.py prepare
    # out/ içindeki paketi ekibe gönder (MAIL_TO/MAIL_CC'ye gerçek mail atar):
    SMTP_USER=... SMTP_PASS=... MAIL_TO=... python send_weekly.py send

Otomatik test yoktur; `python cot_report.py` hatasız bitip PDF üretiyorsa veri, doğrulama ve grafik hattı çalışıyor demektir.

## Dosyalar
- `cot_report.py`: veri çekme, Z-score, doğrulama, PDF ve mail panelleri
- `live_prices.py`: Yahoo Finance canlı fiyat (hata durumunda sabit fiyat)
- `send_weekly.py`: `prepare` / `send` adımları, mail gönderimi
- `bv_logo_white.png`: rapor başlığındaki logo
- `.github/workflows/`: hazırlık ve onaylı gönderim workflow'ları

## Lisans
Kod MIT lisanslıdır (bkz. `LICENSE`). `bv_logo_white.png` ve BV Portföy adı/markası lisans kapsamında değildir.
