<div align="center">

<img src="assets/logo.png" width="160" alt="ARIANNA">

# ARIANNA

![Versione](https://img.shields.io/badge/versione-1.2.2-c0392b) ![Sistemi](https://img.shields.io/badge/Linux_·_Windows-0078d4) ![Licenza](https://img.shields.io/badge/Licenza-MIT-blue)

[![Scarica il .deb](https://img.shields.io/badge/⬇_Scarica-rp--arianna__1.2.2__all.deb-c0392b?style=for-the-badge&logo=debian&logoColor=white)](https://github.com/Redpenguin67/ARIANNA/releases/download/v1.2.2/rp-arianna_1.2.2_all.deb)

</div>

---

## 🎯 A cosa serve

**Il filo di Arianna: come nel labirinto del mito, dipana il percorso dei tuoi pacchetti hop dopo hop, fino all'uscita.**

## ✨ Che cosa fa

- 🧵 **Traceroute dal vivo:** `traceroute` / `tracepath` (su Windows `tracert`), IPv4 e IPv6, con il log in tempo reale; si ferma da solo dopo troppi hop senza risposta.
- 📍 **Nodi dove stanno davvero:** la città dei router da RIPE IPmap, provider, AS e gli altri IP da ip-api.com, con una cache locale; nel dettaglio di ogni nodo c'è la fonte della posizione.
- ⚠️ **Avvisi onesti:** segnala gli IP anycast e le posizioni incompatibili con i tempi di risposta, spiegando il perché.
- 🗺️ **Mappa 2D e globo 3D:** tour animato degli hop, tratto evidenziato e dettaglio di ogni nodo (latenze, città, ISP, AS, DNS inverso).
- 🏁 **Parte da te:** il percorso comincia dal tuo IP pubblico; gli hop della rete locale restano nella lista come «privati».
- 💾 **Esportazioni:** CSV, JSON e immagine PNG.
- 🦅 **Dentro GRIFONE:** in modalità incorporata la mappa e la catena dei nodi diventano finestre di GRIFONE, con il tasto destro per usare un hop come bersaglio.
- 🐧 **Red Penguin Software:** tema giorno/notte comune, Credits, chiave ArcGIS facoltativa da IGLOO, importa/esporta dei parametri; nelle macchine virtuali la mappa si disegna da sola in software.

## Cosa serve

- Debian 13, LMDE 7 o derivate; le dipendenze (PyQt6, Qt WebEngine, requests, traceroute) le installa apt.
- Connessione a internet per la posizione dei nodi e per le mappe; il globo 3D si scarica al primo uso.
- Facoltativa: una chiave ArcGIS, inserita in IGLOO, per i servizi ufficiali Esri.

## Installazione

```bash
sudo apt install ./rp-arianna_*_all.deb
rp-arianna        # oppure: menu › Red Penguin Software › ARIANNA
```

Su Windows: setup `.exe` nella stessa Release, quando c'è.

## Uso lecito

Diagnostica di rete, studio e verifiche su sistemi propri o autorizzati. Le posizioni sono affidabili a livello di città o di paese, non di edificio. Software fornito «così com'è».

## ⬇️ Scarica

Versione **1.2.2** · 🐧 Linux · 🪟 Windows (setup.exe)

| File | Che cos'è |
|---|---|
| [`rp-arianna_1.2.2_all.deb`](https://github.com/Redpenguin67/ARIANNA/releases/download/v1.2.2/rp-arianna_1.2.2_all.deb) | 📦 Pacchetto per Linux |
| [`ARIANNA-1.2.2-setup.exe`](https://github.com/Redpenguin67/ARIANNA/releases/download/v1.2.2/ARIANNA-1.2.2-setup.exe) | 🪟 Setup per Windows |
| [`ARIANNA_v1.2.2_Scheda.pdf`](https://github.com/Redpenguin67/ARIANNA/releases/download/v1.2.2/ARIANNA_v1.2.2_Scheda.pdf) | 📄 Scheda |
| [`ARIANNA_v1.2.2_Manuale_Operativo.pdf`](https://github.com/Redpenguin67/ARIANNA/releases/download/v1.2.2/ARIANNA_v1.2.2_Manuale_Operativo.pdf) | 📘 Manuale operativo |
| [`ARIANNA_Credits.pdf`](https://github.com/Redpenguin67/ARIANNA/releases/download/v1.2.2/ARIANNA_Credits.pdf) | 🏷️ Credits |

Tutti i file sono anche nella [Release v1.2.2](https://github.com/Redpenguin67/ARIANNA/releases/tag/v1.2.2); la versione precedente è fra le [Release](https://github.com/Redpenguin67/ARIANNA/releases).

## 🚀 Installazione su Linux

Scarica i file nella stessa cartella, apri un terminale lì e installa:
```bash
sudo apt install ./rp-arianna_1.2.2_all.deb
```
Lo trovi nel menu principale, categoria **Red Penguin Software**, o con il comando `rp-arianna`. Si installa sopra la versione precedente: i parametri restano. I documenti sono anche in `/usr/share/doc/rp-arianna/`.

Se la cartella è nella tua home, alla fine apt può scrivere «Lo scaricamento è eseguito come root, ma non in una sandbox…»: è solo un avviso, l'installazione è completa.

## 🪟 Windows

Scarica [`ARIANNA-1.2.2-setup.exe`](https://github.com/Redpenguin67/ARIANNA/releases/download/v1.2.2/ARIANNA-1.2.2-setup.exe) e avvialo: installa il programma con il suo menu Start; si disinstalla dal Pannello di controllo. Provato su Windows 11.

> [!IMPORTANT]
> **Avviso dell'antivirus.** Alcuni motori antivirus possono segnalare il `setup.exe` o il programma installato
> come sospetti. Sono **falsi positivi**: una reazione frequente ai programmi Python trasformati in eseguibile e
> **non firmati digitalmente**. Confronta l'impronta SHA-256 qui sotto e guarda il referto pubblico di VirusTotal.

| File | SHA-256 | VirusTotal |
|---|---|---|
| `ARIANNA-1.2.2-setup.exe` | `9d69aa32ecd9e234d1251e7ac7ceb730377792eeb5948127700f34b90aa5815d` | [Referto](https://www.virustotal.com/gui/file/9d69aa32ecd9e234d1251e7ac7ceb730377792eeb5948127700f34b90aa5815d) |

- **PowerShell:** `Get-FileHash .\ARIANNA-1.2.2-setup.exe -Algorithm SHA256`
- Al primo avvio Windows può mostrare *«Windows ha protetto il PC»* (SmartScreen) perché il file non è firmato: verificata l'impronta, scegli **Ulteriori informazioni → Esegui comunque**.

## 🔎 Impronte SHA-256

```
8aa475b5ba85b29fed3781ee6fb959603230571e39fdc9645cc79ff316b92b9f  rp-arianna_1.2.2_all.deb
9d69aa32ecd9e234d1251e7ac7ceb730377792eeb5948127700f34b90aa5815d  ARIANNA-1.2.2-setup.exe
```
Su Linux: `sha256sum <nome del file>`. Ogni nuova versione ha impronte diverse: confronta sempre con questa pagina.

## ⚖️ Uso lecito

> [!WARNING]
> Usa questo programma solo su sistemi, reti e dati di cui sei responsabile o per cui hai un'autorizzazione scritta. L'autore declina ogni responsabilità per un uso non corretto o illegale del software.

---

<div align="center">

⬅️ **[Torna a Red Penguin Software](https://redpenguin67.github.io/)**

<sub>Powered by Red-Penguin 🐧 · licenza MIT · <a href="mailto:IamRedPenguin@proton.me">IamRedPenguin@proton.me</a></sub>

</div>
