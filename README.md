# Bilet Satış Platformu – Gereksinim ve Test Dokümantasyonu

Online bilet satış platformu için hazırladığım iş analizi çalışması. Proje **simüle bir senaryodur**: gerçek bir sistem veya müşteri yoktur, amaç gereksinim yazma ve test senaryosu hazırlama sürecini göstermektir.

## Amaç

Bir ürün ihtiyacını kullanıcı hikayelerine (user story) dönüştürmek, her hikaye için ölçülebilir kabul kriterleri yazmak, işleri Jira'da Scrum ile takip etmek ve kabul kriterlerinden UAT test senaryoları türetmek.

## Dosyalar

| Dosya | İçerik |
|---|---|
| `user-stories.md` | 6 user story ve her biri için kabul kriterleri |
| `UAT-Senaryolari.xlsx` | Sprint'e alınan 4 story için 16 UAT senaryosu ve özet sayfası |
| `jira-pano.png` | Jira Scrum panosu |
| `jira-story-ornek.png` | Jira'da örnek bir story (açıklama ve kabul kriterleri) |

## Nasıl çalıştım?

1. **User story:** Her ihtiyacı "[Rol] olarak, [amaç] istiyorum, çünkü [fayda]" formatında yazdım.
2. **Kabul kriteri:** Her story için Verilen / Yapıldığında / O zaman kalıbıyla 3-4 kriter yazdım. Normal akışın yanında hata ve uç durumları da ekledim (hatalı kart, stok yetersizliği, geçersiz kod gibi).
3. **Jira (Scrum):** Story'leri Jira'ya girdim, dört tanesini Sprint 0'a aldım ve panoda ilerleme durumlarını bağımlılıklara göre sıraladım. Ödeme sepete, sepet de aramaya bağlı olduğu için arama ve sepet önce ilerletildi.
4. **UAT:** Kabul kriterlerinden test senaryoları türettim. Verilen = ön koşul, Yapıldığında = test adımları, O zaman = beklenen sonuç. Her senaryoda ilgili Jira story'si ve kabul kriteri numarası yazılıdır, böylece senaryodan gereksinime kadar izlenebilir.

## Story'ler

| Jira | Story | Durum |
|---|---|---|
| SCRUM-5 | Bilet ödemesi | Sprint 0 |
| SCRUM-6 | Bilet arama ve filtreleme | Sprint 0 |
| SCRUM-7 | Sepete bilet ekleme | Sprint 0 |
| SCRUM-8 | Kampanya kodu kullanma | Sprint 0 |
| SCRUM-9 | Sipariş iptali ve iade | Backlog |
| SCRUM-10 | Sipariş geçmişi | Backlog |

## UAT özeti

- 4 story için toplam 16 senaryo (story başına 4)
- Pozitif (normal akış) ve negatif (hata / uç durum) senaryolar birlikte yer alır
- Gerçek bir sistem üzerinde çalıştırılmadığı için tüm senaryolar "Beklemede" durumundadır

## Pano

![Jira panosu](jira-pano.png)

## Kullanılan araçlar

Jira (Scrum), Microsoft Excel, Markdown, GitHub
