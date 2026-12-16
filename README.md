# HTMON — controlador de drybox de filamento (ESP8266)

Firmware original do **HTMON**: um controlador Wi-Fi para drybox/secadora de
filamento com **ESP8266 (Wemos D1 mini)**, sensor de temperatura/umidade
**SHT3x**, display **OLED SSD1306** e um relé que liga/desliga o elemento de
aquecimento (lâmpada ou PTC). Dashboard web com gráfico de histórico, MQTT,
controle automático por faixas e proteção térmica.

Projeto originalmente publicado com as peças no
[Thingiverse 5197205](https://www.thingiverse.com/thing:5197205).

## Funcionalidades

- Leitura de temperatura e umidade a cada 1 min (SHT3x em `0x44`).
- **Controle automático** por faixas configuráveis: liga/desliga o relé
  (`D3`) conforme `max_temp`, `min_temp`, `max_humity` e `min_humity`.
- **Proteção térmica**: com `T ≥ 60 °C` (`THERMAL_PROTECTION`), corta o relé,
  mostra `THERMAL SHUTDOWN` no OLED e trava com o aquecimento desligado.
- **Dashboard web** com gráfico em Chart.js (720 pontos de histórico, 1/min),
  botão de ligar/desligar e páginas `/config` e `/now`.
- **MQTT**: publica `HTMON/IP`, `HTMON/TEMPERATURE` e `HTMON/HUMIDITY`
  a cada minuto (ou ao reconectar).
- **WiFiManager** (portal cativo), mDNS/LLMNR/NBNS/SSDP e **OTA** em `/update`.
- EEPROM com assinatura `'J'` para configuração.

## Hardware

| Componente | Pino / endereço |
|---|---|
| Placa | Wemos D1 mini (ESP8266) — env `d1_mini` |
| SHT3x | I²C, `0x44` (`WEMOS_SHT3X`) |
| OLED SSD1306 128×64 | I²C, `0x3C` |
| Relé / SSR | `D3` (`RELAY_PIN`) |
| Display | driver `SSD1306Wire` (Adafruit/ThingPulse) + `OLEDDisplayUi` |

## Modelos 3D

![Peças modeladas no FreeCAD](docs/pecas.png)

Peças em `models/` (FreeCAD): `plate.FCStd`, `plate-support.FCStd`,
`plate-hole.FCStd`, `plate-pfte.FCStd`, `lamp-plate.FCStd` e
`lamp-support.FCStd`. São os suportes/placas para montar o sensor, o OLED e o
conjunto de lâmpada no drybox.

## Build

```bash
~/.platformio/penv/bin/pio run -t upload
```

Ambiente `d1_mini` (`espressif8266`, Arduino, LittleFS). Bibliotecas:
WiFiManager, ThingPulse OLED, WEMOS SHT3x, ESP_EEPROM, SSDP_esp8266 e
PubSubClient. O build gera `include/version.h` e `firmware.bin.gz`.

## Licença

GPL-3.0 — veja [`COPYING`](COPYING). © JMGK 2021–2022.
