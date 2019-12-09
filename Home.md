# **Comandi Linux 3A (Sabou-Calabrese)**
* Per installare un programma devi usare: "apt install ...."
* sudo apt install figlet ------> figlet "testo": stampa il testo scritto in un carattere più grande.
Per usarlo con il comando nc (per connesioni tra server e client) utilizzare il comando: figlet "testo"|nc "ip" "porta"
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
* echo $PATH: mostra tutte le cartelle in cui l'interprete dei comandi va a cercare i comandi
* PATH=$PATH":/percorso_file": aggiunge al PATH il percorso citato per cercare i comandi
* ifconfig: utilizzato per configurare e controllare un'interfaccia di rete da riga di comando
* whereis "comando": mostra in quale cartella è localizzato il comando citato
* sudo: eseguire comandi come amministratore
* exit: esce dal ruolo
***
## Shell Script: ##
Terminale ----> Interprete comandi, interni o esterni

* nano nome.sh: lettura o scrittura di un file .sh(script)
* source nome.sh: esegue file .sh(script)
* $"variabile": lettura di ciò che è contenuto dentro la variabile

Esercizio 1

`utente@utente ~ $ echo 'nome=Domenico' >> script.sh`

`utente@utente ~ $ cat script.sh `

`nome=Domenico`

`utente@utente ~ $ ls`

`Documenti  GlassFish_Server  Immagini  Modelli  Musica  NetBeansProjects  Ocsinventory-Unix-Agent-2.3  pt  Pubblici  Scaricati  script.sh  Scrivania  Video`

`utente@utente ~ $ echo 'nato_a=Torino' >> script.sh `

`utente@utente ~ $ cat script.sh `

`nome=Domenico`

`nato_a=Torino`

`utente@utente ~ $ echo 'echo "Il mio nome: $nome"' >> script.sh `

`utente@utente ~ $ cat script.sh `

`nome=Domenico`

`nato_a=Torino`

`echo "Il mio nome: $nome"`

`utente@utente ~ $ echo 'echo "Sono nato a $nato_a"' >> script.sh `

`utente@utente ~ $ cat script.sh `

`nome=Domenico`

`nato_a=Torino`

`echo "Il mio nome: $nome"`

`echo "Sono nato a $nato_a"`

`utente@utente ~ $`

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

I flussi principali sono:

Tastiera = STD In 
           ----->

Schermo =  STD Out
           <-----

Schermo =  Err 
           <-----

Ciò che viene generato e visualizzato a schermo(STD out), posso reindirizzarlo in un file, quindi salvarlo in esso

comando > filename.txt

Per reindirizzare ciò che viene scritto da tastiera(STD in)

comando < filename.txt

Per creare un proprio comando, creiamo uno script (my-script.sh), in questo modo questa combinazione di comandi viene considerato un comando assestante.

$PATH è una variabile di sistema

***
 ## Comandi di Rete: ##
ip= InternetProtocol: è personale per ogni dispositivo

nc= NetCat

porta= 

Client --------> Server
Server ascolta per possibili client che si vogliono collegare ed il client è la macchina che si collega

nc -l -p "porta"(Server):comando da scrivere nel computer server per poter far connetere altre macchine(Client)

nc "ip" "porta"(Client) :comando da scrivere nel computer client per connetersi al Server