# Meshtastic Node Hazırlama Oyunu

Off-grid acil durum haberleşme ağı için Meshtastic düğümü tasarlama, fiziksel montaj, yapılandırma ve saha simülasyonu oyunu.

## Özellikler

- **1A. Malzeme Seçimi (BOM) & Görev/Bütçe Modu:** 5 farklı görev (*Serbest Mod*, *Şehir İçi Acil*, *Dağ Solar Röle*, *Deprem Çantası*, *Vadi Köprüsü 14 km*), bütçe ve ağırlık kısıtları, gerçekçi Meshtastic bileşenleri (`RAK4631`, `Seeed Xiao nRF52840`, `Heltec V3`, `LilyGO T-Beam`, `Station G2`, `Fiberglass / Gizont / Yagi` antenler, `LiFePO4 + 5W Solar`, `MAX-M10S GPS`, `IP67 / Alüminyum` kasalar).
- **1B. Adım Adım Fiziksel Tezgâh Montajı & NanoVNA-H4 SWR Ölçeri:**
  - Canlı SVG montaj tezgâhı ve *"Önce Anten, En Son Güç"* (PA yanma koruması) kuralı
  - `U.FL → SMA` vs `RP-SMA` konnektör farkı, koaksiyel kablo kaybı (`Pigtail`, `RG58`, `LMR-400`), bütil bant ve silika jel sızdırmazlığı
  - Harici GPS için `UART TX ↔ RX` çapraz kablolama, JST pil polaritesi multimetre doğrulaması ve `LiFePO4 3.65V MPPT` kontrolü
  - 800–950 MHz canlı **NanoVNA-H4 SWR** grafiği
- **2. Firmware, Airtime/Duty Cycle & Gerçek CLI:**
  - `EU_868` bölge, `LongFast / LongModerate / LongSlow / ShortTurbo` preset, `Hop Limit`, `GPS yayın aralığı` ve `BT/Wi-Fi` güç tasarrufu
  - Gerçek Semtech SX1262 hassasiyeti, Hava Süresi (`ToA`), `EU_868 %10 Duty Cycle` ve Kanal Doluluğu (`ChUtil %`)
  - Kopyalanabilir gerçek `meshtastic --set ...` CLI komutu
- **3. İnteraktif Saha Testi, Fresnel Kesiti & 72 Saatlik Kış/Solar Simülasyonu:**
  - Haritada sürüklenebilir düğüm konumu, `1.5m–20m` anten direği yüksekliği (`AGL`), gerçekçi **1. Fresnel Bölgesi kırınımı** ve Yagi azimut hizalama
  - Yaz / Ilıman / Kış (`-10°C`) sıcaklık ve güneşlenme etkisiyle **72 saatlik batarya & solar şarj grafiği**
