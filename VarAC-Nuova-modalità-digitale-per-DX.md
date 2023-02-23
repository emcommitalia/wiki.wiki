

di Luigi del Mulino EA3OG
ea3og@ure.es
http://radioaficion.biz




## Prima era VARA CHAT

Forse ricorderete, soprattutto se l'avete mai provata, che José Alberto Nieto Ros, EA5HVK, progettò, giusto un paio di anni fa, una nuova modalità di comunicazione digitale (figure 1a e 1b), con la quale chiamò VARA CHAT (vedi la rivista Radio Amateurs di maggio 2020) basata sul suo modem VARA, che incorpora il controllo degli errori ARQ, consentendo il dialogo da tastiera a tastiera, nonché lo scambio di file su HF (e VHF con VARA FM) di
qualsiasi dimensione senza errori , grazie ad un collegamento ARQ, simile, ma molto migliore, a quello eseguito dalla modalità A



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
