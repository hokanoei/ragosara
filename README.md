# Sito di Sara Ragonesi

Sito di presentazione, una pagina sola, pubblicato con GitHub Pages.

## Cosa c'è in questa cartella

| File | A cosa serve | Chi lo tocca |
|---|---|---|
| `contenuti.json` | Tutti i testi del sito: nome, ruolo, presentazione, contatti, servizi, linee | **Sara** |
| `img/sara.jpg` | Il ritratto in testata | Sara, se vuole cambiarlo |
| `rete.json` | La rete di proposta (specialisti, aree, prodotti) | Si sostituisce con il file esportato dall'editor della rete; non si scrive a mano |
| `index.html` | La pagina: aspetto e funzionamento | Solo per modifiche alla grafica |
| `fonts/` | Il carattere usato dal sito | Nessuno |

## Guida per Sara: cambiare un testo

1. Entra su github.com con il tuo account e apri questo repository.
2. Clicca sul file `contenuti.json`.
3. Clicca sulla **matita** in alto a destra del testo.
4. Cambia il testo **tra le virgolette**, a destra dei due punti. Esempio:

   ```
   "telefono": "+39 391 451 9762",
   ```

   Qui puoi cambiare solo `+39 391 451 9762`.
5. Clicca il pulsante verde **Commit changes** in alto a destra, poi di nuovo **Commit changes** nella finestra che si apre.
6. Aspetta un paio di minuti e ricarica il sito. A volte ne servono fino a dieci.

### Tre regole per non rompere niente

- Non cancellare le virgolette `"` che racchiudono un testo, né la virgola `,` alla fine della riga.
- Non cambiare le parole a sinistra dei due punti (`"nome"`, `"ruolo"`, `"telefono"` e così via): sono le etichette che la pagina cerca.
- Dentro un testo non usare le virgolette doppie `"`. Se ti servono, usa «queste» oppure l'apostrofo.

### Controllare che sia andato tutto bene

Apri il sito aggiungendo `?controllo` in fondo all'indirizzo, per esempio:

```
https://NOMEUTENTE.github.io/sara-ragonesi/?controllo
```

In cima alla pagina compare una striscia gialla che dice se i due file sono stati letti correttamente. Se c'è scritto **ERRORE**, quasi sempre manca una virgoletta o una virgola: il sito intanto continua a funzionare con i testi di riserva. Per tornare indietro, apri `contenuti.json`, clicca **History** e guarda cosa è cambiato nell'ultima modifica.

### I campi di `contenuti.json`

- `nome`, `ruolo`, `azienda`, `presentazione`: la testata.
- `telefono`, `email`: valgono per i pulsanti in alto, per la sezione contatti e per "Salva il contatto in rubrica".
- `chiSono`, `zona`: la sezione "Chi sono". Finché il testo comincia con una parentesi quadra `[` viene mostrato come promemoria tratteggiato. Se lasci il testo vuoto (`""`), il riquadro sparisce.
- `servizioTitolo` e `servizio`: la fascia blu. Ogni voce ha un `titolo` e un `testo`.
- `linee`: le linee di prodotto. Ogni voce ha un `nome` e l'elenco dei `prodotti`.
- `motto` e `numeri`: la fascia azzurra con i numeri.
- `notaContatti`: la riga piccola sotto il titolo dei contatti.

Per aggiungere una voce a `servizio` o a `linee`, copia una riga intera tra parentesi graffe `{ ... }`, incollala sotto e ricordati la virgola tra una voce e l'altra (non dopo l'ultima).

### Cambiare la foto

Apri la cartella `img`, clicca **Add file → Upload files** e carica la nuova immagine chiamandola esattamente `sara.jpg`. Meglio un'immagine orizzontale, con il volto verso destra e lo sfondo azzurro chiaro.

## Note

- La pagina contiene `<meta name="robots" content="noindex">`: chiede ai motori di ricerca di non elencarla. Si toglie da `index.html` quando si vuole che il sito sia trovabile su Google.
- La rete di proposta si apre dopo la conferma "Sono un operatore sanitario". È un'autodichiarazione, non una protezione: `rete.json` è leggibile da chiunque conosca l'indirizzo.
- Per provare il sito sul proprio computer prima di pubblicarlo serve un piccolo server locale (per esempio `python3 -m http.server` dentro la cartella). Aprendo `index.html` con un doppio clic i testi si vedono, ma la rete non si carica.
