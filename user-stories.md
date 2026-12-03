# Bilet Satış Platformu – User Story'ler ve Kabul Kriterleri

**Proje:** Bilet Satış Analizi (simüle veri)
**Hazırlayan:** Armağan Bakacak
**Amaç:** Online bilet satış platformunun temel işlevlerini kullanıcı ihtiyacı açısından tanımlamak.

---

## Story 1: Bilet ödemesi

**Story:**
Müşteri olarak, seçtiğim bileti kredi kartıyla ödemek istiyorum, çünkü satın alma işlemini hızlıca tamamlamak istiyorum.

**Kabul kriterleri:**
1. **Verilen:** sepette en az bir bilet varsa, **Yapıldığında:** müşteri geçerli kart bilgisini girip ödemeyi onaylarsa, **O zaman:** sipariş "Ödendi" durumuna geçer.
2. **Verilen:** ödeme başarılıysa, **Yapıldığında:** sipariş tamamlanırsa, **O zaman:** müşterinin e-postasına onay mesajı gönderilir.
3. **Verilen:** kart bilgisi hatalıysa, **Yapıldığında:** müşteri ödemeyi onaylarsa, **O zaman:** sistem anlaşılır bir hata mesajı gösterir ve sipariş oluşmaz.
4. **Verilen:** ödeme sırasında bağlantı koparsa, **Yapıldığında:** müşteri sayfaya geri dönerse, **O zaman:** aynı bilet için çift ödeme alınmaz.

---

## Story 2: Bilet arama ve filtreleme

**Story:**
Müşteri olarak, biletleri tarih ve şehre göre filtrelemek istiyorum, çünkü bana uygun etkinliği hızlıca bulmak istiyorum.

**Kabul kriterleri:**
1. **Verilen:** arama sayfası açıksa, **Yapıldığında:** müşteri bir şehir seçerse, **O zaman:** yalnızca o şehirdeki etkinlikler listelenir.
2. **Verilen:** arama sayfası açıksa, **Yapıldığında:** müşteri bir tarih aralığı seçerse, **O zaman:** yalnızca bu aralıktaki etkinlikler listelenir.
3. **Verilen:** hem şehir hem tarih seçilmişse, **Yapıldığında:** müşteri aramayı uygularsa, **O zaman:** her iki koşula uyan etkinlikler listelenir.
4. **Verilen:** seçilen filtreye uygun bilet yoksa, **Yapıldığında:** müşteri aramayı uygularsa, **O zaman:** "Sonuç bulunamadı" mesajı gösterilir ve filtreleri temizleme seçeneği sunulur.

---

## Story 3: Sepete bilet ekleme

**Story:**
Müşteri olarak, istediğim etkinliğin biletini sepete ekleyip adedini seçmek istiyorum, çünkü ödemeye geçmeden önce seçimlerimi kontrol edebilmek istiyorum.

**Kabul kriterleri:**
1. **Verilen:** etkinlik sayfasında bilet mevcutsa, **Yapıldığında:** müşteri "Sepete ekle" butonuna basarsa, **O zaman:** bilet sepete eklenir ve sepet sayısı güncellenir.
2. **Verilen:** sepette bilet varsa, **Yapıldığında:** müşteri adedi değiştirirse, **O zaman:** toplam tutar yeni adede göre yeniden hesaplanır.
3. **Verilen:** sepette bilet varsa, **Yapıldığında:** müşteri bileti sepetten çıkarırsa, **O zaman:** bilet sepetten kalkar ve toplam tutar güncellenir.
4. **Verilen:** istenen adet stoktan fazlaysa, **Yapıldığında:** müşteri sepete eklemeyi denerse, **O zaman:** sistem kalan bilet sayısını belirten bir uyarı gösterir ve ekleme yapılmaz.

---

## Story 4: Kampanya kodu kullanma

**Story:**
Müşteri olarak, ödeme öncesi indirim kodu girmek istiyorum, çünkü kampanyalı fiyattan alışveriş yapmak istiyorum.

**Kabul kriterleri:**
1. **Verilen:** sepette bilet varsa, **Yapıldığında:** müşteri geçerli bir kampanya kodu girerse, **O zaman:** indirim tutarı toplamdan düşülür ve yeni toplam gösterilir.
2. **Verilen:** kod uygulanmışsa, **Yapıldığında:** müşteri ödemeye geçerse, **O zaman:** ödeme indirimli tutar üzerinden alınır ve sipariş kaydında kullanılan kod görünür.
3. **Verilen:** kod geçersiz veya süresi dolmuşsa, **Yapıldığında:** müşteri kodu girerse, **O zaman:** sistem "Kod geçersiz" mesajı gösterir ve tutar değişmez.
4. **Verilen:** kod tek kullanımlıksa ve daha önce kullanılmışsa, **Yapıldığında:** müşteri kodu tekrar girerse, **O zaman:** sistem kodun daha önce kullanıldığını belirtir ve indirim uygulanmaz.

---

## Story 5: Sipariş iptali ve iade

**Story:**
Müşteri olarak, etkinlikten belirli bir süre öncesine kadar siparişimi iptal edip ödememi geri almak istiyorum, çünkü planlarım değişirse zarar etmek istemiyorum.

**Kabul kriterleri:**
1. **Verilen:** sipariş "Ödendi" durumundaysa ve iptal süresi geçmemişse, **Yapıldığında:** müşteri "İptal et" butonuna basarsa, **O zaman:** sipariş "İptal edildi" durumuna geçer.
2. **Verilen:** sipariş iptal edilmişse, **Yapıldığında:** iptal onaylanırsa, **O zaman:** ödeme tutarı kullanılan karta iade edilir ve müşteriye e-posta gönderilir.
3. **Verilen:** iptal süresi geçmişse, **Yapıldığında:** müşteri iptal etmeyi denerse, **O zaman:** sistem iptalin artık mümkün olmadığını belirtir ve sipariş değişmez.
4. **Verilen:** kampanya koduyla alınmış bir sipariş varsa, **Yapıldığında:** müşteri siparişi iptal ederse, **O zaman:** iade yalnızca gerçekte ödenen tutar kadar yapılır.

---

## Story 6: Sipariş geçmişi

**Story:**
Müşteri olarak, geçmiş siparişlerimi görüntülemek istiyorum, çünkü aldığım biletlere ve ödemelerime kolayca ulaşmak istiyorum.

**Kabul kriterleri:**
1. **Verilen:** müşteri giriş yapmışsa, **Yapıldığında:** "Siparişlerim" sayfasını açarsa, **O zaman:** siparişler en yeniden en eskiye doğru listelenir.
2. **Verilen:** sipariş listesi açıksa, **Yapıldığında:** müşteri bir siparişe tıklarsa, **O zaman:** etkinlik, adet, tutar ve sipariş durumu detaylı görünür.
3. **Verilen:** müşterinin hiç siparişi yoksa, **Yapıldığında:** "Siparişlerim" sayfasını açarsa, **O zaman:** "Henüz siparişiniz yok" mesajı ve bilet arama bağlantısı gösterilir.
