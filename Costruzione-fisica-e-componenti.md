Il progetto è centrato sulla termocamera MLX90640BAA, con risoluzione 32x24 e FOV di 110°x75°.<br>
![image](uploads/ff7911fff66d401bc83f6cbd737906e1/image.png){width=200}<br>
Per creare la struttura rotante ho modificato il kit braccio robotico di Futura Elettronica ([link](https://futuranet.it/prodotto/braccio-robotico-in-plexiglass/)), lasciando solo 2 motori servo: base e spalla.
Come laser ho scelto il modulo KY-008.
Come microcontrollore centrale ho scelto un ESP32-S3 Zero.

Elenco del resto dei componenti:
 - Buzzer passivo
 - Transistor 2n2222
 - Voltage level translator a 4 canali (3 usati)
 - 1 Resistenza 1kOhm, 2 resistenze 4.7KOhm (per pullup I2C, ho usato 5.1KOhm, le più vicine che avevo)
 - Cavi

Per realizzare con i PCB e rj45 sono stati necessari anche:
 - PCB personalizzati (progetto kiKad [qui](https://gitlab.di.unimi.it/mattia.bossi/thermal-laser-turret/-/tree/main/resources/pcb%20project))
 - Pin header sia maschio che femmina
 - Connettore RJ45 (senza led, ATTENZIONE i socket che ho comprato io avevano i pin dello shielding in posizioni leggermente divese che nel PCB)
 - Cavo di rete ~15cm
 - 1 Connettore JST XH2.54 5 pin

Componenti non necessari ma consigliati:
 - Ventola dc 5V 25mm
 - Mini heatsink (circa 9mm x 9mm, per l'ESP32).
 - Condensatore da 100nF come da questo [tutorial](https://peterneufeld.wordpress.com/2025/05/11/esp32-s3-zero-antenna-modification/) (ho installato solo il condensatore, non l'antenna)


Panoramica dei componenti:
![panoramica](uploads/1c068da2689d77fef8b276c83d1aa0af/panoramica.jpg)

Schema delle connessioni (I pin da usare per C3 SuperMini e S3 Zero sono gli stessi):
![schema](https://gitlab.di.unimi.it/mattia.bossi/thermal-laser-turret/-/raw/main/images/connections.png)



Il laser è collegato alla board tramite pin header e cavi, per la stabilità della connessione è stato necessario usare scotch per tenere i cavi dentro l'header.

La termocamera usa il socket JST a 5 pin, permette la disconnessione ma la connessione rimane molto solida.

La connessione RJ45 permette una facile disconnessione delle board ma la dimensione del connettore la rende poco pratica per altre connessioni.
<details><summary>Collegamenti pin RJ45 </summary>
        <ul> 1: <b>GND</b> </ul>
        <ul> 2: <b>5V</b> </ul>
        <ul> 3: <b>3V3</b> </ul>
        <ul> 4: <b>GPIO3</b> (shiftato a 5V) per controllo laser </ul>
        <ul> 5: non collegato </ul>
        <ul> 6: non collegato </ul>
        <ul> 7: <b>GPIO9</b>: pin SCL (collegato in pullUp a 3V3 con 5.1KOhm)
        <ul> 8: <b>GPIO6</b>: pin SDA (collegato in pullUp a 3V3 con 5.1KOhm) </ul>
</details>

Il cavo di rete necessita una buona flessibilità, per le continue rotazioni durante il movimento verticale della mira.

Le varie schede sono stampate sullo stesso PCB, divise da mousebites, evitando schede troppo piccole e quindi costose da produrre.

# Telecomando

Il telecomando può aiutare il debug con i log wireless, e permette di comandare la torretta in caso di problemi con wifi.

Elenco dei componenti:
- ESP C3 super mini
- joystick 5D [[esempio](https://it.aliexpress.com/item/1005008843523313.html)]

Collegamenti elettrici

![image](uploads/e5b6bcf9f7fbbb38b5b6a978814205e1/image.png){height=300}