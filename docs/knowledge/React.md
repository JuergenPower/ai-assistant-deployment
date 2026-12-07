# React Konzepte

## Komponenten und JSX – UI in wiederverwendbare Bausteine zerlegen.

Eine React Komponente ist eine Funktion, die anhand ihrer Eingaben die UI als JSX beschreibt.

## Props und State – Daten an Komponenten übergeben und veränderliche UI-Daten verwalten.

Props kommen von außen; State hält Daten, die sich während der Nutzung ändern können.
Ändert sich relevanter State, rendert React die betroffene UI neu.

## Events und Formulare – Eingaben entgegennehmen, etwa eine Frage absenden.
## Listen und bedingtes Rendern – Ergebnisse, Ladezustände und Fehler anzeigen.
## Hooks im nötigen Umfang – vor allem useState; weitere Hooks nur, wenn wir sie tatsächlich brauchen.

## JSX Syntax

### Binding

return ( <p> Das ist der counter: {counter} </p> )

### Bedingte Darstellung

{ state.length == 0 ? (<p> state is empty. </p>) : (<p> state has {state.length} elements. </p>) }

### Darstellung einer Liste

return (
	<ol>
		{messages.map((message) => (
			<li key={message.id}>
				<p>{message.content}</p>
			</li>
		))}
	</ol>
)

### Datenfluss zwischen Komponenten

<AccessPanel token={token} onAuthenticate={handleAuthenticate} />

function AccessPanel({ token, onAuthenticate }: AccessPanelProps)