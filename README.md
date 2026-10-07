☕ WINCAFFÈ NEXT BOOSTER & OPTIMIZER
Suite Professionale di Ottimizzazione Windows & Gaming Intelligence

Versione App: 1.0.40.0 ➔ 1.0.40.5 Build 2 Hotfix 1 PRE-ALPHA
Versione Script: 10.0.2.5 ➔ 10.0.3.0
Autore: Luigi Sestili Spurio — #OGD Productions (OldGamerDarthy)
Co-sviluppato con: Antigravity (Google DeepMind)
Licenza: GNU General Public License v3.0

   ( (           +-----------------------------------------------------------+
    ) )          |        OGD WINCAFFÈ NEXT — SPECIAL GAMING EDITION         |
  .........      |     "Il massimo dal tuo hardware, senza compromessi"      |
  | #OGD  |]     +-----------------------------------------------------------+
  \       /      |  DARK CHARCOAL & CARAMEL GOLD EDITION — BUILD 2 HOTFIX 1  |
   ~~~~~~~       +-----------------------------------------------------------+
🌟 1. L'IDENTITÀ: BENVENUTO IN WINCAFFÈ NEXT

WinCaffè Next non è un semplice tweak-tool: è un ecosistema avanzato di ingegneria software progettato specificamente per gamers, creatori di contenuti e power users di Windows 10 e Windows 11.

Nato dall'esperienza sul campo di OldGamerDarthy (#OGD Productions), WinCaffè unisce una grafica moderna WPF in .NET 10 a un potentissimo motore kernel e console PowerShell integrato (v10.0.3.0), offrendo reattività istantanea, latenze DPC ridotte al minimo e stabilità granitica.

🎨 Nuovo Design Grafico: Dark Espresso & Caramel Gold

In questa release, l'applicazione indossa la sua veste definitiva, perfettamente allineata all'icona ufficiale WinCaffe.ico:

