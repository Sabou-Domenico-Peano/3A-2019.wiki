# **Comandi Linux 3A (Sabou-Calabrese)**
* Per installare un programma devi usare: "apt install ...."
* htop: mostra i processi in esecuzione del sistema operataivo
* hmod: cambia i permessi dei file
* man "....": visualizza il manuale del relativo comando (tra gli apici)
* swap (cambiare): è una memoria sul disco, utilizzato dal sistema operativo al posto della RAM
* pwd: mostra il percorso file in cui sei presente in quel momento
* ls: list (lista) mostra la lista all'interno di quella cartella, per avere più informazioni scrivi "ls-l"
* cd (change directory): navigare tra i file, successivamente per tornare indietro usa "cd .." 
* echo "....": mostra nelle righe di comando ciò che viene scritto tra gli apici (es. echo "Hello World")
* echo "...." > esempio.txt: memorizza ciò che viene scritto tra gli apici in un file creato sul momento (esempio.txt)
* echo "...." >> esempio.txt: aggiunge al file selezionato una stringa
* cat "esempio.txt": visualizza ciò che viene scritto in un file (esempio.txt)
* mkdir "....": crea una sottocartella nella directory in cui si è presente
* grep "...." esempio.txt: cerca il testo tra gli apici nel file selezionato (esempio.txt)
* rn "....": rimuove un file
* cp "....": copia un file
* mv "....": sposta un file
* sudo: eseguire comandi come amministratore
* exit: esce dal ruolo
***
## Shell Script: ##
Terminale ----> Interprete comandi, interni o esterni

* nano nome.sh: lettura o scrittura di un file .sh(script)
* source nome.sh: esegue file .sh(script)
* $"variabile": lettura di ciò che è contenuto dentro la variabile

CICLO/LOOP

for nome (in parole);do..(comando/i)...;done

ES

1)for nome in Bianchi Rossi Verdi

   do

    echo $nome

   done

2)for nome in "Mario Bianchi" "Roberto Rossi" "Veronica Verdi"

   do

    echo $nome

   done
***