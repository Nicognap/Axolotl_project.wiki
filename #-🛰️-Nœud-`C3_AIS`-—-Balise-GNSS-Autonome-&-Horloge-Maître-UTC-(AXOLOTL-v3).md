# 🛰️ Nœud `C3_AIS` — Balise GNSS Autonome & Horloge Maître UTC (AXOLOTL v3)

Ce sous-projet documente l'architecture matérielle, le câblage et le protocole de communication du module **`C3_AIS`**. Intégré à l'écosystème du voilier *AXOLOTL*, ce nœud assure la redondance GNSS (position, vitesse, cap) et la distribution du temps universel (**UTC**) vers les consoles de cockpit (**Waveshare ESP32-S3 7"**) ainsi que la remontée longue portée Terre ↔ Mer via le pont LoRa **MeshCore** (`Heltec_Axolotl` → `Heltec_SmartDormoy`).

---

## 1. Synoptique d'Architecture & Redondance

Le système de navigation repose sur une double source de positionnement pour garantir la sûreté de fonctionnement en mer :
1. **Source Principale (VHF active) :** La VHF fixe **WP250** (équipée de son antenne GPS externe) alimente directement le multiplexeur AIS **Quark-Elec QK-A024** en NMEA 0183 (`4800 bps`), qui diffuse le flux complet (`$GPRMC` + `!AIVDM`) en Wi-Fi TCP (Port 2000).
2. **Source Autonome & Horloge Maître (`C3_AIS`) :** Indépendante de la VHF, cette balise diffuse en continu la position et l'heure UTC sur le bus local **ESP-NOW**. Elle permet de conserver le suivi cartographique VHF éteinte (au mouillage ou en veille) et sert de secours matériel.

```text
[VHF WP250 + Antenne GPS] ──(NMEA 4800 bps)──► [Récepteur AIS QK-A024]
                                                        │
                                            (Wi-Fi TCP Port 2000)
                                                        ▼
[C3_AIS : ESP32-C3 + GY-NEO6M + DS1307] ──(ESP-NOW)──► [Console Waveshare 7" (Core 0)]
                                                        │
                                            (BLE Companion NUS)
                                                        ▼
                                            [Heltec_Axolotl (MeshCore)]
                                                        │
                                                (LoRa 868 MHz)
                                                        ▼
                                            [Heltec_SmartDormoy (Maison)]
```

---

## 2. Matériel & Câblage Validé (`C3_AIS`)

### Nomenclature (BOM)
* **Microcontrôleur :** ESP32-C3 SuperMini (architecture modulaire : une carte dédiée par fonction du bord).
* **Récepteur GNSS :** Module u-blox **GY-NEO6MV2** avec antenne céramique active.
* **Horloge Temps Réel (RTC) :** Module **DS1307** + EEPROM 24C32 (avec pile bouton de sauvegarde) pour le maintien de l'heure UTC lors des démarrages à froid (*Cold Start*).

### Tableau de Brochage (Pinout ESP32-C3 SuperMini)
> **Note matérielle :** Les broches de *strapping* **GPIO 8** (LED intégrée) et **GPIO 9** (bouton Boot) sont volontairement exclues des bus de données pour éviter tout conflit électrique ou blocage au démarrage.

| Périphérique | Broche Module | Broche ESP32-C3 | Protocole / Rôle |
| :--- | :--- | :--- | :--- |
| **Alimentation** | `VCC` (GPS & RTC) | `3V3` | Bus d'alimentation commun 3.3V |
| **Masse** | `GND` (GPS & RTC) | `GND` | Masse commune |
| **RTC DS1307** | `SDA` / `SCL` | `GPIO 6` / `GPIO 7` | Bus **I2C** (Heure UTC de secours & EEPROM) |
| **GPS GY-NEO6M** | `TX` / `RX` | `GPIO 20` / `GPIO 21` | **UART1** (Lecture trames NMEA à **9 600 bps**) |
| **Réserve** | `TX` / `RX` | `GPIO 4` / `GPIO 5` | Port série libre (Extension compas / NMEA) |

---

## 3. Protocole Binaire ESP-NOW (`"GPSA"`)

Les données sont diffusées en mode **Broadcast** (`FF:FF:FF:FF:FF:FF`) sur le **Canal Wi-Fi 1** à une fréquence de **1 Hz** (1 paquet par seconde). 

La structure C++ est compactée (`__attribute__((packed))`, **23 octets**) et pré-formatée à l'échelle **`CARTE_SCALE = 100000`** (`int32_t`) afin d'être directement exploitable par le moteur cartographique `carte.h` des écrans Waveshare 7" sans calcul flottant supplémentaire.

```cpp
typedef struct __attribute__((packed)) {
    uint32_t signature;     // 0x47505341 ("GPSA" en Little-Endian)
    uint8_t  fixValid;      // 1 = Fix satellite valide, 0 = En attente
    uint8_t  satellites;    // Nombre de satellites verrouillés
    int32_t  lat_e5;        // Latitude * 100000 (précision ~1,1 m)
    int32_t  lon_e5;        // Longitude * 100000
    float    sog_knots;     // Vitesse fond (SOG) en nœuds
    float    cog_deg;       // Cap fond (COG) en degrés (0 - 360°)
    uint32_t utc_epoch;     // Timestamp Unix UTC (Synchronisé GPS -> RTC DS1307)
} struct_balise_gps;
```

### Cartographie Octet par Octet

| Offset | Taille | Champ | Type C | Description |
| :--- | :--- | :--- | :--- | :--- |
| `0x00` | 4 octets | `signature` | `uint32_t` | Identifiant de trame `0x47505341` (`"GPSA"`) |
| `0x04` | 1 octet | `fixValid` | `uint8_t` | Validité de la position (`1` = Valide, `0` = Invalide) |
| `0x05` | 1 octet | `satellites` | `uint8_t` | Nombre de satellites GPS captés |
| `0x06` | 4 octets | `lat_e5` | `int32_t` | Latitude WGS84 × 100 000 |
| `0x0A` | 4 octets | `lon_e5` | `int32_t` | Longitude WGS84 × 100 000 |
| `0x0E` | 4 octets | `sog_knots` | `float` | Vitesse fond en nœuds |
| `0x12` | 4 octets | `cog_deg` | `float` | Route fond en degrés vrais |
| `0x16` | 4 octets | `utc_epoch` | `uint32_t` | Horodatage Unix UTC (secondes depuis 1970) |

---

## 4. Passerelle de Test & Remontée MeshCore (`C3_Passerelle`)

En attendant l'intégration finale sur le **Core 0** de la dalle **Waveshare ESP32-S3 7"**, une seconde carte **`C3_Passerelle`** émule le comportement réseau de la console :
1. **Écoute ESP-NOW :** Capte les trames `"GPSA"` sur le canal 1.
2. **Passerelle BLE ponctuelle :** Toutes les **30 secondes**, établit une connexion client Bluetooth Low Energy (bibliothèque `NimBLE`) vers **`Heltec_Axolotl`** via le service série **Nordic UART Service** (`6E400001-B5A3-F393-E0A9-E50E24DCCA9E`), expédie la commande `CMD_SEND_CHANNEL_TXT_MSG` (`0x03`) sur le canal public MeshCore (`0x00`), puis libère immédiatement la connexion BLE.

### Codes Visuels de Diagnostic (LED Bleue `GPIO 8` sur `C3_Passerelle`)

| Séquence LED | Signification |
| :--- | :--- |
| **3 flashs rapides** (au boot) | Initialisation BLE et ESP-NOW réussie |
| **1 flash court** (`60 ms` / sec) | Réception valide d'un paquet `"GPSA"` depuis `C3_AIS` |
| **2 flashs longs** (`150 ms` / 30s) | Envoi BLE réussi vers `Heltec_Axolotl` (relais LoRa déclenché) |
| **5 flashs ultra-rapides** | Erreur BLE (`Heltec_Axolotl` hors de portée ou occupée par un téléphone) |

---

## 5. Dépendances Logicielles (PlatformIO)

```ini
[env:esp32-c3-supermini]
platform = espressif32
board = esp32-c3-devkitm-1
framework = arduino
build_flags = 
    -D ARDUINO_USB_MODE=1
    -D ARDUINO_USB_CDC_ON_BOOT=1
lib_deps = 
    mikalhart/TinyGPSPlus@^1.0.3
    adafruit/RTClib@^2.1.4
    h2zero/NimBLE-Arduino@^1.4.2
```


====================================================================================================
                        ARCHITECTURE GLOBALE SYSTÈME EMBARQUÉ - AXOLOTL v3
====================================================================================================

  [ VOILIER AXOLOTL ]
  +----------------------------------------------------------------------------------------------+

  |                                                                                              |
  |  [VHF WP250 + GPS] ──(NMEA 4800 bps)──► [AIS QK-A024]                                        |
  |                                               │                                              |
  |                                     (Wi-Fi TCP Port 2000)                                    |
  |                                               ▼                                              |
  |  [C3_AIS : e8:3d:c1:8c:66:94]        [Waveshare S3 7"]  ◄──(Cible finale ESP-NOW)──┐         |
  |   ├── GY-NEO6M (UART1 GPIO 20/21)     ├── Core 0 : Réseau & ESP-NOW                │         |
  |   └── RTC DS1307 (I2C GPIO 6/7)       └── Core 1 : Cartographie LVGL               │         |
  |         │                                                                          │         |
  |         └──(ESP-NOW Unicast Canal 1 - Trame "GPSA" 1 Hz)──► [C3_Passerelle : 84:c7:bb:ec:39:6c]

  |                                                                    │                         |
  |                                           (UART 3.3V 115200 bps : GPIO 21->44 / GPIO 20<-43) |
  |                                                                    ▼                         |
  |                                                            [Heltec_Axolotl]                  |
  |                                                            (Companion USB)                   |
  +--------------------------------------------------------------------|-------------------------+
                                                                       │
                                                       (( LoRa 868 MHz - SF11 - 14 dBm ))
                                                       (( Salon Privé Chiffré - Canal 1 ))
                                                                       │
  [ BASE MAISON - SMARTDORMOY ]                                        ▼
  +----------------------------------------------------------------------------------------------+

  |                                                            [Heltec_SmartDormoy]              |
  |                                                             ├──(BLE)──► [Smartphone MeshCore] |
  |                                                             └──(UART)─► [C3_Maison]          |
  |                                                                            │                 |
  |                                                                 (ESP-NOW Trame "AXOM")       |
  |                                                                            ▼                 |
  |                                                                 [Écran CYD 2.8"]             |
  |                                                                 (Screen_meteo -> Axolotl)    |
  +----------------------------------------------------------------------------------------------+
