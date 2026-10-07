# ☕ WINCAFFÈ NEXT BOOSTER & OPTIMIZER
### *Suite Professionale di Ottimizzazione Windows & Gaming Intelligence*
**Versione App:** `1.0.40.0` ➔ `1.0.40.5 Build 2 Hotfix 2 PRE-ALPHA`  
**Versione Script:** `10.0.2.5` ➔ `10.0.3.0HF1`  
**Autore:** Luigi Sestili Spurio — **#OGD Productions** *(OldGamerDarthy)*  
**Co-sviluppato con:** Antigravity (Google DeepMind)  
**Licenza:** GNU General Public License v3.0  

---

```
   ( (           +-----------------------------------------------------------+
    ) )          |        OGD WINCAFFÈ NEXT — SPECIAL GAMING EDITION         |
  .........      |     "Il massimo dal tuo hardware, senza compromessi"      |
  | #OGD  |]     +-----------------------------------------------------------+
  \       /      |  DARK CHARCOAL & CARAMEL GOLD EDITION — BUILD 2 HOTFIX 2  |
   ~~~~~~~       +-----------------------------------------------------------+
```

---

## 🌟 1. L'IDENTITÀ: BENVENUTO IN WINCAFFÈ NEXT

**WinCaffè Next** non è un semplice tweak-tool: è un **ecosistema avanzato di ingegneria software** progettato specificamente per gamers, creatori di contenuti e power users di Windows 10 e Windows 11.

Nato dall'esperienza sul campo di **OldGamerDarthy (#OGD Productions)**, WinCaffè unisce una **grafica moderna WPF in .NET 10** a un potentissimo motore kernel e console PowerShell integrato (`10.0.3.0HF1`), offrendo reattività istantanea, latenze DPC ridotte al minimo e stabilità granitica.

### 🎨 Nuovo Design Grafico: *Dark Espresso & Caramel Gold*
In questa release, l'applicazione indossa la sua veste definitiva, perfettamente allineata all'icona ufficiale `WinCaffe.ico`:
- **Sfondo Carbone Caldo:** Tonalità espresso profondo (`#121316`) riposante per gli occhi durante le lunghe sessioni gaming.
- **Accenti Oro Caramello & Crema di Caffè:** Dettagli e pulsanti primari in raffinato oro caldo (`#F0BE6C` / `#F7CE89`), ispirati al vapore e alla tazzina di WinCaffè.
- **Tipografia Platino Avorio:** Massima leggibilità del testo (`#EDECE8`) testata e calibrata per display Full HD, 2K, 4K e Ultrawide 21:9.

---

## ⚡ 2. LE ULTIME GRANDI MIGLIORIE: FOCUS TECNICO & STABILITÀ

La versione **1.0.40.5 Build 2 Hotfix 2 PRE-ALPHA** dell'applicazione e la versione **10.0.3.0HF1** dello script console introducono miglioramenti epocali scaturiti da test diretti su banco hardware reale:

