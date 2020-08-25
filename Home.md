<!-- wp:paragraph -->
<p><span style="font-size:1em;font-family:var(--font-base, &quot;Lato&quot;, sans-serif);">Nelle applicazioni Blazor Server app il codice delle pagine viene eseguito a livello di server gli eventi dei client vengono gestiti tramite una connessione SignalR sostituendo quindi quello che si potrebbe fare con JavaScript. </span></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><span style="font-size:1em;font-family:var(--font-base, &quot;Lato&quot;, sans-serif);">Il codice C# e HTML sono all'interno della stessa pagina.</span></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Una connessione ottimizzata di tipo WebSocket gestisce la connessione tra Client e Server, il traffico di rete è limitato a pochissimi bytes.<br>Usando Google Chrome al tab Network è possibile visualizzare la comunicazione Client-Server i messaggi sono in binario ma tramite hex viewer del browser è possible comprendere gli eventi lanciati dal client.<br>Le pagine quindi anche eseguendo una chiamata al server non sono riprocessate.</p>
<!-- /wp:paragraph -->