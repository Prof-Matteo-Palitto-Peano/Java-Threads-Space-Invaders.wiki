# CLASSE SpaceInvaders
La Classe principale (quella cioe' che contiene il **main**) e' chiamata **SpaceInvaders**, essa estende la Classe **JFrame** perche' sara' la finestra del gioco.

Il **JFrame** ci dara' la possibilita' di avere tutte le funzionalita' di una finestra nel nostro ambiente grafico GUI, e quindi per esempio di premere la **X** (in alto a destra) per chiudere la finestra del gioco e quindi terminare il gioco.

Normalmente quando premo la X della finestra, invece di terminare il programma, la finestra viene nascosta.
Per fare in modo di terminare il gioco/programma devo aggiungere la seguente linea di codice nel costruttore della Classe **SpaceInvaders**:

`        this.setDefaultCloseOperation(WindowConstants.EXIT_ON_CLOSE);      `

## CANVAS e la CLASSE Space (Lo Spazio Profondo)
Il Canvas e' una parte di "schermo" rettangolare in cui disegnare elemnti grafici e che ci permette di catturare gli input dell'utente (tramite tastiera, mouse, ecc...).

Nel nostro esempio il Canvas rappresenta **Lo Spazio Profondo** e quindi creiamo una classe **Spazio** che estende la Classe Canvas che verra' aggiunto alla finestra di gioco (SpaceInvaders).

## Aggiungiamo elementi grafici al CANVAS implementando il Metodo Paint
Per poter aggiungere elementi grafici al nostro **Spazio Profondo** dobbiamo sovrascrivere (@Override) la funzione `public void paint(Graphics g) {`

Definiamo la Classe Paint per scriverci "Space Invaders"

```java
        @Override
        public void paint(Graphics g) {
            // scrivi nel canvas la scritta in Rosso 
            g.setColor(Color.red);
            // Seleziona i Font della scritta selezionando la dimensione dei caratteri (40)
            g.setFont(new Font("Bold", 1, 40));
            // Scrivi partendo dalla posizione x=100 e y=100
            g.drawString("Space Invaders", 100, 100);            
        }
```