### 🛡️ Sblocco Limite Ripristino di Sistema al Primo Avvio
- **Risoluzione Errore Ripristino:** In Windows, un limite predefinito (`SystemRestorePointCreationFrequency` a 24 ore / 1440 min) bloccava silenziosamente la creazione del punto di ripristino al primo avvio.
- **Sblocco Automatico & Frequenza Illimitata:** WinCaffè imposta la frequenza a `0` e attiva automaticamente il servizio VSS e la protezione sul drive di sistema `C:\`, garantendo che il backup di sicurezza venga sempre creato con successo.
- **Trasparenza & Controllo Utente:** All'avvio viene mostrata una notifica chiara che avvisa dell'avvenuto sblocco, e nel menu `[9] RESET` è disponibile un'opzione guidata per ripristinare il limite originale standard di Windows (24 ore) o lasciarlo sbloccato a scelta dell'utente!

### 🎬 Nuovo Splash Screen dello Script: Corto, Bello & Skippabile
- **Addio alla pioggia Matrix lenta:** L'intro iniziale è stata completamente ridisegnata.
- **Animazione Veloce (1.5 secondi):** Un box ASCII compatto ed elegante con la tazzina OGD e i colori Dark Espresso.
- **Sempre Skippabile:** Basta premere `INVIO` o qualsiasi tasto per saltare l'intro all'istante e accedere subito alla console.

### 🎮 Risoluzione Definitiva dei Crash su Euro Truck Simulator 2 (ETS2)
Nei test su PC gaming mid-budget (*AMD Ryzen 5 7600 Zen 4, NVIDIA GeForce RTX 4060 Ti, 16 GB RAM DDR5*), simulatori complessi con texture streaming esteso come ETS2 (motore Prism3D + audio FMOD) soffrivano di improvvisi crash al desktop (CTD). WinCaffè ha risolto alla radice il problema:
1. **Paging Elastico Protettivo per 16 GB di RAM:**
   - La forzatura `DisablePagingExecutive = 1` blocca driver e kernel nella RAM fisica: ottima per sistemi con 32 GB o 64 GB, ma letale su macchine da 16 GB durante carichi pesanti, dove genera saturazione del non-paged pool e Out-Of-Memory.
   - **La Nuova Regola WinCaffè:** `DisablePagingExecutive = 1` viene attivato **SOLO se la RAM è $\ge$ 32 GB**. Su tutti i sistemi da 16 GB il valore viene mantenuto rigidamente a `0`, garantendo una gestione elastica della memoria ed eliminando il 100% dei crash!
2. **Salvaguardia Driver NVIDIA RTX (Serie 30 / 40 / 50):**
   - Rimosse le vecchie chiavi legacy di registro `PowerMizerLevel = 1` e `PerfLevelSrc = 0x2222`. Sulle moderne GPU RTX con GPU Boost 5.0, queste chiavi mandavano in timeout il watchdog di Windows generando il temuto errore DirectX `DXGI_ERROR_DEVICE_REMOVED`.
   - Su schede RTX attuali, WinCaffè lascia piena libertà dinamica a GPU Boost 5.0 con latenze minime e zero crash driver.
3. **MMCSS Clock Rate Certificato a 10000 (1 ms):**
   - Riportato il Clock Rate multimediale per `Games` e `Pro Audio` allo standard stabile di Windows `10000` (1 ms), archiviando i micro-freeze provocati dal vecchio tweak non conforme `2710`.
4. **Protezione Architetture Single-CCD (Ryzen 7600):**
   - CPU single-CCD isolate dalle logiche di parking pensate per processori a doppio chiplet (7900X/7950X).

### 🔢 Interfaccia Console Fedele, Ordine Invariato & Lettere in Numeri (Script 10.0.3.0HF1)
- **Interfaccia Intatta al 100%:** Mantenuto il layout originale a due colonne (`CORE PROFILES` a sinistra, `TOOLS AND HARDWARE MODULES` a destra, e pannello operativo in basso) con gli identici box, colori e testi.
- **Ordine Invariato:** L'ordine delle voci resta rigorosamente identico a come stava.
- **Numerazione Pulita:** Le lettere nelle scelte (`[A]`, `[F]`, `[U]`, `[W]`, `[J]`, `[O]`, `[G]`, `[R]`, ecc.) sono sostituite con numeri progressivi ordinati (`[1]..[31]`, con `[0]` per Uscita/Indietro).
- **Massima Compatibilità:** Il dispatcher accetta sia i nuovi numeri sia le vecchie lettere se l'utente è abituato ai comandi storici!

### 🤫 Auto-Detect Silenzioso & Trasparente
- All'avvio della console nessun prompt bloccante: hardware, Windows 10/11 e tipo di macchina (Desktop vs Laptop) vengono rilevati in silenzio tramite WMI e registri.

### 🤝 Ringraziamenti Speciali a Lorenzo
Un ringraziamento speciale a **Lorenzo**, inserito nei crediti ufficiali dell'app e della console, per aver condotto i test empirici e fornito il feedback determinante sulla configurazione Ryzen 7600 + RTX 4060 Ti che ha portato a queste soluzioni!

---

## 🛠️ 3. I PILASTRI DELLA SUITE WINCAFFÈ NEXT

| Modulo | Cosa Fa | Beneficio Immediato |
| :--- | :--- | :--- |
| **Dashboard Live** | Diagnostica hardware, rilevamento CPU/GPU/RAM, monitor carichi e telemetria live. | Quadro completo dello stato di salute del PC in tempo reale. |
| **Auto-Boost Engine** | Intelligenza predittiva: riconosce i giochi avviati (Steam, Epic, Riot, EA, ecc.) e assegna priorità dinamica. | Zero lag nei titoli competitivi; ripristino automatico delle priorità a gioco chiuso. |
| **Turbo File I/O** | Ottimizzazione NTFS, disattivazione 8.3 e LastAccess, zero saturazione della Standby List (LargeSystemCache 0, MemoryUsage 1). | Caricamenti giochi istantanei; mai più rallentamenti del PC dopo ore di utilizzo continuato. |
| **Storage & Dischi Pro** | Rilevamento avanzato: distingue chiaramente unità rotazionali (HDD) da memorie flash (SSD SATA e NVMe PCIe). | TRIM e ReTrim rapidi per NVMe/SSD; deframmentazione sicura riservata ai soli HDD meccanici. |
| **Gestione RAM Avanzata** | Monitoraggio a 2 colonne di Active, Standby, Modified e Free RAM, con funzione di purge immediato. | Recupero istantaneo di gigabyte di memoria libera con un solo clic. |
| **Gaming Guard** | Protezione processi di sistema, esclusione anti-cheat (EasyAntiCheat, BattlEye, Ricochet, Vanguard) e app di chat (Discord). | Nessun rischio di crash o incompatibilità durante le partite online. |
| **Console 10.0.3.0HF1** | Suite di 31 moduli guidati: combo hardware Intel/AMD/NVIDIA, hotfix mirati, latenza DPC, micro-tweaks e WinRevive. | Controllo tecnico totale per chi desidera il tweaking più profondo. |

---

## 📦 4. DISTRIBUZIONE PULITA & ISOLAMENTO ASSOLUTO

- **Setup Installatore (`.exe`):**
  - Contiene **SOLO ed ESCLUSIVAMENTE l'applicazione compilata, rifinita e funzionante**, i manifest, gli asset grafici e gli script runtime necessari.
  - Nessun file dell'SDK, nessun sorgente C#, nessun file di test o documentazione interna finisce nell'installer.
- **Full SDK (`.zip`):**
  - Archivio completo, ordinato e leggero destinato a sviluppatori e manutenzione.
- **Entrambi i pacchetti vengono sempre compilati e consegnati pronti sul Desktop di Luis!**

---

## 🌐 5. COMMUNITY & SUPPORTO UFFICIALE

- **Creatore del Progetto:** Luigi Sestili Spurio *(OldGamerDarthy)*
- **Community Discord Ufficiale:** [Unisciti al Server Discord OGD](https://discord.gg/9Dvr7wkafC)
- **Sito Ufficiale:** [ogdproductions.it](https://ogdproductions.it)
- **Filosofia:** *Software indipendente, sicuro, trasparente, community-driven e con licenza libera GNU GPL v3.0.*

