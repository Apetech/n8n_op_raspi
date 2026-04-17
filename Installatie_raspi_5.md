
# Installatie n8n op Raspberry Pi

## Inleiding
n8n op een Raspberry Pi heeft als groot voordeel dat het  gratis is en onder jouw controle blijft. Omdat je de open-source versie zelf host, heb je geen abonnement, geen limieten op workflows of uitvoeringen en blijven al je data, API-sleutels en automatiseringen lokaal op je eigen hardware. Dat is ideaal als je privacy belangrijk vindt of wilt experimenteren zonder druk of extra kosten. 

De Raspberry Pi is bovendien zuinig, stil en kan probleemloos 24/7 aanstaan, waardoor hij perfect is als kleine automatiseringsserver voor thuis of persoonlijk gebruik.

Je kunt rustig experimenteren, fouten maken en opnieuw beginnen zonder dat je een productieomgeving of klanten beïnvloedt. Voor het overgrote deel van de use-cases, zoals API-koppelingen, webhooks, e-mailverwerking, AI-API’s en home automation, heeft een Pi meer dan genoeg kracht. 

Wat je hier leert, is later één-op-één toepasbaar op een zwaardere server of cloudomgeving, waardoor n8n op een raspi een ideale opstap is naar professionelere automatisering.

## Raspberry configuratie

### Gebruikte Operating System
Installeer vooraf op je raspi Debian of Raspberry Pi OS.

### Basis
Begin met het updaten van de raspi. Open de terminal en geef de volgende commando's:

`sudo apt update`
en vervolgens: 
`sudo apt upgrade -y`

### Installatie van node.js en npm
Type in:
`sudo apt install nodejs npm -y`

Controleer vervolgens met: `node -v` en `npm -v`

Als je versienummers ziet is de installatie gelukt.

### Installatie n8n via npm
Type in: `sudo npm install -g n8n`

Controleer waar n8n is geïnstalleerd met:
`which n8n`
Dit is meestal in de folder: /usr/local/bin/n8n

### Testen van n8n op de raspi
Start n8n met: `n8n` en open een browser met de url: http://localhost:5678

Als dit werkt, is n8n correct geïnstalleerd.

## Toegang vanaf het lokale netwerk

Om n8n op het netwerk open te zetten, dus benaderbaar van het IP adres van de raspi. Type in:
`N8N_HOST=0.0.0.0 N8N_PORT=5678 n8n`

### Testen vanuit een browser
Open een browser met de url: http://192.168.x.y:5678. Gebruik het IP adres van je raspi i.p.v. 192.168.x.y en deze vind je met: `ifconfig`

### Problemen met macOS
Vooral macOS Sonoma ondervindt problemen met de verbinding. De oplossing is het gebruik van SSH Port Forwarding.

Type in bash (op je macbook): 
`ssh -L 5678:localhost:5678 pi@192.168.x.y`

Log in met het wachtwoord van user pi en laat de terminal open.

Open een browser op je macbook en test met de url: http://192.168.x.y:5678.







