---
title: Miglioramenti possibli
---

Il progetto è completamente funzionante, ma ci sono ancora alcuni aspetti che potrebbero essere migliorati cambiando alcune decisioni iniziali e/o effettuando modifiche sostanziali ad alcune porzioni di codice.
Ci sono inoltre alcune funzionalità che mi sarebbe piaciuto implementare ma che non sono abbastanza impattanti rispetto alla loro difficoltà.

Le modifiche possono essere divise in 3 sezioni: gestione della torretta (modifiche che rendono più semplice la gestione e uso della torretta), modifiche interne (cambio della logica interna o hardware per migliorare l'efficacia e il funzionamento) e  funzionalità extra.

Per multiple funzionalità è necessario collegare anche la comunicazione RX da Arduino (comunicazione bidirezionale).

Per migliorare la gestione della torretta è necessario permettere la modifica dell'environment senza ricompilare, usando LittleFS come storage persistente e il portale web per il cambio delle impostazioni.
Sarebbe possibile (se le librerie necessarie ci stanno nello spazio APP) implementare l'OTA anche della board di Arduino  usando la scheda ESP come programmer (necessario, oltre all'RX anche un collegamento al pin reset dell'Arduino.
Per rendere più comodo l'uso della torretta è necessario aggiungere un interruttore dell'alimentazione, adesso l'unico modo per spegnere la torretta è staccare l'alimentazione.

La modifica interna più importante da fare è la modifica dell'algoritmo di rilevamento target, aggiungendo un blob detection algorithm potrebbe diventare più stabile alle "distrazioni" di oggetti caldi non umani.
Con la comunicazione bidirezionale tra ESP e Arduino è possibile avere feedback del movimento, come avere consapevolezza dei limiti di movimento o per avere movimenti più precisi verso l'obiettivo.
Alla torretta servirebbe un aumento di stabilità, probabilmente causato da una ***instabilità di alimentazione**. Sarebbe quindi utile trovare una soluzione (hardware?) per rendere la scheda stabile e per migliorare la stabilità anche del WiFi (Antenna nuova?).
C'è anche uno specifico problema del telecomando che, quando usato, fa interrompere le comunicazioni websocket. Ridurre la frequenza di invio comandi potrebbe risolvere il problema, ma preferisco un controllo fluido con disconnessioni del portali di mezzo secondo a un controllo scattoso.


Ci sono 3 funzioni extra che rimuovono i limiti principali della torretta:
 - batteria: aggiungere una batteria o un powerbank alla torretta la renderebbe completamente indipendente.
 - rotazione: cambiare il servo della rotazione con un motore stepper o DC permetterebbe di avere un range di rotazione molto migliore e, con anche la batteria, infinite rotazioni su se stessa.
 - mmWave: usare un sensore di presenza a 24Ghz o 60Ghz permetterebbe di individuare in grandi linee la direzione dei corpi umani, e usare la telecamera termica per centrare la mira, aiuta ad evitare di sparare a oggetti e non al target.

---
*La instabilità è molto probabile sia elettrica e della scheda, infatti, ad ogni alimentazione la tensione sul pin 3V3 dell'ESP è intorno ai 3,1-3,2V, dopo qualche secondo la scheda va in brownout. Successivamente la tensione si stabilizza a 3,3V e la scheda è più o meno stabile.




TODO:
elenco per ricordare:
 - collegare ARDUINO TX e poter ricevere feedback dei movimenti. ✅
 - cambio impostazioni (environment.h) da portale web e salvare su SPIFF. ✅
 - aggiornamento OTA di arduino tramite esp32 (serve collegare TX e RESET di arduino [forse RESET non necessita il logic level translator?]) ✅
 - aumento stabilità e saldare antenna λ/4. (per rendere stabile potrebbe essere necessario usare una board più decente)✅
 - individuare target tramite blob, per ridurre il rumore.✅
 - (batteria interna)
 - switch di accensione e bottone reset ✅
 - comunicazione instabile con tx espnow e wifi in contemporanea ✅
 - usare un sensore mmWave per individuare il bersaglio umano rimuovendo problematiche dell'individuazione del target termico (combinato, mmwave per la direzione in grandi linee, termico per alta risoluzione?)
 - rotazione 360° (necessita batteria)

---


*instab...