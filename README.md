# FTTH Link Loss Calculator

Estimate the optical power budget of a fibre link and check whether the receiver gets enough light.

🔗 **Live tool:** <https://firstfiber-technologies.github.io/fiber-loss-calculator/>

Built by [FirstFiber Technologies](https://firstfibertech.com/) — OTDR & FTTH equipment manufacturer.

## What it calculates

```
total loss   = length × attenuation
             + splices × splice loss
             + connectors × connector loss
             + splitter loss
             + other loss
             + design margin

received power = transmitter power − total loss
margin         = received power − receiver sensitivity
```

The page reports **PASS / MARGINAL / FAIL** and a per-component loss breakdown.

## Inputs

- Transmitter output power (dBm) and receiver sensitivity (dBm)
- Wavelength (1310 / 1490 / 1550 nm) with typical attenuation presets
- Fibre length (km) and attenuation (dB/km)
- Number and loss of fusion splices
- Number and loss of connectors
- Splitter ratio (1×2 … 1×64) or custom loss
- Other loss and design margin

## Presets

GPON Class B+ · XGS-PON · point-to-point 10G · FTTH 1×32

## Typical values used by the presets

| Element | Typical loss |
|---|---|
| Fibre 1310 nm | ≈ 0.35 dB/km |
| Fibre 1490 nm | ≈ 0.25 dB/km |
| Fibre 1550 nm | ≈ 0.20 dB/km |
| Fusion splice | 0.05 – 0.10 dB |
| Connector | 0.20 – 0.30 dB |
| 1×2 splitter | 3.5 dB |
| 1×4 splitter | 7.2 dB |
| 1×8 splitter | 10.5 dB |
| 1×16 splitter | 13.6 dB |
| 1×32 splitter | 16.5 dB |
| 1×64 splitter | 20.5 dB |

## Privacy

Everything runs in the browser — single static HTML file, no backend, no tracking.

## Related tools

- [SOR Reader — OTDR .sor trace viewer](https://firstfiber-technologies.github.io/otdr/)

## License

MIT — see [LICENSE](LICENSE).
