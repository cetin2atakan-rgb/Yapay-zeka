# J.A.R.V.I.S. — Kişisel Asistan Planı (Taslak v0.1)

> Bu plan birlikte yazılıyor. İşaretli (❓) maddeler henüz karar verilmemiş konular.
> Eski "yerel asistan" planı git geçmişinde duruyor; video üretimi kısmı burada bir modül olarak yaşıyor.

## 1. Vizyon

Tony Stark'ın Jarvis'i gibi: bilgisayarı ve günlük işleri **en ince detayına kadar**
yönetebilen, sana "efendim" diye hitap eden, kibar ve hafif esprili, Türkçe konuşan
bir asistan. "Jarvis" diye seslenince uyanır, ekranda HUD açılır.

Örnek konuşma:
> **Sen:** Jarvis, sistem durumu?
> **Jarvis:** Tüm sistemler çalışır durumda efendim. İşlemci %12, ekran kartı 41°C,
> 32 GB belleğin 9'u kullanımda. Bu arada indirilenler klasörünüz yine 40 GB'ı aştı.

## 2. Verilen kararlar

| Konu | Karar |
|---|---|
| Kişilik | Türkçe, "efendim" diyen, kibar ve hafif esprili İngiliz uşak tarzı |
| Zekâ (beyin) | **Grok**, webhook ile ❓ (bkz. §8, soru 1) |
| Kapsam | Her şey — bilgisayar, günlük işler, hafıza, video üretimi; modül modül eklenecek |
| Çağırma | "Jarvis" uyandırma kelimesi (ses aşamasında) |
| Görünüm | Filmdeki gibi mavi hologram tarzı **HUD** |
| Ses | **Başta yok** — yazarak başlıyoruz, ses (kulak + ağız) sonraki aşama |
| Donanım | Windows, RTX 5080 16 GB, 32 GB RAM, i7-14700KF |

## 3. Mimari

```
┌──────────────────────── HUD (ekran üstü, şeffaf, her zaman hazır) ────────────────────────┐
│  sohbet  ·  sistem göstergeleri  ·  çalışan işler  ·  bildirimler  ·  onay pencereleri    │
└──────────────────────────────────────────┬─────────────────────────────────────────────────┘
                                           │ WebSocket
   (sonra) 🎤 "Jarvis" → Kulak ──►  ÇEKİRDEK (Python, bilgisayarında çalışır)  ──► Ağız 🔊 (sonra)
                                           │
              ┌────────────────────────────┼────────────────────────────┐
              ▼                            ▼                            ▼
       BEYİN BAĞLANTISI              GÜVENLİK KATMANI                 HAFIZA
     Grok (webhook / API)        izin seviyeleri, onay,          konuşmalar, tercihler,
     "ne yapılacak?"             yapılan her işin kaydı          kişiler, notlar
              │
              ▼
          ARAÇLAR (modüller — her biri ayrı dosya, eklendikçe Jarvis yetenek kazanır)
   sistem · uygulamalar · pencereler · dosyalar · klavye/fare · ekran · tarayıcı · medya
   hatırlatıcı · takvim · e-posta · hava/haber · hafıza · video üretimi · akıllı ev …
```

### Temel prensipler
1. **Çekirdek senin bilgisayarında çalışır.** Grok sadece "düşünür"; işi yapan, bilgisayarındaki
   çekirdek ve araçlardır. Grok doğrudan bilgisayarına erişemez.
2. **Beyin değiştirilebilir.** Grok bağlantısı bir "adaptör"; ileride yerel model veya başka bir
   yapay zekâ eklemek sadece yeni bir adaptör demek.
3. **Her yetenek bir araç dosyası.** Yeni yetenek = `araclar/` içine yeni dosya. Jarvis bunu
   otomatik tanır.
4. **Güvenlik önce.** "Her şeyi kontrol edebilen" bir asistanın yanlış anlaması pahalıya patlar
   (bkz. §5).

## 4. Yetenek haritası (Jarvis'in kontrol edeceği her şey)

