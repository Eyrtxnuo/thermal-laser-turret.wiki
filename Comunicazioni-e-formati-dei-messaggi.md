Elenco comunicazioni:
- Arduino <-- Esp32
- Esp32 <--> MLX90640
- Esp32 <--> Portale WEB: 
  - Telemetria
  - Formato immagine
  - Protocollo comunicazione della WebSocket
- Esp32 <-- ESPNOW
- (Telecomando --> Esp32)

## Arduino <-- Esp32
La connessione tra Arduino e Esp è sui pin: RX di Arduino e GPIO3 dell'Esp, passando attraverso il Voltage Level Translator, e si basa su comunicazione UART a 9600 di baud rate.

La comunicazione si basa sull'invio da parte dell'esp32 di "pacchetti" formati da un singolo byte, l'Arduino tratterà ogni byte ricevuto come un messaggio. Il movimento è definito come offset dalla posizione corrente.

Il formato del messaggio è:

bits: 0 1 2 3 4 5 6 7

* bit 0 e 1: usati per checksum (bit 0 per checksum bit pari, bit 1 per checksum bit dispari)
* bit 2,3,4: movimento verticale
* bit 5,6,7: movimento orizzontale

Il movimento (3 bit) è definito come segue:

* 000: no movimento
* 111: reset a posizione iniziale
* 001-011: movimento "positivo" di 1-3 posizioni
* 100-110: movimento "negativo" di 1-3 posizioni

Arduino non invia mai messaggi.

Esempi:

* messaggio 00 000 000: non fa nulla
* messaggio 11 111 111: resetta a default la mira (home)
* messaggio 10 001 101: movimento +1 verticale (in alto), -2 orizzontale (sinistra)

Il checksum è necessario per limitare messaggi casuali inviati dall'esp durante l'avvio.

## Esp32 <--> MLX90640

ESP e termocamera comunicano tramite protocollo I2C, su GPIO 6 SDA e GPIO 9 SCL, con resistenze di pullup di 5.1Kohm verso i 3,3V.

La comunicazione I2C è in Fast Mode (400Kbps) e la termocamera ha l'indirizzo 0x33.

Il protocollo di comunicazione è proprietario e viene gestito dalla libreria Adafruit MLX90640.

La termocamera usa i seguenti parametri: modalità CHESS (scan a scacchiera), risoluzione ADC a 16 bit, refresh rate di 16 Hz (16 mezze immagini al secondo, quindi 8 FPS).

## Esp32 <--> Portale WEB

Il portale web usa diversi protocolli binari personalizzati per ridurre la mole di dati da inviare.
La pagina web viene trasferita senza compressione, direttamente dalla PROGMEM, perchè è richiesta una sola volta.

### Telemetria
La telemetria è inviata come CSV generato dinamicamente, e i campi sono i seguenti:<br>
temperatura chip  ;  stato wifi  ;  stato autoaim  ;  heap libera ; ragione ultimo riavvio  ;   blocco libero più grande (heap)  ;

### Formato immagine
Esistono 2 formati immagine ottenibili dalla torretta:
 - Frame termici: invia le temperature lette dai pixel della termocamera.
 - pixelMap: invia lo stato interno dei pixel (quali sono sfondo, quali no + pixel target) e il corrente treshold dinamico.

Il frame termico viene inviato come un elenco di 768 short (16 bit) inviati uno dopo l'altro.
Gli short devono essere decodificati per ottenere il loro valore decimale.
Il numero è creato come fixed point, i 16 bit sono:  i primi 9 bit parte intera, gli ultimi 7 bit parte decimale
va poi applicato un offset di -152,0078125 che rende il range di valori possibili da -103.992188 a 408.00000, con uno step di 0.0078125.

La conversione è possibile da float a short modificato con la formula ((valore* 128) - 19457) ed è possibile riottenere il valore originale con ((short + 19457) / 128.0).

I frame della pixelMap invece sono costruiti in due parti:
i primi 2 byte contengono il corrente threshold codificato come i valori del frame termico, il resto del payload è formato da 768 byte, uno per pixel, e hanno il valore intero del significato del pixel: 0 background, 1 foreground, 2 targer (hotspot), 3 hotspot se su background (target non valido).

## Protocollo Websocket
La websocket è accessibile al path /ws.

Tutti i messaggi su websocket hanno un mini header:
il primo byte è sempre **0x7f**
il secondo byte è l'identificatore del tipo di messaggio (i tipi sono unici solo per la direzione del messaggio).

L'invio su websocket si basa su invio di messaggi sempre in broadcast (tutti i client collegati), la telemetria (0x7f **0x02**) viene inviata ogni 1500ms, i frame (0x7f **0x01**) vengono inviati ogni volta che ne viene catturato uno. I log (0x7f **0x03**) vengono inviati come messaggi testuali che iniziano subito dopo l'header.

La ricezione da websocket filtra i messaggi con header non valido.
I comandi possibili sono:
- (0x7f **0x01**): autoaim on/off: body 1 byte, se == 1 autoaim on, se == 0 autoaim off
- (0x7f **0x02**): [NON IMPLEMENTATO]movimento, body 1 byte, formato uguale al formato ESP-->Arduino (senza la verifica del checksum, già garantita da WebSocket) 
- (0x7f **0x03**): scelta immagine da streammare, 1 byte, se == 1 thermal frame, se == 2 map frame

## Esp32 <-- ESPNOW

ATTENZIONE: L'esp ascolta per la ricezione di messaggi di ESPNOW solo sul canale del WIFI. (necessità della scheda di rete). La comunicazione eccessiva su ESPNOW rende instabile la comunicazione wifi.

I messaggi ESP devono superare alcuni filtri prima di essere considerati validi:
- L'indirizzo destinazione del pacchetto non deve essere Broadcast  (evita messaggi di altri esp non indirizzati a questo progetto)
- Il corpo del messaggio deve avere header valido: i primi 2 byte devono contenere 0x2f, 0xab
- Lo struct inviato deve avere cmdType valido.

I comandi disponibili tramite espnow: muovi mira, attiva automira, attiva spari.


### (Telecomando <--> Esp32)
Il telecomando è facoltativo e non necessario per il funzionamento.

Il telecomando invia messaggi della rappresentazione binaria di uno struct, formato da 1 byte che identifica il tipo di comando, e un union, con il payload del comando.
Tipi:
 - movement: 1 byte, formato uguale all'[arduino](https://gitlab.di.unimi.it/mattia.bossi/thermal-laser-turret/-/wikis/Comunicazioni-e-formati-dei-messaggi#arduino----esp32)
 - fire: 1 byte, quantità di colpi da simulare (il codice usa sempre un valore di 1 per questo parametro)
 - autoaim: booleano, true attiva l'automira, false la disattiva

Il telecomando può anche ricevere i log della torretta per reindirizzarli alla seriale.
I log sono inviati sotto forma di c string nel payload del messaggio, ogni messaggio ricevuto è considerato un log, ad eccezione dei messaggi broadcast che sono filtrati.