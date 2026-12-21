# 📊 haze-hardware-ui

[🇬🇧 English](../README.md)

**Sıcaklık, yük, fan ve disk hızı için React'te hazır göstergeler ve grafikler.**

Sayılar elinizde, sıra güzel görünmesinde. Bir gösterge ya da grafik ekleyin, değerinizi verin, bu kadar.

> 🚧 **Yapım aşamasında: burada henüz kod yok.** İlk hâli kendi evimde çalışıyor, sizin de kurabileceğiniz bir şeye
> dönüştürüyorum.

## Kimin işine yarar?

- Bilgisayar, sunucu ya da ev laboratuvarı için panel yapıyorsanız
- ESP32 ya da Raspberry Pi'den gelen değerleri gösteriyorsanız
- Grafikleri sıfırdan çizmeden bir donanım sayfası istiyorsanız

## Nasıl görünecek

```text
<Gauge label="CPU" value={62} unit="°C" max={100} />
```

## Nasıl davranacak

- Sayıları her kaynaktan alır, kendisi ağ isteği yapmaz.
- Eksik değerleri ve boşlukları olduğu gibi gösterir.
- Açık ve koyu temada, telefonda da çalışır.

Kullanılan teknoloji: React

Kod, lisansı ve kurulum rehberi birlikte gelecek. Şu durumu da kapsasın dediğiniz bir şey varsa issue açın, Türkçe
olur.

Diğer projeler ve videolar: [yarimbyte](https://github.com/yarimbyte) · [YouTube](https://www.youtube.com/@yarimbyte) · [Instagram](https://www.instagram.com/yarimbyte)
