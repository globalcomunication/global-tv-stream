# Global TV Stream

Pagina pubblica dei canali Italia di **Global Comunication Italy**:
canali propri in chiaro, HbbTV Global, HbbTV Italia e canali Italia
in chiaro per regioni, TV Napoli prima e Sicilia ultima.
No pay TV, no hard.

Per info: Maurizio tvamediatv24@gmail.com

- `index.html` — pagina pubblica con ricerca, regioni e player, legge `canali.json`
- `canali.json` — elenco canali (1409 voci al 30/12/2026, TV Napoli 18 canali)
- `lista.m3u` — lista per Dexiplayer/VLC (1402 voci, senza Canali Web)
- `admin.html` — modifica canali nel browser e scarica `canali.json`/`lista.m3u`
  aggiornati da ricaricare nel repository; non salva niente da sola,
  senza login GitHub nessuno può modificare il sito
- `genera-lista.py` — rigenera `lista.m3u` da `canali.json`
- `loghi/` — loghi Eurovisione TV e Rete A; gli altri loghi sono serviti in HTTPS
  dal server Global TV Stream

Pubblicazione: GitHub Pages, branch principale, cartella root.

Nota HTTPS: GitHub Pages è HTTPS, i canali con stream HTTP vengono
bloccati dal browser; la pagina mostra il link alla versione HTTP
su globaltvstream.duckdns.org. I Canali Web YouTube/Twitch e gli
stream HTTPS partono direttamente.

TV Napoli è protetta da PIN anche qui: la verifica PIN avviene sul
server Global TV Stream (globaltvstream.duckdns.org), il PIN
personalizzato per dispositivo si genera solo dal pannello server.
Il logo Rete A resta fisso basso a destra sul video, anche a
schermo intero e su cellulare.

Nessuna password e nessuna chiave stream in questo repository:
le chiavi restano solo nei pannelli protetti sul server.
