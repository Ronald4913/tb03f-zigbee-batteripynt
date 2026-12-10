# TB-03F Zigbee batteripynt 🎄🚂

Gør batteridrevet julepynt (juletog, LED-pynt, lyskæder osv.) styrbart fra Home Assistant via Zigbee2MQTT – **uden at tømme batterierne**.

> 🇬🇧 *English summary at the bottom.*

## Hvorfor?

RF-modtagere og ESP32/ESP8266 bruger alt for meget strøm i standby. Deep sleep hjælper på strømmen, men så reagerer enheden ikke på automatiseringer.

**TB-03F** er et billigt modul (~10 kr.) fra Ai-Thinker med en **Telink TLSR8253**-chip. Flashet med [romasku/tuya-zigbee-switch](https://github.com/romasku/tuya-zigbee-switch) kører det som Zigbee *sleepy end device*:

- sover dybt (ca. 1–2 µA)
- vågner hvert 2. sekund og spørger sin Zigbee-router, om der er nye kommandoer
- reagerer derfor inden for ~2 sek.
- beregnet gennemsnitsforbrug: **ca. 10–30 µA** (ikke målt – bidrag gerne med målinger!)

## Indhold

| Fil | Beskrivelse |
|---|---|
| `firmware/TB03F-juletog-1.1.3.bin` | Fuld firmware til wire-flashing (TB-03F / TLSR8253F512) |
| `firmware/SHA256SUMS` | Checksum |
| `zigbee2mqtt/tb03f_juletog.js` | External converter til Zigbee2MQTT |
| `homeassistant/juletog_automation.yaml` | Eksempel-automatisering (juletog ved bevægelse) |

## Stykliste pr. enhed

- 1× TB-03F modul (ikke TB-03F-KIT)
- 1× AO3400 N-kanal MOSFET (SOT-23)
- 1× lille trykknap (parring/nulstilling)
- 1× 1N5819 Schottky-diode (beskyttelse mod omvendte batterier – stærkt anbefalet, se nedenfor)
- Ved 4 batterier eller flere: MCP1702-3302E LDO + 2× 1 µF keramisk kondensator
- 100 µF kondensator over 3V3/GND tæt ved modulet (valgfrit – anbefalet ved pynt med motor)
- Én gang: USB-UART adapter der kan køre **3,3 V** (CP2102, CH340, FT232 …)

## Pinout (de ben der bruges)

| TB-03F ben | Funktion | Forbindes til |
|---|---|---|
| 1 | RST | (kun ved flashing) RTS på USB-UART |
| 3 | SWS | (kun ved flashing) TX på USB-UART |
| 8 | 3V3 | Strøm ind (via 1N5819-dioden) |
| 11 | PC2 | MOSFET gate |
| 13 | PB5 | **Uforbundet** – bruges internt til batterimåling |
| 15 | GND | Batteri minus |
| 16 | PD2 | Trykknap til GND |

Tjek Ai-Thinkers datablad for TB-03F, så du tæller benene rigtigt.

## 1. Flashing

| USB-UART | TB-03F |
|---|---|
| 3V3 | ben 8 |
| GND | ben 15 |
| TX | ben 3 (SWS) |
| RTS | ben 1 (RST) |

⚠️ **3,3 V – ikke 5 V!** Har adapteren ikke RTS, så kortslut RST til GND et øjeblik, når flasheren starter.

1. Åbn pvvx's web-flasher i Chrome/Edge: <https://pvvx.github.io/ATC_MiThermometer/USBCOMFlashTx.html>
2. Baud **1500000** → *Open* → vælg porten
3. Valgfrit: tag backup af original firmware med *Read*
4. Vælg `TB03F-juletog-1.1.3.bin`
5. *Erase All Flash* → vent
6. *Write to Flash* → vent

## 2. Forbindelser i pynten

MOSFET'en sidder på **minus-siden** (low-side):

```
Batteri + ─┬───────────── Pynt +
           └─[1N5819 >|]── TB-03F ben 8 (3V3)   (stregen mod modulet)
                          Pynt − ── Drain (AO3400 ben 3)
TB-03F ben 11 ──────────────────── Gate  (AO3400 ben 1)
Batteri − ─┬───────────── Source (AO3400 ben 2)
           └── TB-03F ben 15 (GND)
TB-03F ben 16 ── [knap] ── GND
```

⚠️ **Ingen 100 kΩ pulldown på gaten.** Når modulet sover, holdes udgangen kun høj af en intern 1 MΩ pull-up. Brug 10 MΩ eller ingen.

⚠️ **Ikke MOSFET'en på plus-siden.** En N-MOSFET kan ikke tænde der, og pynten kører svagt hele tiden gennem den indbyggede diode.

### Beskyttelse mod omvendte batterier (anbefalet)

TB-03F tåler **ikke** omvendt polaritet – selv 2×AA vendt forkert kan ødelægge den. Sæt derfor en **1N5819 Schottky-diode** i serie med modulets plus:

- Batteri + → 1N5819 → TB-03F ben 8
- **Stregen (katoden) vender mod modulet**
- Modulet trækker så lidt strøm, at spændingsfaldet kun er ca. 0,1–0,2 V – 2×AA fungerer fint
- Pyntens plus går stadig **direkte** til batteri + (før dioden)
- Batteriprocenten vises en anelse lavere, fordi den måles efter dioden
- Ved 3×AA (tap fra de 2 nederste celler) sidder dioden i tap-ledningen; ved LDO sidder den foran LDO'en

Vendes batterierne forkert, spærrer dioden, og modulet er beskyttet. LED-pynt lyser bare ikke (LED'erne spærrer selv) – en god indikator for, at batterierne sidder forkert.

⚠️ **Pynt med motor:** Ved omvendte batterier leder MOSFET'ens indbyggede diode baglæns ud til pynten. Har motoren en flyback-diode direkte over sig, kan batterierne blive kortsluttet gennem de to dioder. Det gælder dog også for den originale pynt uden styring. Vil du være helt sikker, kan en **AO3401** P-MOSFET i plus-ledningen (drain mod batteri, source mod kredsløb, gate til GND) beskytte hele kredsløbet med næsten intet spændingsfald.

> Testet: 1N5819 på plus til ben 8 – modulet kører normalt og kan styres fra Z2M.

### Strøm til modulet

| Batterier | Løsning |
|---|---|
| 2× AA/AAA (3 V) | Via 1N5819 til ben 8 (+), direkte til ben 15 (−) |
| 3× AA/AAA (4,5 V) | Tag modulets strøm fra de **2 nederste celler** (minus-enden): GND på batteri −, 3V3 fra samlingen mellem celle 2 og 3. Pynten får stadig 4,5 V gennem MOSFET'en. Ekstra træk på de 2 celler er ubetydeligt (~15 mAh/md). |
| 4× AA eller mere | MCP1702-3302E LDO (op til 13,2 V, ~2 µA egetforbrug) med 1 µF på ind- og udgang |
| Knapcelle (CR2032) | ❌ Duer ikke – kan ikke levere strømtoppene |

💡 Pynt med indbygget timer/programknap: sæt pyntens egen kontakt på "tændt" og lad MOSFET'en afbryde strømmen.

## 3. Zigbee2MQTT

1. Læg `zigbee2mqtt/tb03f_juletog.js` i Z2M's mappe `external_converters` og genstart Z2M.
2. *Permit join* og sæt strøm på modulet. Det burde parre af sig selv – ellers hold knappen i 2 sek.
3. Enheden dukker op som **TB03F-Juletog** med en on/off-kontakt og batteriprocent. Giv den et navn.
4. ⚠️ **Vigtigt – sæt reaktionstiden ned.** Som standard tjekker den kun hver 2. **minut**.
   Enheden → *Dev konsol* → *Udfør kommando*:
   - Endpoint: `1`
   - Klynge: `genPollCtrl`
   - Kommando: `setLongPollInterval`
   - Payload: `{"newLongPollInterval": 8}` (kvartsekunder → 2 sek.)

   Slå kontakten til/fra lige før, så enheden er vågen. Indstillingen gemmes i modulet.
5. Tjek: læs attributten `longPollInterval` på `genPollCtrl` – den skal vise `8`.

## 4. Test

Mål med multimeter mellem ben 11 og GND: ca. 3 V når tændt, 0 V når slukket.
Test **ikke** med en LED direkte på benet – den svage pull-up kan ikke drive en LED.

## 5. Automatisering

Se [`homeassistant/juletog_automation.yaml`](homeassistant/juletog_automation.yaml). Toget kører 25 sek. ved bevægelse, men kun mellem kl. 15 og 22, når nogen er hjemme, og når det har holdt stille i mindst 45 min. Er det tændt i over 1 min, slukker en sikkerhedsregel det.

## Godt at vide

- Der skal være en Zigbee-**router** i nærheden (lampe/stikdåse på lysnet). Mister den strøm, leder modulet efter en ny og bruger mere strøm imens.
- Batteriprocent rapporteres mindst én gang i timen.
- Samme `.bin` til alle enheder – flash, par, navngiv.
- Rør ikke ved entiteten *Device config* i HA – den indeholder pin-opsætningen.
- Firmware-version vises som `-1` i Z2M – det er kosmetisk.

## Teknisk: hvordan firmwaren er lavet

Firmwaren er romasku's færdigbyggede end-device-firmware `REMOTE_HOBEIAN_TS0044_END_DEVICE` (v1.1.3, TLSR8253F512), hvor kun standard-konfigurationsstrengen er udskiftet (61 bytes, ingen checksum i Telink-.bin):

```
tb03fjul;TS0001-TB03F;BD2u;RC2;BTB5;
```

- `BD2u` – knap på PD2 med pull-up (langt tryk = nulstil/parring)
- `RC2` – relæ/udgang på PC2
- `BTB5` – batteritilstand (deep sleep + batterimåling), PB5

Vil du bruge andre ben, kan du bygge selv fra [romasku/tuya-zigbee-switch](https://github.com/romasku/tuya-zigbee-switch) med `CONFIG_STR`, eller ændre konfigurationsstrengen.

## Kredit og licens

- Firmware: [romasku/tuya-zigbee-switch](https://github.com/romasku/tuya-zigbee-switch) – se `LICENSE-tuya-zigbee-switch`. Al ære for firmwaren går til romasku og bidragyderne.
- Flasher: [pvvx](https://github.com/pvvx)
- Dette repo: opskrift, konfiguration og converter. Brug på eget ansvar.

---

## 🇬🇧 English summary

Battery-powered Christmas decorations controlled from Home Assistant via Zigbee2MQTT with very low standby current. An Ai-Thinker **TB-03F** (Telink TLSR8253) runs romasku's tuya-zigbee-switch firmware as a Zigbee sleepy end device (polls every 2 s, estimated 10–30 µA average) and switches the decoration through an **AO3400** low-side N-MOSFET.

- Flash `firmware/TB03F-juletog-1.1.3.bin` with pvvx's web flasher (USB-UART at 3.3 V, TX → SWS).
- Reverse-polarity protection: 1N5819 Schottky in series from battery + to pin 8 (cathode/stripe towards the module).
- Wiring: gate → pin 11 (PC2), source → battery −, drain → load −, button pin 16 (PD2) → GND, pin 13 (PB5) unconnected. No 100 kΩ gate pulldown (output is held by a 1 MΩ internal pull-up while sleeping).
- Add `zigbee2mqtt/tb03f_juletog.js` as an external converter.
- **Important:** send `genPollCtrl.setLongPollInterval` `{"newLongPollInterval": 8}` from the Z2M dev console – default long poll is 2 minutes.
