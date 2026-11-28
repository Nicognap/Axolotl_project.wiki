

Cette page documente les travaux de validation et l'architecture du pont de communication **Mer ↔ Terre** du projet *AXOLOTL v3*, en complément du nœud [`C3_AIS`](https://github.com/Nicognap/Axolotl_project/wiki/%23-%F0%9F%9B%B0%EF%B8%8F-N%C5%93ud-%60C3_AIS%60-%E2%80%94-Balise-GNSS-Autonome-&-Horloge-Ma%C3%AEtre-UTC-(AXOLOTL-v3)).

---

## 1. Synthèse des Choix d'Architecture Validés

### Remplacement du Bluetooth BLE par le Filaire UART (`Companion USB`)
* **Limites du BLE :** Appairage PIN obligatoire (`123456`), mise en veille intempestive et conflits radio sur l'ESP32-C3 mono-radio.
* **Solution UART :** L'usage du firmware officiel **Companion USB** à 115 200 bauds assure un démarrage instantané et sans intervention sur le bus série.

### Synoptique Général Validé (Bord & Terre)
* **Bord (Voilier) :** Le nœud `C3_AIS` transmet les trames GPS en ESP-NOW Unicast vers `C3_Passerelle`, qui relaie les données en série vers `Heltec_Axolotl` (firmware Companion USB).
* **Liaison Longue Portée :** Diffusion LoRa 868 MHz chiffrée (Salon Privé, Canal 1) vers la base à terre (`Heltec_SmartDormoy`), reliée à l'écran domestique CYD (`screen_Axolotl`).

---

## 2. Adressage Matériel & Verrouillage Unicast ESP-NOW

Pour fiabiliser la réception marine avec accusé de réception (**ACK**), les liaisons ESP-NOW sont configurées en **Unicast** strict :

| Nœud | Matériel | Adresse MAC Wi-Fi STA | Rôle sur le Bus ESP-NOW |
| :--- | :--- | :--- | :--- |
| **`C3_AIS`** | ESP32-C3 SuperMini | `e8:3d:c1:8c:66:94` | Émetteur Unicast (1 Hz) |
| **`C3_Passerelle`** | ESP32-C3 SuperMini | `84:c7:bb:ec:39:6c` | Récepteur filtré |
| **`Waveshare_7_1`** | ESP32-S3-Touch-LCD-7 | *À relever à réception* | Future cible principale |

---

## 3. Câblage Filaire Passerelle ↔ `Heltec_Axolotl`

Le raccordement logique en 3.3V s'effectue via 3 fils :
* **Masse (`GND`)** commune aux deux cartes.
* **TX Passerelle → RX Heltec** (`GPIO 21` vers `GPIO 44`).
* **RX Passerelle ← TX Heltec** (`GPIO 20` vers `GPIO 43`).
* *Note de maintenance :* Débrancher les broches TX/RX lors des mises à jour du firmware de la Heltec via son port USB-C (partage avec le pont `CP2102`).

---

## 4. Protocole Série Binaire MeshCore & Chiffrement Privé

* **Encapsulation (`115 200 bps`) :** Les trames suivent la structure binaire officielle (`0x3C` en préfixe, longueur sur 16 bits en Little-Endian, puis commandes telles que `CMD_APP_START` ou `CMD_SEND_CHANNEL_TXT_MSG`).
* **Sécurité :** L'index de canal **`0x01`** est utilisé pour le Salon Privé chiffré, garantissant que les trames GPS (`AXO:...`) reçoivent un acquittement matériel (`RESP_CODE_OK`). Les clés PSK sont stockées localement sur les modules Heltec.

---

## 5. Évolution Prévue : Intégration Domestique CYD (`screen_Axolotl`)

À la réception de l'écran Waveshare 7", la passerelle initiale sera redéployée à domicile pour acheminer les données vers l'afficheur tactile CYD (ESP32-2432S028) via une trame ESP-NOW dédiée (`"AXOM"`).



