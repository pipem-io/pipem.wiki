In questo documento viene presentata la struttura di generazione licenze e notifica all'utente.

![Diagramma senza titolo (1)](https://user-images.githubusercontent.com/9658787/186756020-9a1c4596-af50-42ed-95f1-81c56967a84b.jpg)


Di seguito gli step da eseguire per la creazione dell'architettura:
1. Auth API .net -> API che permette di ottenere un token jwt tramite username e password
2. License API .net -> API che permette la creazione della licenza, salvataggio su mongoDB e invio notifica
3. Generate License dll .net -> pacchetto che permette la generazione del file XML
4. Mail API .net -> API che permette l'invio di email