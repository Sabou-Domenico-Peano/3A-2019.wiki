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