| Modül | Örnek komutlar | Aşama |
|---|---|---|
| **Sistem** | "Sistem durumu?" (CPU/GPU/RAM/disk/ısı), ses/parlaklık, bilgisayarı kapat/uyut/kilitle, ağ durumu | 1 |
| **Uygulamalar** | "Chrome'u aç", "Discord'u kapat", "Takılan programı sonlandır" | 1 |
| **Dosyalar** | Klasör aç/oluştur, dosya bul, taşı, sıkıştır, "İndirilenler'i düzenle" | 1 |
| **Pencereler** | "Spotify'ı sol yarıya al", "Her şeyi küçült", masaüstleri arası geçiş | 2 |
| **Ekran** | Ekran görüntüsü, "Ekranımda ne var?", "Bu hatayı açıkla" (görüntü Grok'a gider) | 2 |
| **Klavye / fare** | Yazı yazdırma, kısayol tuşlama, tıklama (otomasyon) | 2 |
| **Tarayıcı / web** | "YouTube'da X'i aç", web araması, sayfa özetleme | 2 |
| **Medya** | Müzik çal/duraklat/atla, Spotify kontrolü | 2 |
| **Hafıza** | "Bunu hatırla", tercihlerin, kişiler, geçmiş konuşmalar | 2 |
| **Hatırlatıcı / zamanlayıcı** | "20 dakika sonra hatırlat", alarm, tekrar eden görevler | 3 |
| **Takvim / e-posta** | "Bugün ne var?", e-posta özeti, sabah brifingi | 3 |
| **Hava / haber** | Sabah brifingi, şehir hava durumu, gündem | 3 |
| **İzleme (proaktif)** | "Disk doldu", "GPU çok ısındı", "İndirme bitti" — Jarvis kendisi söyler | 3 |
| **Video üretimi** | Senaryo → prompt listesi → toplu görsel (ComfyUI) → video; karakter tutarlılığı | 4 |
| **Akıllı ev / telefon** | Işıklar, priz, telefona bildirim | 5+ |

## 5. Güvenlik ve izin seviyeleri

| Seviye | Örnek | Davranış |
|---|---|---|
| 🟢 Serbest | Sistem durumu, dosya listeleme, uygulama açma | Direkt yapar |
| 🟡 Bildir | Pencere düzeni, müzik, ses seviyesi | Yapar ve HUD'da gösterir |
| 🟠 Onay | Dosya silme/taşıma, program kapatma, e-posta gönderme | HUD'da "Emin misiniz efendim?" sorar |
| 🔴 Kilitli | Bilgisayarı kapatma, toplu silme, sistem ayarları, komut satırı | Onay + ekstra doğrulama (şifre/PIN ❓) |

- Yapılan her işlem `kayitlar/` içine yazılır (ne, ne zaman, kim istedi).
- "Jarvis, son yaptıklarını göster" / mümkünse "geri al".
- Silinen dosyalar kalıcı silinmez, Geri Dönüşüm Kutusu'na gider.

## 6. Teknoloji yığını (öneri)

| Katman | Seçim | Neden |
|---|---|---|
| Çekirdek | Python 3.12 + FastAPI (localhost) | Windows otomasyonu için en zengin ekosistem |
| Beyin | Grok — xAI API veya mevcut Grok bot webhook'u ❓ | Senin tercihin |
| Araç çağırma | Grok'un yerleşik fonksiyon çağırma özelliği (API ise) veya JSON protokolü (webhook ise) | |
| HUD | Tauri veya Electron + HTML/CSS/JS (şeffaf, her zaman üstte pencere) ❓ | Film tarzı animasyonlar web teknolojisiyle kolay |
| Sistem bilgisi | psutil, pynvml (GPU), WMI | |
| Windows kontrolü | pywinauto, pycaw (ses), screen-brightness-control, pygetwindow | |
| Hafıza | SQLite (+ ileride vektör arama) | Tek dosya, kurulum yok |
| Zamanlayıcı | APScheduler | Hatırlatıcılar, proaktif kontroller |
| (Sonra) Uyandırma | openWakeWord — hazır "hey jarvis" modeli var | CPU'da çalışır |
| (Sonra) Kulak / Ağız | faster-whisper / Piper, XTTS veya ElevenLabs ❓ | |

## 7. Aşamalar (taslak)

**Aşama 0 — Beyin bağlantısı:** Grok'a mesaj gönder → cevap al. Jarvis kişiliği (sistem talimatı).
*Bitti:* Terminalde yazınca Jarvis "efendim" diye cevap verir.

**Aşama 1 — Çekirdek + ilk eller:** araç sistemi, güvenlik katmanı, kayıt; Sistem, Uygulamalar,
Dosyalar modülleri; basit sohbet penceresi.
*Bitti:* "Jarvis, sistem durumu?" ve "Chrome'u aç" çalışır; silme işleri onay ister.

**Aşama 2 — HUD + derin kontrol:** film tarzı HUD; Pencereler, Ekran, Klavye/fare, Tarayıcı, Medya, Hafıza.

**Aşama 3 — Günlük asistan + proaktiflik:** Hatırlatıcı, takvim, e-posta, hava/haber, sabah brifingi, izleme.

**Aşama 4 — Video üretim stüdyosu:** eski plandaki görsel/karakter/video iş akışları.

**Aşama 5 — Ses:** "Jarvis" uyandırma kelimesi, konuşarak komut, sesli cevap.

**Aşama 6+ —** Akıllı ev, telefon, ihtiyaç çıktıkça yeni modüller.

## 8. Açık sorular (birlikte karar vereceğiz)

1. **Grok bağlantısı nasıl?** ❓ En kritik soru.
   - (a) "Grok bot" senin kurduğun/kullandığın bir bot mu (Telegram/Discord botu, n8n/Make akışı,
     kendi yazdığın bir program)? Webhook'a ne gönderiyoruz, cevap nasıl geliyor?
   - (b) Yoksa doğrudan **xAI API** (api.x.ai, API anahtarıyla) kullanmak olur mu? Bu, Jarvis'in
     "hangi aracı çalıştırayım" kararını en güvenilir şekilde vermesini sağlar (yerleşik fonksiyon
     çağırma). Önerim bu yönde; ama mevcut bot'un bir avantajı varsa (ücretsiz, zaten çalışıyor)
     onu da adaptör olarak bağlayabiliriz.
2. **İnternet kesilirse** Jarvis tamamen sussun mu, yoksa basit komutlar (uygulama aç, sistem durumu)
   için küçük bir yerel model yedek olsun mu?
3. **Kırmızı seviye** işlemler için PIN/şifre ister misin, yoksa sadece onay yeterli mi?
4. **HUD her zaman ekranda mı** (köşede küçük çember/göstergeler), yoksa sadece çağırınca mı açılsın?
5. **Hangi hesaplar/servisler?** Takvim ve e-posta için Google mı Outlook mu? Müzik için Spotify mı?
6. **Sadece bu bilgisayar mı**, yoksa telefondan da Jarvis'e ulaşmak ister misin (ör. Telegram üzerinden)?
