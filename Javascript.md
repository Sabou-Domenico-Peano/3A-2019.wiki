# Introduzione a **JAVASCRIPT**
JavaScript è il linguaggio di programmazione di HTML e il Web

Funzioni:
Per aggiungere funzioni ad una pagina html bisogna usare l'elemento ``<script>"funzioni"</script>`` e questo ci permette di eseguire del codice all'interno di una pagina html e richiamare quella funzione all'interno del codice html

Esempio:


.
.

``<button onclick="aggiungi()">Aggiungi</button>``

	<ul id="listaSpesa">

		<li>Pane</li>

		<li>Marmellata</li>

	</ul>

	<script>

	function aggiungi() {

		var ls = document.getElementById('listaSpesa');

                var oggetto= prompt("Inserisci un oggetto")

		ls.innerHTML += '<li>' +oggetto+ '</li>';

		oppure

                ls.innerHTML += '<li contentedible="true">Nuovo prodotto</li>';

		//document.getElementById('listaSpesa'); per trovare l'elemento con l'id "listaSpesa"

		//document.getElementById('listaSpesa').innerHTML; per vedere gli elementi all'interno dell'elemento con l'id "listaSpesa"

		alert("ATTENZIONE ! ! !");

	}

	</script>
.
.

Questa funzione inserisce un "Nuovo prodotto" nella lista, modificabile anche [``var ls = document.getElementById('listaSpesa'); ls.innerHTML += '<li contentedible="true">Nuovo prodotto</li>'``] o aggiungere una finestra di dialogo con l'inserimento di un testo [``ls.innerHTML += '<li contentedible="true">Nuovo prodotto</li>';``] e crea una finestra di dialogo con "ATTENZIONE ! ! !"[``alert("ATTENZIONE ! ! !);``]

Nel codice html scritto precedentemente il "+=" serve aggiungere del nuovo testo e conservare ciò che c'era già scritto; invece se abbiamo ci serve insrire più apici come in questo esempio[``+= '<li contentedible="true">Nuovo prodotto</li>';``] possiamo usare i due diversi tipi di apici cioè i singoli apici e i doppi apici;