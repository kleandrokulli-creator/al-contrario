# Giochini

Giochi di gruppo da fare con il telefono, senza annunci.

- **Al contrario**: uno registra una frase, gli altri la ascoltano al contrario e la indovinano.
- **La bomba**: si dice una parola con la sillaba e si passa il telefono prima che esploda. Tre vite a testa.
- **Parola al volo**: si girano delle carte con una lettera, blu se ci deve essere e rossa se è vietata, e si grida una parola che le rispetti tutte. L'ultimo, o chi sbaglia, prende una carta. Dopo 12 giri vince chi ne ha meno. Con un telefono solo in mezzo al tavolo, oppure un telefono a testa, dove ogni telefono è una carta. Ogni tanto esce una carta speciale: colori scambiati, un tema, un numero di sillabe, un modo di dirla.
- **Chi sono?**: telefono sulla fronte, gli altri danno indizi e si indovinano più parole possibili prima che scada il tempo (da 30 a 180 secondi, a scelta). Si inclina in giù per "giusta", in su per "passo", oppure si usano i tasti. Oppure un telefono a testa: tutti con il telefono sulla fronte, senza tempo, e domande da sì o no.
- **L'impostore**: ognuno sul suo telefono. Uno crea la partita, gli altri inquadrano il quadrato sul suo schermo, aprono il link o scrivono il codice. Tutti vedono la stessa parola tranne uno: a turno due indizi a testa, poi si vota e l'app conta i punti.

È una sola pagina, `index.html`. I nomi valgono per tutti i giochi, punti e vite sono separati e restano sul dispositivo. Le registrazioni restano nel browser di chi gioca e non vengono inviate da nessuna parte.

I telefoni non si parlano: in L'impostore parola e impostore si calcolano da codice, giorno, numero di giocatori e giro, quindi escono uguali su tutti. La prima cifra del codice è il numero di giocatori. Il link è `#impostore-` seguito dal codice. In Parola al volo non serve nemmeno il codice: in ogni minuto una lettera ha lo stesso colore su tutti i telefoni (`colours`), e la carta speciale è la stessa per mezzo minuto, quindi due telefoni non si contraddicono, se non girando proprio a cavallo del cambio (meno di una volta su mille). Con un telefono solo le carte si pescano finché almeno una parola di `COMMON` le rispetta.

La prima volta che si apre un gioco compaiono le regole, poi restano sotto il tasto "?". La freccia e lo scorrimento all'indietro tornano di una schermata: ogni schermata è una voce della cronologia (`remember`, `before`, `goBack`).

Per aggiungere un gioco servono una funzione con le sue schermate, una voce in `GAME`, le regole in `RULES` e una scheda in `#hub`.