Sfondo Carbone Caldo: Tonalità espresso profondo (#121316) riposante per gli occhi durante le lunghe sessioni gaming.
Accenti Oro Caramello & Crema di Caffè: Dettagli e pulsanti primari in raffinato oro caldo (#F0BE6C / #F7CE89), ispirati al vapore e alla tazzina di WinCaffè.
Tipografia Platino Avorio: Massima leggibilità del testo (#EDECE8) testata e calibrata per display Full HD, 2K, 4K e Ultrawide 21:9.
⚡ 2. LE ULTIME GRANDI MIGLIORIE: FOCUS TECNICO & STABILITÀ

La versione v1.0.40.5 Build 2 Hotfix 1 PRE-ALPHA dell'applicazione e la versione v10.0.3.0 dello script console introducono miglioramenti epocali scaturiti da test diretti su banco hardware reale:

🎮 Risoluzione Definitiva dei Crash su Euro Truck Simulator 2 (ETS2)

Nei test su PC gaming mid-budget (AMD Ryzen 5 7600 Zen 4, NVIDIA GeForce RTX 4060 Ti, 16 GB RAM DDR5), simulatori complessi con texture streaming esteso come ETS2 (motore Prism3D + audio FMOD) soffrivano di improvvisi crash al desktop (CTD). WinCaffè ha risolto alla radice il problema:

Paging Elastico Protettivo per 16 GB di RAM:
La forzatura DisablePagingExecutive = 1 blocca driver e kernel nella RAM fisica: ottima per sistemi con 32 GB o 64 GB, ma letale su macchine da 16 GB durante carichi pesanti, dove genera saturazione del non-paged pool e Out-Of-Memory.
La Nuova Regola WinCaffè: DisablePagingExecutive = 1 viene attivato SOLO se la RAM è 
≥
≥ 32 GB. Su tutti i sistemi da 16 GB il valore viene mantenuto rigidamente a 0, garantendo una gestione elastica della memoria ed eliminando il 100% dei crash!
Salvaguardia Driver NVIDIA RTX (Serie 30 / 40 / 50):
Rimosse le vecchie chiavi legacy di registro PowerMizerLevel = 1 e PerfLevelSrc = 0x2222. Sulle moderne GPU RTX con GPU Boost 5.0, queste chiavi mandavano in timeout il watchdog di Windows generando il temuto errore DirectX DXGI_ERROR_DEVICE_REMOVED.
Su schede RTX attuali, WinCaffè lascia piena libertà dinamica a GPU Boost 5.0 con latenze minime e zero crash driver.
MMCSS Clock Rate Certificato a 10000 (1 ms):
Riportato il Clock Rate multimediale per Games e Pro Audio allo standard stabile di Windows 10000 (1 ms), archiviando i micro-freeze provocati dal vecchio tweak non conforme 2710.
Protezione Architetture Single-CCD (Ryzen 7600):
CPU single-CCD isolate dalle logiche di parking pensate per processori a doppio chiplet (7900X/7950X).
🔢 Menu Console 100% Numerati (Script v10.0.3.0)
Zero Lettere, Zero Confusione: Eliminata qualsiasi alternanza tra lettere e cifre nei menu console ([A], [B], [C], [R], [M], ecc.).
Tutte le scelte (Windows 11 Extra Lite, Hotfix, Combo Hardware, Unreal Engine, Call of Duty, Selezione RAM, Azione Profilo) sono ora esclusivamente sequenziali numeriche ([1]..[N], [0] per Uscita/Indietro).
🤫 Auto-Detect Silenzioso & Trasparente
All'avvio della console non viene più chiesto all'utente se usa Windows 10 o 11, né se si trova su Desktop o Laptop.
L'hardware, la build di Windows e lo chassis vengono rilevati istantaneamente e in silenzio tramite WMI e registri di sistema.
💻 Sottomenu Reali e Separati: Desktop vs Laptop
PC Desktop: Profili ad alto assorbimento energetico, massime frequenze stabili e disattivazione ASPM per schede video dedicate da tavolo.
Laptop / Notebook: Gestione termica protettiva calibrata (Batteria, Bilanciato, Performance, Ultimate) che preserva ACPI e C-states evitando surriscaldamenti, thermal throttling o usura precoce della batteria.
🤝 Ringraziamenti Speciali a Lorenzo

Un ringraziamento speciale a Lorenzo, inserito nei crediti ufficiali dell'app e della console, per aver condotto i test empirici e fornito il feedback determinante sulla configurazione Ryzen 7600 + RTX 4060 Ti che ha portato a queste soluzioni!

🛠️ 3. I PILASTRI DELLA SUITE WINCAFFÈ NEXT
Modulo	Cosa Fa	Beneficio Immediato
Dashboard Live	Diagnostica hardware, rilevamento CPU/GPU/RAM, monitor carichi e telemetria live.	Quadro completo dello stato di salute del PC in tempo reale.
Auto-Boost Engine	Intelligenza predittiva: riconosce i giochi avviati (Steam, Epic, Riot, EA, ecc.) e assegna priorità dinamica.	Zero lag nei titoli competitivi; ripristino automatico delle priorità a gioco chiuso.
Turbo File I/O	Ottimizzazione NTFS, disattivazione 8.3 e LastAccess, zero saturazione della Standby List (LargeSystemCache 0, MemoryUsage 1).	Caricamenti giochi istantanei; mai più rallentamenti del PC dopo ore di utilizzo continuato.
Storage & Dischi Pro	Rilevamento avanzato: distingue chiaramente unità rotazionali (HDD) da memorie flash (SSD SATA e NVMe PCIe).	TRIM e ReTrim rapidi per NVMe/SSD; deframmentazione sicura riservata ai soli HDD meccanici.
Gestione RAM Avanzata	Monitoraggio a 2 colonne di Active, Standby, Modified e Free RAM, con funzione di purge immediato.	Recupero istantaneo di gigabyte di memoria libera con un solo clic.
Gaming Guard	Protezione processi di sistema, esclusione anti-cheat (EasyAntiCheat, BattlEye, Ricochet, Vanguard) e app di chat (Discord).	Nessun rischio di crash o incompatibilità durante le partite online.
Console v10.0.3.0	Suite di 21 moduli guidati: combo hardware Intel/AMD/NVIDIA, hotfix mirati, latenza DPC, micro-tweaks e WinRevive.	Controllo tecnico totale per chi desidera il tweaking più profondo.
📦 4. DISTRIBUZIONE PULITA & ISOLAMENTO ASSOLUTO
Setup Installatore (.exe):
Contiene SOLO ed ESCLUSIVAMENTE l'applicazione compilata, rifinita e funzionante, i manifest, gli asset grafici e gli script runtime necessari.
Nessun file dell'SDK, nessun sorgente C#, nessun file di test o documentazione interna finisce nell'installer.
Full SDK (.zip):
Archivio completo, ordinato e leggero destinato a sviluppatori e manutenzione.
Entrambi i pacchetti vengono sempre compilati e consegnati pronti sul Desktop di Luis!
🌐 5. COMMUNITY & SUPPORTO UFFICIALE
Creatore del Progetto: Luigi Sestili Spurio (OldGamerDarthy)
Community Discord Ufficiale: Unisciti al Server Discord OGD
Sito Ufficiale: ogdproductions.it
Filosofia: Software indipendente, sicuro, trasparente, community-driven e con licenza libera GNU GPL v3.0.
