# 📊 haze-hardware-ui

[🇬🇧 English](../README.md)

Sıcaklık, yük, fan ve disk hızı için React göstergeleri ve grafikleri.

> 🚧 **Yapım aşamasında: burada henüz kod yok.** İlk hâli kendi sistemimizde çalışıyor, sizin de kurabileceğiniz bir
> araca dönüştürüyoruz.

## Kimin işine yarar?

- Bilgisayar, sunucu ya da ev laboratuvarı için panel yapıyorsanız
- ESP32 ya da Raspberry Pi'den gelen değerleri gösteriyorsanız
- Grafikleri sıfırdan çizmeden bir donanım sayfası istiyorsanız

## Nasıl görünecek

```text
<Gauge label="CPU" value={62} unit="°C" max={100} />
```

Bugün kendi asistanımızın donanım sayfası böyle. Bileşenler bu sayfadan çıkacak.

![Donanım sayfası: küçük göstergeli parça listesi, fan hızları ve beş dakikalık sıcaklık grafikleri](images/hardware-page.png)

## Nasıl davranacak

- Sayıları her kaynaktan alır, kendisi ağ isteği yapmaz.
- Eksik değerleri ve boşlukları olduğu gibi gösterir.
- Açık ve koyu temada, telefonda da çalışır.

Kullanılan teknoloji: React

Kod ve kurulum rehberi birlikte gelecek. Şu durumu da kapsasın dediğiniz bir şey varsa issue açın, Türkçe
olur.

## Lisans

[Apache License 2.0](../LICENSE)

Diğer projeler ve videolar: [yarimbyte](https://github.com/yarimbyte) · [YouTube](https://www.youtube.com/@yarimbyte) · [Instagram](https://www.instagram.com/yarimbyte)
