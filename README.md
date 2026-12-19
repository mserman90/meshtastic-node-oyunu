# MeshCraft Lab — Meshtastic Node Mühendisliği & RF Saha Simülatörü

Off-grid acil durum ve arazi haberleşme ağı için **Meshtastic LoRa** düğümü tasarlama, fiziksel montaj, yapılandırma ve saha simülasyonu uygulaması.

🌐 **Canlı Uygulama (GitHub Pages):** https://mserman90.github.io/meshtastic-node-oyunu/

## Özellikler

- **1A. Malzeme Seçimi (BOM) & 7 Görevli Bütçe Modu:** 3 yıldızlı (`★/★★/★★★`) başarı sistemi, bütçe ve ağırlık kısıtları, 25 bileşen ürün görseli (`RAK4631`, `Seeed Xiao nRF52840`, `Heltec V3`, `LilyGO T-Beam`, `Station G2`, `Fiberglass / Gizont / Yagi` antenler, `LiFePO4 + 5W Solar`, `MAX-M10S GPS`, `IP67 / Alüminyum` kasalar).
- **1B. Adım Adım Fiziksel Tezgâh Montajı & NanoVNA-H4 SWR Ölçeri:**
  - Canlı SVG montaj tezgâhı ve *"Önce Anten, En Son Güç"* (PA yanma koruması) kuralı
  - `U.FL → SMA` vs `RP-SMA`, koaksiyel kablo kaybı (`Pigtail`, `RG58`, `LMR-400`), bütil bant ve silika jel sızdırmazlığı
  - Harici GPS için `UART TX ↔ RX` çapraz kablolama, JST pil polaritesi multimetre doğrulaması ve `LiFePO4 3.65V MPPT`
  - 800–950 MHz canlı **NanoVNA-H4 SWR** grafiği
- **2. Firmware, Frequency Slot, Airtime/Duty Cycle & Web Serial:**
  - `EU_868` bölge, `LongFast / LongModerate / LongSlow / ShortTurbo` preset, `Hop Limit`, `Frequency Slot (0–8)`, `Channel Hash (0x..)` ve röle uyumsuzluğu hata ayıklama
  - Gerçek Semtech SX1262 hassasiyeti, Hava Süresi (`ToA`), `EU_868 %10 Duty Cycle` ve Kanal Doluluğu (`ChUtil %`)
  - Kopyalanabilir `meshtastic --set ...` CLI komutu ve salt okunur **Web Serial API** USB cihaz okuyucu
- **3. İnteraktif 7 Düğümlü Mesh, Çevrimiçi Harita (Beta) & 72 Saatlik Kış/Solar Simülasyonu:**
  - 7 düğümlü mesh flood routing & paket çarpışması, `1.5m–20m` anten direği (`AGL`), **1. Fresnel Bölgesi kırınımı** ve Yagi azimut hizalama
  - Tembel yüklemeli **Leaflet + Open-Meteo SRTM** Türkiye tepe rotaları (*Çamlıca*, *Elmadağ*, *Yamanlar*, *Uludağ*) ve $k=4/3$ Dünya eğriliği
  - Yaz / Ilıman / Kış (`-10°C`) **72 saatlik batarya & solar şarj grafiği**
  - Çift dilli (**TR / EN**) arayüz, 40+ mühendislik tooltipi, sözlük ve kök neden düzeltici öneriler

## 🙏 Teşekkür / Acknowledgements

Meshtastic topluluğuna, bilgi paylaşımına ve açık kaynak ekosistemine katkılarından dolayı teşekkürler:

- **TA Mesh Topluluğu:** https://tamesh.org
- **Purgatoria (GitHub):** https://github.com/Purgatoria
- **Meshtastic Resmi Projesi:** https://meshtastic.org
- **Purg:** https://purg.tr
