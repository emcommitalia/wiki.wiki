

di Luigi del Mulino EA3OG
ea3og@ure.es
http://radioaficion.biz




## Prima era VARA CHAT

Forse ricorderete, soprattutto se l'avete mai provata, che José Alberto Nieto Ros, EA5HVK, progettò, giusto un paio di anni fa, una nuova modalità di comunicazione digitale (figure 1a e 1b), con la quale chiamò VARA CHAT (vedi la rivista Radio Amateurs di maggio 2020) basata sul suo modem VARA, che incorpora il controllo degli errori ARQ, consentendo il dialogo da tastiera a tastiera, nonché lo scambio di file su HF (e VHF con VARA FM) di
qualsiasi dimensione senza errori , grazie ad un collegamento ARQ, simile, ma molto migliore, a quello eseguito dalla modalità A



3. La modalità QSY dopo CQ 
ARQ richiede un canale dedicato per lo scambio di testo e file, quindi deve monopolizzare una frequenza, ma la sua larghezza di banda di soli 500 Hz lo rende ideale per lavorare con filtri 500. -600 Hz. Irad ha previsto nella sua programma l'utilizzo di una frequenza di chiamata CQ preselezionata per ogni banda (figura 5b), ma forza la risposta da ricevere su una frequenza diversa per effettuare il QSO, che lascia sempre libera la frequenza predefinita per i beacon e il chiamata CQ generale (vedi figura 6).
Prima di chiamare CQ, è necessario scegliere preventivamente un altro canale da una lista di canali adiacenti preselezionati, dove d'ora in poi verranno ricevute le eventuali richieste di connessione da tastiera a tastiera. Questi altri canali, al di sopra e al di sotto della frequenza CQ, sono distanti 750 Hz l'uno dall'altro, quindi i filtri da 500-600 Hz consentono di rimuovere comodamente le trasmissioni sui canali vicini. Con ciò si ottiene che in soli 10 kHz almeno una dozzina di QSO simultanei rientrano in questa modalità.

