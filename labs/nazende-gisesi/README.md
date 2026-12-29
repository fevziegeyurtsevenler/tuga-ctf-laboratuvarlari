<div align="center">

# 🎭 Nazende Gişesi

**Eski bir semt tiyatrosunun bilet gişesi üzerine kurulu, web tabanlı bir CTF görevi**

</div>

---

## 📖 Hikâye

Kadife koltukları ve dar fuayesiyle eski bir semt tiyatrosu… Belediye bilet satışını internete taşımaya karar vermiş, iş de aceleyle bir stajyere kalmış. Afişte bu haftanın oyunları, vitrinde öğrencilere bir indirim duruyor.

Gişe açık, perde kalkmak üzere. Gerisi sana kalmış.

## 🎯 Görev

| | |
|---|---|
| **Kategori** | Web |
| **Zorluk** | Kolay |
| **Flag formatı** | `TUGA{...}` |
| **Flag sayısı** | 2 |

> ⚠️ Bu ortam **eğitim amacıyla kasıtlı olarak zafiyetlidir.** Yalnızca kendi makinende ya da yetkili bir CTF ortamında çalıştır. Ayrıntı: [SECURITY.md](../../SECURITY.md).

## ✨ Sayfalar

| Sayfa | Açıklama |
|---|---|
| 🏠 Ana sayfa | Haftanın oyunları ve afişler |
| 🎟️ Seans | Seçilen oyunun seans bilgileri ve salon planı |
| 💺 Koltuk | Salon planındaki her koltuğun boş/dolu durumu |
| 🧾 Biletlerim | Kullanıcının biletleri |

## 🛠️ Teknolojiler

| Katman | Teknoloji |
|---|---|
| Backend | Python 3.12, Flask 3.1 |
| Veritabanı | SQLite |
| Sunucu | Gunicorn 23 |
| Arayüz | Jinja2 şablonları, CSS, SVG afişler |
| Paketleme | Docker / Docker Compose |

## 🚀 Kurulum

### Docker ile (önerilen)

```bash
docker compose up -d --build
```

Tarayıcıda aç: http://127.0.0.1:8080

Port yalnızca `127.0.0.1`'e bağlanır; lab aynı ağdaki başka cihazlardan erişilemez.

Durdurmak için:

```bash
docker compose down
```

### Docker olmadan

```bash
pip install -r requirements.txt
gunicorn -b 127.0.0.1:8080 app:app
```

Veritabanı (`nazende.db`) ilk çalıştırmada otomatik oluşturulur.

## 🔐 Ortam Değişkenleri

| Değişken | Açıklama |
|---|---|
| `SECRET_KEY` | Flask oturum anahtarı. Tanımlanmazsa her açılışta rastgele üretilir. |

## 📁 Proje Yapısı

```
nazende-gisesi/
├── app.py              # Flask uygulaması ve veritabanı kurulumu
├── templates/          # Jinja2 şablonları
├── static/             # CSS ve SVG afişler
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── lab.yml             # Katalog meta bilgisi
└── COZUM.md            # Çözüm anahtarı (spoiler)
```

<!-- Çözüm anahtarı bakım ekibi için COZUM.md dosyasındadır (spoiler içerir). -->
