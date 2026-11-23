# Dbnova — download

**Un solo client per tutti i tuoi database, SQL e NoSQL.**

Qui trovi le versioni pronte da installare di Dbnova. Il codice sorgente è in **[loSbarba/dbnova](https://github.com/loSbarba/dbnova)**.

Dbnova è un client per database desktop, leggero e senza Java. Funziona con PostgreSQL (e compatibili), MySQL, MariaDB, SQL Server, SQLite e MongoDB. Gira su Windows, macOS (Intel e Apple Silicon) e Linux, ed è in italiano.

## ⬇️ Scarica l'ultima versione

**[Vai all'ultima release](https://github.com/loSbarba/dbnova-releases/releases/latest)** e scegli il file per il tuo sistema:

| Sistema | File |
|---|---|
| Windows 10/11 (64 bit) | `Dbnova-Setup-<versione>.exe` |
| macOS (Intel e Apple Silicon) | `Dbnova-<versione>-macos.dmg` |
| Debian, Ubuntu, Mint | `dbnova_<versione>_amd64.deb` |
| Altre distribuzioni Linux (x86_64) | `Dbnova-<versione>-linux-x86_64.tar.gz` |

## Installazione

### Windows
1. Apri `Dbnova-Setup-<versione>.exe`. Si installa per il tuo utente, senza diritti di amministratore.
2. Se compare **"Windows ha protetto il PC"**, clicca **Ulteriori informazioni** → **Esegui comunque**. L'avviso compare perché l'installer non è ancora firmato digitalmente, non perché sia pericoloso.

### macOS
1. Apri il `.dmg` e trascina **Dbnova** in **Applicazioni**.
2. La prima volta aprila con **tasto destro → Apri** e conferma: l'app non è firmata da Apple. In alternativa, da Terminale:
   ```
   xattr -dr com.apple.quarantine /Applications/Dbnova.app
   ```

### Linux
- **Debian / Ubuntu / Mint:**
  ```
  sudo apt install ./dbnova_<versione>_amd64.deb
  ```
- **Altre distribuzioni:** scompatta il `.tar.gz` e lancia `./install.sh`. Installa solo per il tuo utente.
- Serve glibc 2.31 o successiva (Ubuntu 20.04+, Debian 11+ e simili).

## Aggiornamenti

Dopo la prima installazione non devi più scaricare niente a mano. A ogni avvio Dbnova controlla se c'è una versione nuova e te lo dice con un messaggio:
- su **Windows** si aggiorna da solo con un clic;
- su **macOS** e **Linux** apre il download del file giusto.

Puoi anche controllare da **Aiuto → Cerca aggiornamenti**.

## Verificare i file

Ogni release elenca l'impronta **SHA-256** di ogni file. È la stessa che Dbnova controlla prima di installare un aggiornamento, e puoi verificarla anche tu:

- Windows (PowerShell): `Get-FileHash .\Dbnova-Setup-<versione>.exe -Algorithm SHA256`
- macOS / Linux: `shasum -a 256 <file>`

## Problemi e suggerimenti

Apri una segnalazione nel [repository del codice](https://github.com/loSbarba/dbnova/issues). Se hai un problema, allega il testo di **Aiuto → Copia diagnostica**: contiene versione, sistema e log, senza password né nomi delle tue connessioni.

## Licenza

Dbnova è distribuito con licenza [Apache-2.0](https://github.com/loSbarba/dbnova/blob/main/LICENSE).
