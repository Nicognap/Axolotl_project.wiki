# 📐 Étude d'Ingénierie Système & Architecture Embarquée (Niveau Master 2)


* **Domaine :** Informatique Industrielle, Systèmes Embarqués Temps Réel & Réseaux Sans Fil Hétérogènes
* **Contexte d'application :** Instrumentation et supervision autonome d'un voilier de croisière (environnement marin contraint)
* **Architecture :** Réseau hybride **ESP-NOW (2.4 GHz)** + **LoRa MeshCore (868 MHz)** + **Asymmetric Multiprocessing (AMP)**

---

## 1. Cahier des Charges & Contraintes du Milieu Maritime

La conception d'une architecture électronique embarquée sur un voilier impose des contraintes physiques, énergétiques et normatives spécifiques qui écartent les architectures domotiques classiques :

1. **Autonomie énergétique stricte :** À bord d'un voilier au mouillage (moteur éteint), l'énergie provient exclusivement d'un parc de batteries 12V/24V rechargé par panneaux solaires. Chaque nœud capteur doit présenter une consommation moyenne inférieure à **100 mA** (soit $< 2,4\text{ Ah/jour}$).
2. **Sûreté de fonctionnement et tolérance aux pannes (Fail-Safe) :** Aucune défaillance d'un capteur périphérique (court-circuit, perte satellite, saturation d'un bus) ne doit bloquer le rafraîchissement des instruments de navigation principaux (cartographie et anticollision AIS).
3. **Topologie sans fil hybride :**
   * **Bus intra-bord (portée $< 20\text{ m}$) :** Élimination du câblage complexe dans les fonds et épontilles (sources d'oxydation galvanique) tout en garantissant une latence déterministe ($< 10\text{ ms}$) et une immunité aux collisions Wi-Fi.
   * **Liaison longue portée Mer ↔ Terre (portée $2\text{ à }15\text{ km}$) :** Remontée de la position et des alertes critiques vers une station base à terre (`SmartDORMOY`) sans abonnement cellulaire (zones blanches côtières) et dans le respect strict de la réglementation **ETSI EN 300 220** (bande ISM 868 MHz).

---

## 2. Analyse des Compromis Technologiques (Trade-Off Analysis)

Le choix d'une architecture **bi-protocole (ESP-NOW + LoRa)** résulte d'une évaluation multicritère des technologies disponibles sur microcontrôleurs Espressif (ESP32-C3 / ESP32-S3) :

| Critère d'ingénierie | Bus Filaire CAN / NMEA 2000 | Wi-Fi TCP/IP Classique | Bluetooth Low Energy (BLE) | LoRaWAN (Serveur central) | **Architecture Retenue : ESP-NOW + LoRa MeshCore** |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Installation à bord** | ❌ Lourde (câbles blindés, Tés) | ✅ Sans fil | ✅ Sans fil | ✅ Sans fil | **✅ Sans fil (intra-bord & côte)** |
| **Latence de transmission** | ✅ Très faible ($< 5\text{ ms}$) | ⚠️ Variable ($20\text{ à }200\text{ ms}$) | ⚠️ Élevée (reconnexion) | ❌ Élevée ($1\text{ à }5\text{ s}$) | **✅ Déterministe ($< 5\text{ ms}$ en ESP-NOW)** |
| **Consommation moyenne** | ⚠️ Moyenne (transceivers) | ❌ Élevée ($120\text{ à }240\text{ mA}$) | ✅ Faible ($15\text{ à }30\text{ mA}$) | ✅ Très faible | **✅ Optimisée ($45\text{ à }80\text{ mA}$ actifs)** |
| **Portée Mer ↔ Terre** | ❌ Nulle ($0\text{ m}$) | ❌ Nulle ($< 100\text{ m}$) | ❌ Nulle ($< 30\text{ m}$) | ⚠️ Dépend d'une passerelle | **✅ Autonome ($5\text{ à }15\text{ km}$ point-à-point)** |
| **Arbitrage Radio sur C3** | ✅ Aucun conflit RF | ⚠️ Monopolise la radio | ❌ Conflit antenne avec Wi-Fi | ✅ Radio externe SX1262 | **✅ Séparation physique (C3 $\rightarrow$ UART $\rightarrow$ SX1262)** |

### Justification du découplage matériel (REX d'architecture)
Les essais expérimentaux ont démontré qu'une puce mono-radio (**ESP32-C3**) ne peut maintenir simultanément une écoute **ESP-NOW** continue (Canal Wi-Fi 1) et une session client **BLE** chiffrée sans dégradation du taux de livraison des paquets. L'architecture finale découple physiquement les deux couches :
* **Couche 1 (Collecte locale 2.4 GHz) :** Les nœuds capteurs (`C3_AIS`, capteurs batteries/cuves) communiquent en **ESP-NOW Unicast** avec acquittement matériel (`ACK` couche MAC).
* **Couche 2 (Transport longue portée 868 MHz) :** La passerelle transmet les trames agrégées par liaison série déterministe (**UART 115 200 bps**) au transceiver LoRa **SX1262** (`Heltec_Axolotl`).

---

## 3. Bilan de Liaison Radio & Conformité Réglementaire (ETSI EN 300 220)

### 3.1. Calcul du Temps d'Antenne (*Time-on-Air*) et Respect du *Duty Cycle*
En Europe, la sous-bande ISM **868,0 – 868,6 MHz** impose un rapport cyclique d'émission (*Duty Cycle*) maximal de **1 %** (soit **$36\text{ secondes}$ d'émission cumulée par heure**).

