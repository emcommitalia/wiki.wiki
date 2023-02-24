Torna a  [www.emcomm.it](https://www.emcomm.it/)

Rev, 29 Dicembre 2020

## LICENZA VARA

La licenza VARA è valida per il nominativo e i suoi 15 suffissi: CALLSIGN, CALLSIGN-1, CALLSIGN-2…….CALLSIGN-15 e CALLSIGN-T, CALLSIGN-R e CALLSIGN-X.
Non ci sono restrizioni hardware. Puoi utilizzare la tua licenza VARA su più computer. 
Nel caso di funzionamento Gateway, non è necessaria alcuna licenza per ottenere la piena velocità.
La chiave di registrazione viene inserita nel menu Setup VARA:

![](https://github.com/emcommitalia/wiki/blob/main/images/UG43-01.jpg)


## Cartella VARA e porte TCP

Per impostazione predefinita, VARA è installato nella cartella C:\VARA. Winlink Express aprirà automaticamente VARA in quel percorso, utilizzando la porta 8300 TCP.

Tuttavia, se utilizzi diverse applicazioni contemporaneamente con VARA: VARA Chat, BPQ, Winlink Express, VARA Terminal... dovrai creare diverse cartelle VARA e utilizzare diverse porte TCP per ciascuna applicazione.

![](https://github.com/emcommitalia/wiki/blob/main/images/UG43-02.jpg)



## MODALITÀ VARA HF

VARA HF ha tre modalità operative: VARA HF Narrow (500Hz), VARA HF Standard (2300Hz) e VARA HF Tactical (2750Hz).

**VARA HF Tactical** è stato progettato per le forze armate e altre organizzazioni EMCOMM professionali che utilizzano gli impianti tattici HF per le operazioni. Ma può essere utilizzato con alcuni impianti Ham, principalmente con l' Icom IC-7300.

VARA HF Standard è compatibile con tutti gli impianti Ham Radio HF

**VARA HF Narrow** è stato progettato per le bande limitate a 500Hz


![](https://github.com/emcommitalia/wiki/blob/main/images/UG43-03.jpg)



## IMPOSTAZIONI RIG

Filtri aperti da 0-3000Hz, anche nel caso di VARA 500. VARA utilizza un filtro interno specifico per VARA 2300 o 500, non visibile nella cascata.

Nella cascata, il segnale VARA copre lo spazio tra le linee rosse, quindi idealmente il filtro del tuo rig dovrebbe superare questa soglia, come in questa immagine:

![](https://github.com/emcommitalia/wiki/blob/main/images/UG43-04.jpg)


Nel caso di VARA HF Tactical, è necessario aprire il filtro TX da 100-2900 Hz. Questo è possibile solo nell'Icom IC-7300.

![](https://github.com/emcommitalia/wiki/blob/main/images/UG43-05.jpg)




## FREQUENZA CENTRO VARA GATEWAYS

Frequenza centrale = quadrante USB + 1500Hz

![](https://github.com/emcommitalia/wiki/blob/main/images/UG43-06.jpg)



## WINDOwS DEFENDER

Alcuni antivirus, come Windows Defender, danno un falso positivo nel file VARA.exe, rimuovendo il file anche senza chiedertelo. Raccomando di aggiungere un'esclusione alla cartella C:\VARA.

_Come aggiungere un'esclusione alla sicurezza di Windows:_
_Vai su Start > Impostazioni > Aggiornamento e sicurezza > Sicurezza di Windows > Protezione da virus e thread._

_In Impostazioni di protezione da virus e minacce, seleziona Gestisci impostazioni, quindi in Esclusioni, seleziona Aggiungi o rimuovi esclusioni._

_Seleziona Aggiungi un'esclusione, quindi seleziona la cartella C:\VARA


## WIN10 IMPOSTAZIONI DI ALIMENTAZIONE E SLEEPING

Per evitare un possibile blocco di VARA con Win10, vai su /Impostazioni/Sistema/Alimentazione e sospensione e imposta l'opzione Schermo e sospensione su "**MAI**".

![](https://github.com/emcommitalia/wiki/blob/main/images/UG43-07.jpg)




## PULSANTE SINTONIZZAZIONE 

Il pulsante TUNE riproduce un tono di prova, utile per le impostazioni di alimentazione/ALC. Utilizzando il dispositivo di scorrimento del livello dell'unità , è possibile regolare il livello dell'audio. Il tuo misuratore ALC dovrebbe essere circa 1/3 o 1/2 della scala.


![](https://github.com/emcommitalia/wiki/blob/main/images/UG43-08.jpg)




## MISURATORE VU

Il misuratore VU misura il livello audio in ingresso nella scheda audio. **Evita la zona rossa.**

![](https://github.com/emcommitalia/wiki/blob/main/images/UG43-09.jpg)


Per regolare il livello dell'audio RX, utilizzare il dispositivo di scorrimento dell'audio di registrazione di Windows (RecordingProperties).

![](https://github.com/emcommitalia/wiki/blob/main/images/UG43-10.jpg)


**Opzioni di configurazione**

![](https://github.com/emcommitalia/wiki/blob/main/images/UG43-11.jpg)



**Consenti a VARA di controllare gli aggiornamenti via Internet**

VARA si collegherà con un server VARA per verificare se è disponibile una nuova versione.


**Accetta collegamenti a 500 Hz**
 
I tuoi VARA Gateway accettano anche connessioni in entrata su VARA HF 500 se la tua stazione non ha selezionato la modalità 500. Consiglio di disabilitare questa opzione, poiché la modalità 500Hz è più lenta delle modalità Wide.


**Miglioramento del sintonizzatore**

Seleziona Tuner enhancement nel tuo VARA HF Gateway solo se hai problemi con le tue bande di scansione ATU. Questa opzione richiede 2 ulteriori tentativi da parte degli utenti client.


**ID CW**

Per le chiamate USA, l'ID CW è forzato. Il resto del mondo può abilitarlo/disabilitarlo


**PTT scheda RA**

Selezionare RA Board PTT se si utilizza un'interfaccia RA-Board con VARA HF.
Quindi, in Winlink Express Port PTT selezionare "Esterno"


## SmartSDR

Una caratteristica dei ricetrasmettitori SDR è l'elevata latenza causata dai VAC (cavi audio virtuali).
Questa latenza è di circa 470 ms come minimo. In caso di connessione tra due SDR la latenza è doppia: 2x470=940ms minimo.

Per EMMCOM, consiglio di utilizzare radio convenzionali (latenza 0), per avere prestazioni di throughput migliori.

VARA supporta un singolo SDR connesso a una stazione radio convenzionale, ma non supporta il collegamento tra due SDR.

Ecco una configurazione tipica per gli SDR:

In Filters Option impostare Digital a sinistra (latenza minima)

![](https://github.com/emcommitalia/wiki/blob/main/images/UG43-12.jpg)


Selezionare DIGU e banda larga 3.0K :

![](https://github.com/emcommitalia/wiki/blob/main/images/UG43-13.jpg)


Configurazione della configurazione della radio Winlink:

![](https://github.com/emcommitalia/wiki/blob/main/images/UG43-14.jpg)


Porta CAT:

![](https://github.com/emcommitalia/wiki/blob/main/images/UG43-15.jpg)


Menu VARA Soundcard: (usa il cursore Drive Level per regolare l'ALC)

![](https://github.com/emcommitalia/wiki/blob/main/images/UG43-16.jpg)


Controllo DAX

![](https://github.com/emcommitalia/wiki/blob/main/images/UG43-17.jpg)





## PowerSDR

Per ridurre la latenza, imposta la dimensione del buffer DSP su 512.

![](https://github.com/emcommitalia/wiki/blob/main/images/UG43-18.jpg)




## APPLICAZIONI VARA

Attualmente, VARA è stato incorporato in BPQ32, RMS express, RMS Trimode, RMS packet, VARA Chat, VARA Terminal e vARIM. La comunicazione tra VARA e
queste applicazioni esterne avviene tramite due porte TCP (8300, 8301 di default).

Ti consiglio di creare una cartella VARA diversa per ogni applicazione, utilizzando diverse porte TCP.

Ad esempio:
Winlink Express C:\VARA (TCP 8300-8301)
Chat VARA C:\VARA2 (TCP 8310-8311)
VARA Terminale C:\VARA3 (TCP 8320-8321)
ecc....

![](https://github.com/emcommitalia/wiki/blob/main/images/UG43-19.jpg)


## Linux

Per utilizzare VARA sotto Linux SO vai a questo [link](http://k6eta.com/linux/installing-rms-express-on-linux-with-wine):

Per utilizzare VARA in un Raspberry Pi con Win10 vai a questo [link](https://www.tomshardware.com/how-to/install-windows-10-raspberry-pi):

Per maggiori informazioni, chiedi a Rafael PU2UIT, o Steve K6ETA
rafael@riseup.net
steve@sfischerdesign.com


## SUPPORTO TECNICO

Se hai problemi o dubbi con l'installazione, scrivi a nietoros@hotmail.com

Jose, EA5HVK
nietoros@hotmail.com