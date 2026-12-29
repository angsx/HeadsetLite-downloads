# HeadsetLite per Windows

Controlla la batteria delle cuffie USB e wireless, regola il ritorno della voce e gestisci le luci dalla barra delle applicazioni. Le funzioni disponibili dipendono dal modello. Il dispositivo di riferimento è Logitech G933.

**[Scarica l’ultima versione per Windows 10 e 11 x64](https://github.com/angsx/HeadsetLite-downloads/releases/latest)**

## Avvio in tre passi

1. Nella sezione **Assets** scarica il file che termina in **windows-x64.zip**. Gli archivi automatici *Source code* contengono solo la pagina di distribuzione.
2. Fai clic destro sullo ZIP e scegli **Estrai tutto**. Scegli una cartella in cui puoi scrivere.
3. Collega il ricevitore, accendi le cuffie e avvia **HeadsetLite.exe**. Se le cuffie non compaiono, premi **Aggiorna**.

L’app è portatile. Non servono compilatori, installazione, account GitHub o privilegi di amministratore. Il file non è firmato digitalmente. Windows potrebbe mostrare un avviso. Prima di aprirlo puoi confrontare il risultato di `Get-FileHash .\HeadsetLite*.zip -Algorithm SHA256` in PowerShell con **SHA256SUMS.txt** della stessa release.

## Uso quotidiano

- **Dashboard** mostra batteria, ricarica e autonomia quando sono disponibili dati sufficienti. Le stime dipendono dall’uso e dai dati forniti dalle cuffie.
- **Dispositivo** permette di regolare sidetone e illuminazione sui modelli compatibili. Scorri per vedere gli altri controlli.
- **Batteria** raccoglie lo storico locale. I dati dei primi giorni possono essere insufficienti per stimare l’autonomia.
- **Chiudi** può lasciare l’app attiva nell’area di notifica accanto all’orologio. Per terminarla, fai clic destro sull’icona e scegli **Esci**.

### Logitech G933

Con la rimappatura attiva, G1 disattiva o riattiva l’audio delle cuffie, G2 alterna stereo e audio spaziale e G3 alterna Flat e il profilo EQ scelto. Il microfono mantiene il suo tasto. Disattiva **Rimappa tasti G** per tornare ai comandi delle cuffie. Evita di gestire gli stessi tasti con più programmi contemporaneamente.

Prova **Windows Sonic** se disponibile. Dolby Atmos e DTS richiedono software e licenze compatibili. **MOBA (G HUB)** compare se l’app trova il preset locale o una copia già salvata. Il rilevamento dalla memoria delle cuffie è sperimentale. **Salva sulle cuffie** modifica la memoria permanente del profilo Custom.

## Dati, aggiornamenti e rimozione

Configurazione, diagnostica e storico rimangono in `%LOCALAPPDATA%\HeadsetLite`. Per tenere i dati nella cartella dell’app crea un file vuoto `portable.flag` accanto all’eseguibile prima del primo avvio. In quel caso i dati sono in `HeadsetLiteData`. Controlla log ed esportazioni prima di condividerli.

Per aggiornare, scegli **Esci** e sostituisci i file del pacchetto conservando i dati. Per rimuovere l’app, disattiva l’avvio automatico nelle impostazioni, esci ed elimina la cartella estratta. Elimina la cartella dati solo se vuoi perdere anche lo storico.

## Crediti e licenze

HeadsetLite è un progetto indipendente distribuito con licenza MIT. Usa [HeadsetControl 4.4.0](https://github.com/Sapd/HeadsetControl/releases/tag/4.4.0) come programma separato con licenza GNU GPL v3. Lo ZIP contiene il suo codice sorgente in `sources/headsetcontrol-4.4.0.tar.gz`, le dipendenze native, i testi delle licenze e i crediti in `THIRD_PARTY.md`. I marchi appartengono ai rispettivi titolari. Nessuna affiliazione con i produttori.