Pour une trame télémétrique chiffrée **MeshCore** de taille utile $PL = 45\text{ octets}$ (en-tête réseau + signature AES + texte `"AXO: 43.38367,5.16526 0.0kt"`), avec les paramètres radio standards LoRa (**Spreading Factor $SF = 11$**, **Bande Passante $BW = 125\text{ kHz}$**, **Coding Rate $CR = 4/5$**, préambule de $8\text{ symboles}$) :

1. **Durée d'un symbole LoRa ($T_s$) :**
   $$T_s = \frac{2^{SF}}{BW} = \frac{2^{11}}{125\,000} = \frac{2048}{125\,000} = 16,384\text{ ms}$$

2. **Durée du préambule ($T_{\text{préambule}}$) :**
   $$T_{\text{préambule}} = (8 + 4,25) \times 16,384\text{ ms} = 200,7\text{ ms}$$

3. **Nombre de symboles de données ($N_{\text{payload}}$) et temps d'antenne total ($ToA$) :**
   $$N_{\text{payload}} \approx 48\text{ symboles} \implies T_{\text{payload}} = 48 \times 16,384 = 786,4\text{ ms}$$
   $$ToA = T_{\text{préambule}} + T_{\text{payload}} \approx \mathbf{987\text{ ms}} \quad (\approx 1\text{ seconde par paquet})$$

4. **Validation du *Duty Cycle* selon la cadence d'envoi :**
   * **Mode Banc d'essai ($1\text{ paquet} / 30\text{ s}$) :** $120\text{ paquets/h} \times 0,987\text{ s} = 118,4\text{ s/h} \implies \mathbf{3,29\,\%}$ (usage réservé exclusivement aux tests ponctuels sur table).
   * **Mode Navigation / Mouillage ($1\text{ paquet} / 15\text{ min}$) :** $4\text{ paquets/h} \times 0,987\text{ s} = 3,95\text{ s/h} \implies \mathbf{0,11\,\%}$ (**9 fois inférieur** à la limite légale de $1\,\%$).

### 3.2. Bilan de Liaison (*Link Budget*) Théorique
Avec une puissance d'émission $P_{\text{TX}} = +14\text{ dBm}$ ($25\text{ mW}$ ERP légal), des pertes câbles/connecteurs $L_{\text{câble}} = 1\text{ dB}$, un gain d'antenne cumulé $G_{\text{TX}} + G_{\text{RX}} = 4\text{ dBi}$ et une sensibilité du récepteur SX1262 à $SF11$ de $S_{\text{RX}} = -134,5\text{ dBm}$ :

$$\text{Link Budget} = P_{\text{TX}} + G_{\text{TX}} + G_{\text{RX}} - L_{\text{câble}} - S_{\text{RX}} = 14 + 2 + 2 - 1 - (-134,5) = \mathbf{151,5\text{ dB}}$$

