# Akustik

## Hoparlör ızgarası kaba tahmin hesaplayıcısı

Telsiz, telefon gibi küçük cihazlarda arka hacmin ve ızgara deliklerinin hoparlörün frekans yanıtına etkisini toplu parametre modeliyle tahmin eden tek sayfalık hesaplayıcı (`index.html`).

- Bağımlılık yok; tarayıcıda doğrudan ya da çevrimdışı açılır.
- GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / `(root)`**. Sayfa `https://devmuroid.github.io/akustik/` adresinde yayımlanır.
- Girdiler adres satırına eklenir (`?n=10&d=0.8` gibi), böylece sonuçlar bağlantıyla paylaşılabilir. Eğri CSV olarak indirilebilir.

### Model

Kapalı kutu (Small 1972), ön boşluk kompliyansı, Maa (1998) delik empedansı, zar yüklemesi ve yarım uzay ışınım direnci. Delik empedansı Crandall/Bessel tam çözümüyle karşılaştırıldı (fark ≤ 0,2 dB). Ön boşluğun ilk radyal modu (`1,841·c/(π·D)`) model sınırı olarak gösterilir.

Beklenen doğruluk kaba tahmin düzeyindedir: frekanslar ±%10, dB farkları birkaç dB. Sızıntılar, akustik kumaş, kasa titreşimi ve sonlu ön yüz etkisi modelde yoktur. Ayrıntılar sayfanın alt kısmındadır.
