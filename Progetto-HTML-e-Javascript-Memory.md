Questo programma creato in HTML e JAVASCRIPT simula una partita a memory, in cui le carte sul tavolo sono sempre nello stesso ordine.

Prima di tutto si crea l'area di gioco, in cui andranno posizionate le carte e successivamente si crea un array con all'interno le carte che vogliamo utilizzare; creiamo la funzione memory, che distribuisce con un ciclo for e ridimensiona, in modo che ogni immagine abbia le stesse dimensioni, le carte sul tavolo; ogni carta ha un numero in modo che possano essere identificate le posizioni sul tavolo. 

Quando due carte vengono cliccate due carte si controlla che esse siano uguali e se non lo sono vengono coperte, se sono uguali vengono sostituite con un immagine vuota. 


### DEFINIZIONI e CODICE
array = sequenza di di oggetti dello stesso tipo 

oggetto = regione di una memoria allocata

In questo programma sono stati utilizzati diversi e nuovi attributi come:
* document.querySelector("#element") = Seleziona tutto il documento all'interno dell'elemento specificato
* elemento.setAttribute = Imposta il valore di un attributo sull'elemento specificato
* elemento.addEventListener = Imposta una funzione che verrà chiamata ogni volta che l'evento specificato verrà eseguito
* elemento.removeEventListener = Rimuove un evento specificato precedentemente aggiunto
* elemento.push = Aggiunge uno o più elementi alla fine di un array
* console.log("messaggio") = Scrive nella console il messaggio specificato, a cui si possono aggiungere variabile per vederne il valore