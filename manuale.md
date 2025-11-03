---
title: Manuale d'uso
---

# Manuale d'uso
La torretta è stata progettata per essere plug-and-play per le funzionalità base.
È necessario solo collegare l'alimentazione, e aspettare un paio di secondi per la modalità di mira automatica. Questa modalità non ha comandi utente ed è completamente autonoma.
La torretta cercherà la fonte di calore più intensa e muoverà la canna in quella direzione. Quando la fonte di calore sarà vicino al centro dell'obiettivo, la torretta attiverà il laser.

## Funzionalità avanzate
La torretta dispone di alcune funzionalità avanzate di controllo e telemetria:
- **Portale WEB**
- **Controller**

### Portale WEB
Per accedere al portale web è necessario collegarsi al WiFi "LaserTurret" (password default: "1234567890") e navigare all'indirizzo web 192.168.4.1 oppure, se la modalità STA(client wifi) è stata abilitata, all'indirizzo IP assegnato dal router della rete wifi a cui la torretta è stata programmata di collegarsi (nel file environment.h).
Il portale web si divide in 3 pagine:
- Home: /
- Log: /log
- Update OTA: /update

La pagina HOME contiene lo streaming in diretta dell'immagine termica dalla torretta, un interruttore per disattivare la automira e alcuni bottoni per controllare il movimento della torretta.
È possibile, schiacciando l'immagine termica, visualizzare anche la classificazione dei pixel invece della temperatura.

La pagina LOG mostra i log della torretta, con possibilità di nascondere i messaggi in base al loro loglevel

Entrambe le pagine hanno una barra in alto che contiene alcune informazioni di telemetria: lo stato dell'heap, motivo ultimo riavvio, temperatura del core ESP e eventuale potenza del segnale WIFI.

La pagina UPDATE permette di effettuare un update Over-The-Air del software dell'ESP. questa pagina si basa su una versione modificata della libreria ElegantOTA.

### Controller
Il controller ha 2 funzionalità principali:
- comandi manuali
- remote debug

La funzionaltà principale, i comandi manuali, permettono di muovere la torretta(joystick) e sparare(pressione joystick centrale), oltre che abilitare e disabilitare la mira automatica (tasto sul retro).
Il controller può anche fare da relay wireless dei i log della torretta (tramite ESPNOW) verso la seriale USB.


Todo (manuale d'uso a progetto completo, no costruzione, build, upload.)