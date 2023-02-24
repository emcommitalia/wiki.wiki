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
