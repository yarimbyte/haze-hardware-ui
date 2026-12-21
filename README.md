# 📊 haze-hardware-ui

[🇹🇷 Türkçe](docs/README.tr.md)

React gauges and charts for temperature, load, fan and disk speed.

> 🚧 **In progress: there is no code here yet.** A first version already runs in our own setup; we are turning it into
> something you can install.

## Is it for you?

- You are building a dashboard for a PC, a server or a home lab
- You show sensor values from an ESP32 or a Raspberry Pi
- You want a hardware page without drawing charts from scratch

## What it will look like

```text
<Gauge label="CPU" value={62} unit="°C" max={100} />
```

This is the hardware page of our own assistant today. The components will come from this page.

![A hardware page in Turkish: a list of parts with small gauges, fan speeds, and temperature charts of five minutes](docs/images/hardware-page.png)

## How it will behave

- Takes numbers from any source and makes no network requests of its own.
- Shows missing values and gaps honestly.
- Works in light and dark themes and on a phone.

Built with: React

The code and an installation guide will arrive together. Have a case it should cover? Open an issue, in
English or Turkish.

## License

[Apache License 2.0](LICENSE)

More projects and videos: [yarimbyte](https://github.com/yarimbyte) · [YouTube](https://www.youtube.com/@yarimbyte) · [Instagram](https://www.instagram.com/yarimbyte)