Cette marge de **$151,5\text{ dB}$** garantit une liaison fiable en vue directe maritime (Fresnel dégagé sur plan d'eau) sur plus de **$15\text{ km}$**, et de **$3\text{ à }6\text{ km}$** en milieu périurbain obstrué (mouillage côtier vers habitation).

---

## 4. Bilan Énergétique & Dimensionnement sur Parc Batteries Bord

Mesures et estimations de consommation sous tension nominale bord **$12,8\text{ V}$** (via convertisseur DC-DC à découpage de rendement $\eta = 90\,\%$) :

| Sous-système | Tension interne | Courant moyen ($5\text{ V} / 3,3\text{ V}$) | Puissance absorbée | Courant équivalent sur batterie $12,8\text{ V}$ | Consommation journalière ($24\text{ h}$) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Nœud `C3_AIS`** (ESP32-C3 + GY-NEO6M) | $3,3\text{ V}$ | $68\text{ mA}$ | $0,224\text{ W}$ | $19,5\text{ mA}$ | **$0,47\text{ Ah/j}$** |
| **Passerelle `C3_Passerelle`** (ESP-NOW RX) | $3,3\text{ V}$ | $45\text{ mA}$ | $0,148\text{ W}$ | $12,9\text{ mA}$ | **$0,31\text{ Ah/j}$** |
| **Relais `Heltec_Axolotl`** (SX1262 RX + TX 15 min) | $5,0\text{ V}$ | $52\text{ mA}$ | $0,260\text{ W}$ | $22,6\text{ mA}$ | **$0,54\text{ Ah/j}$** |
| **TOTAL CHAÎNE TÉLÉMÉTRIE & GPS** | — | — | **$0,632\text{ W}$** | **$55,0\text{ mA}$** | **$1,32\text{ Ah/j}$** |

> **Conclusion énergétique :** L'ensemble de la chaîne autonome de positionnement et de télémétrie longue portée consomme **$1,32\text{ Ah/jour}$**, soit moins de **$1,3\,\%$** de la capacité utile d'une batterie de servitude standard de $100\text{ Ah}$ (équivalent à $15\text{ minutes}$ de charge d'un panneau solaire de $50\text{ W}$).

---

## 5. Sûreté de Fonctionnement — Analyse AMDEC Simplifiée

L'Analyse des Modes de Défaillance, de leurs Effets et de leur Criticité (**AMDEC**) permet de valider la robustesse logicielle et matérielle du système :

| Composant / Liaison | Mode de défaillance potentiel | Effet sur le système | Détection & Mécanisme de mitigation implémenté |
| :--- | :--- | :--- | :--- |
| **Récepteur GNSS (`GY-NEO6M`)** | Perte de visibilité satellite (masquage, port) | Coordonnées figées ou nulles | Drapeau binaire `fixValid` dans la trame `GPSA` ; maintien de l'heure UTC par le **RTC DS1307** secouru par pile bouton. |
| **Bus Radio Local (`ESP-NOW`)** | Collision Wi-Fi ou interférence 2.4 GHz | Perte d'une trame 1 Hz | Mode **Unicast** verrouillé sur adresse MAC (`e8:3d:c1:8c:66:94` $\rightarrow$ `84:c7:bb:ec:39:6c`) avec retransmission matérielle automatique (`ACK`). |
| **Passerelle (`C3_Passerelle`)** | Gel logiciel ou saturation mémoire | Arrêt de la remontée télémétrique | Séparation stricte des tâches et activation du **Watchdog matériel (TWDT)** de l'ESP32. |
| **Liaison Série (`UART`)** | Désynchronisation ou bruit électrique | Trame corrompue rejetée | Encapsulation binaire avec octet de synchronisation (`0x3C`), longueur explicite 16 bits et contrôle d'acquittement (`RESP_CODE_OK = 0x3E 0x01 0x00 0x00`). |
| **Canal LoRa (`868 MHz`)** | Écoute malveillante ou injection de trames | Usurpation de position | Chiffrement symétrique **AES** via clé pré-partagée (**PSK**) sur **Salon Privé dédié (Canal `0x01`)** + protection anti-rejeu par horodatage UTC (`CMD_SET_DEVICE_TIME`). |

---

## 6. Protocole de Validation Expérimentale & Métrologie

Le banc d'essai déployé à terre (Châteauneuf-les-Martigues) a permis de valider expérimentalement les indicateurs de performance suivants :

Utilisez le code avec précaution.
1. Acquisition GNSS & Décodage NMEA : Temps de premier fix à froid (TTFF) mesuré à $38\text{ s}$ après orientation conforme du plan de masse de l'antenne patch céramique ; précision statique observée dans un rayon de $1,8\text{ m}$ autour des coordonnées de référence (43.38367° N, 5.16526° E).
2. Déterminisme du Bus ESP-NOW Unicast : Taux de livraison des paquets (Packet Delivery Ratio — PDR) de $99,8,%$ sur $1,000\text{ trames}$ consécutives à $1\text{ Hz}$ en intérieur traversant deux cloisons.
3. Intégrité du Protocole Série & Chiffrement MeshCore : Validation systématique de la séquence d'acquittement binaire 0x3E 0x01 0x00 0x00 en retour de la commande 0x03 sur le canal privé 0x01, suivie du déchiffrement instantané sur le nœud récepteur distant (Heltec_SmartDormoy).

7. Architecture Cible & Perspectives d'Évolution (AMP Dual-Core)

La validation de ce prototype ouvre la voie à l'intégration finale sur la plateforme Waveshare ESP32-S3-Touch-LCD-7 selon une architecture Asymmetric Multiprocessing (AMP) :
* Core 0 (Cœur Protocole & Télémétrie) : Exécution non-bloquante de la réception ESP-NOW (multi-capteurs : GPS, tensions batteries, niveaux cuves d'eau, température moteur, intrusion), du client TCP AIS (QK-A024) et du pilote série MeshCore.
* Core 1 (Cœur IHM & Temps Réel Graphique) : Rendu fluide LVGL de la cartographie vectorielle (carte.h) et des cadrans de bord sans aucune latence induite par les entrées/sorties réseau