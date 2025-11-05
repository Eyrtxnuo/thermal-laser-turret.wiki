Il file contiene un elenco di scelte che ho fatto durante lo sviluppo del progetto e la loro motivazione

### - Controllore principale: ESP32 S3-Zero
Scheda scelta per la necessità di una scheda con buone performance di esecuzione per la gestione di una videocamera termica e lo studio dell'immagine, e con supporto WiFi (e ESP-NOW) per il controllo remoto. supporta inoltre l'aggiornamento OTA.

### - Utilizzo di 2 controllori: Esp + Arduino Uno
Ho deciso di utilizzare una seconda scheda, solo per il controllo dei motori servo perché i gpio nativi a 5V dell'Arduino combaciano con la tensione di alimentazione dei servo, e perché possedevo già precedentemente shield per Arduino con driver servo e rail di alimentazione (alimenta board esp32 per evitare di assorbire troppa corrente dai 5V di arduino). La board esp manda comandi di movimento, e l'Arduino li converte in posizioni per i servo.

### - Utilizzo di circuito stampato
La necessità di pcb è arrivata, quando, per collegare le due zone di circuito (board + buzzer e laser + termocamera) ho deciso di usare un connettore RJ45.
I pin del connettore non sono allineati alla griglia di fori con passo di 2,54mm di una classica millefori.
Con l'utilizzo di un pcb è anche più difficile creare cortocircuiti con il saldatore, elimina il problema dei mille cavi volanti e la serigrafia lo rende più comprensibile.

### - Scelte componenti e progetto pcb
A questo [link](Costruzione-fisica-e-componenti)


### - Portale WEB
Il portale web è stato creato inizialmente come strumento di debug (visualizzare il frame catturato dalla termocamera, provare il movimento dei servo). La necessità di informazioni di debug è cresciuto costantemente e, il portale si è trasformato in una vera e propria dashboard del progetto, dove è possibile anche vedere informazioni interne della scheda, come l'utilizzo dell'heap e la frammentazione della sezione libera, la temperatura del chip, il motivo dell'ultimo riavvio, e i dDm del WiFi. 
L'utilità si è estesa anche con /update, cioè l'aggiornamento Over-The-Air e /log per visualizzare in diretta i log.
L'OTA è utile soprattutto perché per aggiornare il firmware tramite USB è necessario staccare la scheda dalla board e questo necessita di smontare parzialmente la torretta.

### - Utilizzo websocket per gli aggiornamenti/comandi del portale
L'implementazione del portale con tante singole richieste HTTP era pienamente funzionante, ma aveva un considerevole overhead e aveva problemi a comunicare in modo affidabile con la scheda nascosta nel corpo della torretta (connessione debole wifi).
L'utilizzo di websocket riduce drasticamente la quantità di dati di overhead e, mantenendo una connessione sempre attiva (evitando handshake continui) riduce anche la latenza percepita dei frame.
La comunicazione affidabile inoltre è bidirezionale ed è quindi possibile inviare anche i comandi e ricevere anche la telemetria e log sullo stesso canale.

