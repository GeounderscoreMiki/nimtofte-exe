# NIMTOFTE.EXE – ACCESS DENIED

Dette projekt er et enkelt, statisk browserbaseret mysteriespil. Alt spilindhold lever i `index.html`; der er ingen serverafhængigheder eller eksterne biblioteker.

## GitHub Pages

1. Opret eller vælg et GitHub-repository.
2. Upload `index.html` til repository-roden.
3. Upload også denne README-fil, hvis du ønsker dokumentationen på repository-siden.
4. Åbn repositoryets **Settings**.
5. Vælg **Pages** i sidemenuen.
6. Under **Build and deployment** vælges **Deploy from a branch**.
7. Vælg den aktuelle branch og rodmappen (`/`), og gem.
8. Vent på GitHub Pages-publiceringen, og åbn den angivne URL.

Projektet kan også hostes via enhver almindelig statisk webhost. Åbn `index.html` direkte eller publicér mappen.

## Brug

- Skriv `HELP` i terminalen for at se de offentlige kommandoer.
- Navigér gennem historik med piletasterne op og ned.
- På små skærme kan kommandoer køres med `EXEC`-knappen.
- Gåden skal løses i den viste rækkefølge.
- Spilleren kan vælge lyd, CRT-effekt, animationer og sprog i terminalens øverste linje.

## Lagring

Fremskridt gemmes lokalt i browseren via `localStorage`. `REBOOT` genstarter kun terminalen. `RESET CONFIRM` sletter spillets lokale fremskridt.

## Noter

Spillet bruger Web Crypto API og Web Audio API. AES-GCM-krypterede data, SHA-256-kontroller og moderne browserfunktioner kræver normalt en sikker kontekst. GitHub Pages leverer HTTPS. Når siden testes lokalt, bruges `localhost` eller en tilsvarende lokal HTTPS-server.
