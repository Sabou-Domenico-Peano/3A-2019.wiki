# Introduzione a **JAVASCRIPT**
JavaScript è il linguaggio di programmazione di HTML e il Web

Funzioni:
Per aggiungere funzioni ad una pagina html bisogna usare l'elemento ``<script>"funzioni"</script>`` e questo ci permette di eseguire del codice all'interno di una pagina html e richiamare quella funzione all'interno del codice html
Esempio:
``<button onclick="aggiungi()">AGGIUNGI</button>``

	<ul id="listaSpesa">

		<li>Pane</li>

		<li>Ossigeno</li>

	</ul>

	<script>

	function aggiungi() {

		var ls = document.getElementById('listaSpesa');

		ls.innerHTML += '<li>Nuovo prodotto</li>'

		//document.getElementById('listaSpesa'); per trovare l'elemento con l'id "listaSpesa"

		//document.getElementById('listaSpesa').innerHTML; per vedere gli elementi all'interno 

                dell'elemento con l'id "listaSpesa"

		alert("ATTENZIONE ! ! !");

	}

	</script>