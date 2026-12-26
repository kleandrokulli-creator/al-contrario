# Giochini

Giochi di gruppo da fare con il telefono, senza annunci.

- **Al contrario**: uno registra una frase, gli altri la ascoltano al contrario e la indovinano.
- **La bomba**: si dice una parola con la sillaba e si passa il telefono prima che esploda. Tre vite a testa.
- **Chi sono?**: telefono sulla fronte, gli altri danno indizi e si indovinano più parole possibili prima che scada il tempo (da 30 a 180 secondi, a scelta). Si inclina in giù per "giusta", in su per "passo", oppure si usano i tasti. C'è anche senza tempo: ognuno con il suo telefono sulla fronte e domande da sì o no.
- **L'impostore**: ognuno sul suo telefono, tutti con lo stesso codice. Tutti vedono la stessa parola tranne uno: a turno due indizi a testa, poi si vota e l'app conta i punti.

È una sola pagina, `index.html`. I nomi valgono per tutti i giochi, punti e vite sono separati e restano sul dispositivo. Le registrazioni restano nel browser di chi gioca e non vengono inviate da nessuna parte.

I telefoni non si parlano: in L'impostore parola e impostore si calcolano da codice, giorno, numero di giocatori e giro, quindi escono uguali su tutti.

Per aggiungere un gioco servono una funzione con le sue schermate, una voce in `GAME` e una scheda in `#hub`.
