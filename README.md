# Global TV Stream

Pagina pubblica dei canali Italia di **Global Comunication Italy**:
canali propri in chiaro, HbbTV Global, HbbTV Italia e canali Italia
in chiaro per regioni, TV Napoli prima e Sicilia ultima.
No pay TV, no hard.

Per info: Maurizio tvamediatv24@gmail.com

- `index.html` — pagina pubblica con ricerca, regioni e player, legge `canali.json`
- `canali.json` — elenco canali (1399 voci al 29/12/2026)
- `lista.m3u` — lista per Dexiplayer/VLC (1392 voci, senza Canali Web)
- `admin.html` — modifica canali nel browser e scarica `canali.json`/`lista.m3u`
  aggiornati da ricaricare nel repository; non salva niente da sola,
  senza login GitHub nessuno può modificare il sito
- `genera-lista.py` — rigenera `lista.m3u` da `canali.json`
- `loghi/` — logo Eurovisione TV; gli altri loghi sono serviti in HTTPS
  dal server Global TV Stream

Pubblicazione: GitHub Pages, branch principale, cartella root.

Nota HTTPS: GitHub Pages è HTTPS, i canali con stream HTTP vengono
bloccati dal browser; la pagina mostra il link alla versione HTTP
su globaltvstream.duckdns.org. I Canali Web YouTube/Twitch e gli
stream HTTPS partono direttamente.

Nessuna password e nessuna chiave stream in questo repository:
le chiavi restano solo nei pannelli protetti sul server.