![](https://github.com/emcommitalia/wiki/blob/main/images/fig-1a-1b.jpg)

**Figura 1a e 1b ROD CHAT di EA5HVK**


## ARQ (Richiesta di ripetizione automatica) 

Il collegamento ARQ (ripetizione automatica su richiesta) è un modo in cui ogni pacchetto di dati porta alcune cifre aggiuntive per il controllo degli errori ( tipo checksum o simili), in modo che con esse venga verificata la perfetta integrità del pacchetto alla ricezione, un fatto che il destinatario dà atto emettendo una risposta ACK (Acknowledgement) . In caso contrario, se viene rilevato un errore, il destinatario emette una risposta NACK (Riconoscimento negativo) e il pacchetto viene rifiutato, richiedendone quindi la ripetizione e questo processo viene ripetuto tutte le volte che è
necessario, fino a quando non viene raggiunta l'accuratezza del pacchetto. . In questa modalità, ciò che prevale è l'accuratezza sulla velocità, qualcosa di essenziale quando si invia qualsiasi file di dati


## VARA CHAT meglio di Winlink 

VARA CHAT è una modalità molto adatta per "chattare" tra tastiere, con un'interfaccia molto semplice e chiara che la rende un modo molto più adatto per scambiare file in caso di emergenza rispetto alla modalità P2P (Pear to Pear) da Win link (vedi Radioamatori di novembre e dicembre 2018), perché non consente lo scambio diretto tra tastiere, ma solo l'invio di messaggi tra postazioni.


## VarAC: una nuova modalità digitale per DX 

Sebbene VARA CHAT soddisfi perfettamente il suo obiettivo di scambio file e tastiera senza errori su HF con il guadagno digitale fornito dal modem VARA, che consente comunicazioni prive di errori ben al di sotto del rumore esterno, qualcosa di molto interessante per comunicazioni di emergenza, la sua interfaccia utente è molto semplice.
Permette solo lo scambio di testi e file, che fino ad ora sembravano utili solo per comunicazioni di emergenza, ma non per DX.

Proprio grazie ai complementi che ora sono stati aggiunti tramite un altro programma chiamato VarAC, e che fornisce una nuova interfaccia grafica (stile WSJTX), hanno trasformato VARA in una modalità di comunicazione digitale completamente nuova, perché ne sfrutta tutte le funzionalità di VARA per lavorare il DX da tastiera a tastiera

La nuova modalità VarAC da tastiera a tastiera (figura 2) è un'eccellente combinazione del modem VARA e del programma VarAC, che sfrutta la modalità di collegamento ARQ dell'insuperabile modem VARA di EA5HVK, ma la cui interfaccia utente è stata progettata da l'israeliano Irad Deutsch, 4Z1AC.

Irad ha aggiunto innumerevoli dettagli operativi che ne fanno una nuova modalità più completa per gli appassionati dello scambio da tastiera a tastiera, che sfrutta le straordinarie capacità di comunicazione al di sotto del rumore del modem VARA (che si avvia e si arresta automaticamente), che lo rende la soluzione perfetta per i contatti DX da tastiera a tastiera e per le comunicazioni di emergenza.


![](https://github.com/emcommitalia/wiki/blob/main/images/fig-2.jpg)

**Figura 2 Schermata principale del programma VaRAC**

Per fare un esempio: ho verificato che, grazie al modem VARA, la modalità VarAC ci permette di eguagliare e persino superare i benefici forniti dalla ormai poco utilizzata modalità HF ROS con banda 2300 Hz (quella che ci hanno dato i nordamericani nella loro lista nera con alcuni strani argomenti tecnici falsi, totalmente spuri), fin da VarAC e VARA.

A 500 Hz sono riuscito a completare i contatti con rapporti segnale/rumore (S/N) fino a -20 dB.
E fa tutto questo con una larghezza di banda notevolmente ridotta di 500 Hz, inclusa anche EA5HVK, nel suo modem VARA, su richiesta degli operatori nordamericani che non erano autorizzati in alcuni stati ad utilizzare larghezze superiori a 500 Hz nei segmenti di banda riservati alle comunicazioni digitali.


## Più scambio che con FT8 

Attraverso il modem VARA e il suo protocollo ARQ, tra Irad e José Alberto, sono riusciti tra loro due a rendere i QSO da tastiera a tastiera molto piacevoli e piacevoli, oltre a consentire contatti DX inimmaginabili, paragonabili a quelli ottenuti con FT8, ma con un contenuto meno meccanico e più umano, molto più adatto a tutti quelli di noi che amano scambiare qualcosa di più del elementare QSO FT8 e preferiscono la qualità del contenuto di un  buon contatto, al mero collezionismo .


## I vantaggi di VarAC con VARA 

Passiamo ad enumerare le capacità congiunte di questi due software combinati e cercherò di spiegarli qui uno per uno, ma temo che questo elenco non sarà all'altezza una volta pubblicato, perché Irad, 4Z1AC, distaccato di José Alberto, aggiunge ogni mese nuove idee e funzionalità al programma, quindi è molto probabile che, quando leggi questo articolo, ne abbia già aggiunte altre che gli sono venute in mente. Rivediamo i più importanti, alcuni dei quali sono derivati dalla figura 3, che mostra la pagina di configurazione dell'apparecchiatura e le sue opzioni che sono dettagliate di seguito.


![](https://github.com/emcommitalia/wiki/blob/main/images/fig-3.jpg)

**Figura 3. Attrezzatura e configurazione VARA**


## 1. ARQ con affidabilità al 100% 

Lo scambio di testi viene effettuato con la sua integrità garantita, anche con rapporti S/N fino a -20 dB, una misura ottenuta da VARA confrontando il livello del segnale con il livello di rumore medio nella larghezza di banda di 500 Hz. Ciò equivale a moltiplicare il nostro EIRP per 100 volte. Come se invece di 10 W avessimo 1 kW e, se i nostri apparati permettessero la trasmissione con 50 W discontinui in digitale, sarebbe come se avessimo una potenza di 5 kW, e questo senza tener conto del guadagno di tale un'antenna semplice come un dipolo a semionda orizzontale o una V rovesciata, che aggiungono tra 5 e 6 dB a causa dell'effetto di riflessione dell'onda in un terreno, indipendentemente dalla sua conducibilità


## 2. Superiori velocità di scambio 

Il progressivo aumento delle velocità di scambio con VARA, ad oggi non superato da nessun altro modem, è automatico se le condizioni di propagazione raggiungono rapporti S/N maggiori di 0 dBm, attraverso lo speed scaling di VARA, che aumenta e diminuisce lo scambio velocità quando le condizioni lo consentono, anche se ciò si verifica solo se ti sei registrato e hai pagato per il programma. Altrimenti, ti lascia limitato a una terza velocità massima, anche se sufficiente e tutto




![](https://github.com/emcommitalia/wiki/blob/main/images/fig-4.jpg)

**Figura  4.  Velocità  VARA  HF**

È pienamente operativo effettuare una chat da tastiera a tastiera, anche se non è altamente consigliabile utilizzarla per lo scambio di qualsiasi file, il cui invio completo risulterebbe troppo lento (figura 4).
Per lo scambio di file, anche se si vuole raggiungere una velocità maggiore, VarAC consente anche di aumentare la larghezza predefinita del modem VARA (figura 5a) da 500 Hz a 2.300 Hz (la larghezza originale di VARA su HF), in modo da aumentare ulteriormente più la velocità con una buona propagazione, ma questa modifica non è consentita dal VarAC sulle frequenze preselezionate (figura 5b) e il programma richiede che venga effettuata su altre frequenze diverse.


![](https://github.com/emcommitalia/wiki/blob/main/images/fig-5a-5b.jpg)

**Figura 5a. Cambio velocità _ _ _ _ _ _ _ _ _ _ _ _ Figura 5b. Frequenze preselezionate**


## 3. La modalità QSY dopo CQ 
ARQ richiede un canale dedicato per lo scambio di testo e file, quindi deve monopolizzare una frequenza, ma la sua larghezza di banda di soli 500 Hz lo rende ideale per lavorare con filtri 500. -600 Hz. Irad ha previsto nella sua programma l'utilizzo di una frequenza di chiamata CQ preselezionata per ogni banda (figura 5b), ma forza la risposta da ricevere su una frequenza diversa per effettuare il QSO, che lascia sempre libera la frequenza predefinita per i beacon e il chiamata CQ generale (vedi figura 6).

Prima di chiamare CQ, è necessario scegliere preventivamente un altro canale da una lista di canali adiacenti preselezionati, dove d'ora in poi verranno ricevute le eventuali richieste di connessione da tastiera a tastiera. Questi altri canali, al di sopra e al di sotto della frequenza CQ, sono distanti 750 Hz l'uno dall'altro, quindi i filtri da 500-600 Hz consentono di rimuovere comodamente le trasmissioni sui canali vicini. Con ciò si ottiene che in soli 10 kHz almeno una dozzina di QSO simultanei rientrano in questa modalità.


## 4.Messaggi preregistrati

Naturalmente è prevista l'emissione di messaggi preregistrati (figura 7), i consueti scambi di nome, posizione e localizzatore QTH, nonché la descrizione del nostro equipaggiamento, potenza e antenna, e i saluti , messaggi che vengono scelti da un menu a discesa con l'elenco dei messaggi già predefiniti, in cui consente anche l'aggiunta di alcuni emoji molto semplici.

## 5. Messaggistica assente 

Ha anche la possibilità di lasciare messaggi alle postazioni con operatore in quel momento assente (figura 8), perché l'operatore si è momentaneamente allontanato dalla tastiera, anche se bisogna tener conto che le postazioni solitamente trascurate nel nostro Paese, in ottemperanza alle normative vigenti, sono autorizzate solo alle postazioni collettive delle associazioni.



![](https://github.com/emcommitalia/wiki/blob/main/images/fig-6.jpg)

**Figura 6. Scegli un'altra frequenza per le risposte a CQ**





![](https://github.com/emcommitalia/wiki/blob/main/images/fig-7.jpg)

**Figura 7. Messaggi predefiniti**




![](https://github.com/emcommitalia/wiki/blob/main/images/fig-8.jpg)

**Figura 8. Messaggi per operatore assente da tastiera**


L'operatore si è momentaneamente allontanato dalla tastiera, anche se bisogna tener conto che le postazioni solitamente trascurate nel nostro Paese, in ottemperanza alle normative vigenti, sono autorizzate solo alle postazioni collettive delle associazioni.


## 6. Beacon (baliza) e “Broadcast”

L'emissione di un beacon temporizzato (Beacon) ogni 15 o più minuti indica la nostra presenza alle postazioni di ascolto, generalmente aperte alla ricezione di messaggi, e le vedremo elencate in un'altra lista oltre a quelle che hanno chiamato CQ. Ha anche la possibilità di inviare messaggi "Broadcast" di informazioni non collegati a tutte le stazioni non attive, ma ascoltando il canale centrale di chiamate CQ e beacon, qualcosa come un APRS, ma con VARA, cioè vengono inviati " non connesso”, che equivarrebbero ai messaggi TCP/IP UDP (figura 9).



## 7. Ritrasmissione  dei  messaggi  (RELAY)

E'  consentito  l'utilizzo  di  altre  stazioni  come  depositarie  di  messaggi destinati  a  stazioni  terze  e  che  verranno  successivamente  ritrasmessi automaticamente  alla  stazione  ricevente,  quando  il  suo  nominativo compare  sui  beacon  (Beacon)  ascoltati  sulla  frequenza  centrale  di  CQ. Non  l'ho  ancora  provato,  quindi  per  ora  mi  limito  a  commentarlo  come una  nuova  opzione  aggiuntiva,  anche  se  non  ho  appena  visto  le  sue possibili  applicazioni.



![](https://github.com/emcommitalia/wiki/blob/main/images/fig-9.jpg)

**Figura 9. Messaggio trasmesso a tutti**


## 8. Registrazione automatica (Log) in un file ADIF 

Come per il WSJT-X, ha un log automatico di ogni QSO in cui sono stati completati i consueti scambi di nominativi e controlli tra le due stazioni, un file che è conforme all'ADIF standard e che possono essere inviate in blocco al nostro normale programma di QSL via internet (figura 10).



![](https://github.com/emcommitalia/wiki/blob/main/images/fig-10.jpg)

**Figura  10.  Log  interno  in  formato  ADIF**


## 9. Inserimento automatico in altri Log

Consente inoltre l'inserimento automatico del log nei programmi di anagrafica più utilizzati, e che venga inviato internamente al nostro abituale programma di anagrafica, se sono state compilate le apposite caselle (figura 11) da molto lunga lista piena dei soliti log.


![](https://github.com/emcommitalia/wiki/blob/main/images/fig-11.jpg)

**Figura 11. Trasferimento automatico al programma di registrazione**