# CLASSE SpaceInvaders
La Classe principale (quella cioe' che contiene il **main**) e' chiamata **SpaceInvaders**, essa estende la Classe **JFrame** perche' sara' la finestra del gioco.

Il **JFrame** ci dara' la possibilita' di avere tutte le funzionalita' di una finestra nel nostro ambiente grafico GUI, e quindi per esempio di premere la **X** (in alto a destra) per chiudere la finestra del gioco e quindi terminare il gioco.

Normalmente quando premo la X della finestra, invece di terminare il programma, la finestra viene nascosta.
Per fare in modo di terminare il gioco/programma devo aggiungere la seguente linea di codice nel costruttore della Classe **SpaceInvaders**:

`        this.setDefaultCloseOperation(WindowConstants.EXIT_ON_CLOSE);      `

## CANVAS e la CLASSE Space (Lo Spazio Profondo)
Il Canvas e' una parte di "schermo" rettangolare in cui disegnare elemnti grafici e che ci permette di catturare gli input dell'utente (tramite tastiera, mouse, ecc...).

Nel nostro esempio il Canvas rappresenta **Lo Spazio Profondo** e quindi creiamo una classe **Spazio** che estende la Classe Canvas che verra' aggiunto alla finestra di gioco (SpaceInvaders).

```java
class Space extends Canvas {

    Space() {
       System.out.println("Setting canvas background and dimentions ");

       setBackground (Color.BLACK);
       setSize(800, 600);
    }
    
}
```
## Schermata Statica di introduzione
Supponiamo di voler avere una introduzione al gioco che visualizzi il nome del gioco e l'autore in maniera grafica.

Possiamo creare una **Classe Intro** che estende la **Classe Space**.

Per poter aggiungere elementi grafici al nostro **Spazio Profondo** dobbiamo sovrascrivere (@Override) la funzione `public void paint(Graphics g) {`

Definiamo la Classe Paint per scriverci "Space Invaders"

```java
        @Override
        public void paint(Graphics g) {
            // scrivi nel canvas la scritta in Rosso 
            g.setColor(Color.red);
            // Seleziona i Font della scritta (Bold) e la dimensione dei caratteri (40)
            g.setFont(new Font("Bold", Font.PLAIN, 40));
            // Scrivi partendo dalla posizione x=100 e y=100
            g.drawString("Space Invaders", 100, 100);
            g.setFont(new Font("Bold", Font.PLAIN, 10));
            g.drawString("          by Matteo Palitto", 110, 110);            
        }
```


Aggiungo la schermata di introduzione alla finestra di gioco nel costruttore della Classe **SpaceInvaders**: 
```java
        Intro intro = new Intro();
        this.add(intro);
        // impacchetto il tutto e rendi visibile
        this.pack();
        this.setVisible(true);
        // avvia l'introduzione
        intro.run();      
```
## Una schermata di introduzione piu' interessante
Visto che vogliamo fare bella figura, vorremmo una schermata di introduzione che faccia un "certo" effetto.

Per esempio potremmo realizzare una animazione dove la scritta appaia provenire da fuori dello schermo e che "viaggi" verso l'interno...

Per ottenere questo effetto possiamo usare un parametro **i** da aggiungere alla posizione e alla dimensione del carattere. Generando una successione di schermate con parametro **i** che assuma via via valori piu' piccoli, in questo modo daremo, inoltre, l'impressione che la scritta si muova e diventi piu' piccola come se si allontanasse.

Per ottenere questo funzionamento, possiamo pensare di creare un Metodo **run()** nella classe **Intro** che richiami il metodo **repaint()** ereditato dalla Classe **Canvas** in un **for loop** a cui ogni iterazione il parametro **i** viene decrementato.

Nota: **repaint()** esegue il metodo **update()** che di default semplicemente chiama **paint** dopo aver cancellato l'immagine precedente.

```java
class Intro extends Space {
    private int i = 0;
    
    void run() throws InterruptedException {
       setBackground (Color.BLACK);
       setSize(800, 600);
               
        for(i=100;i>=0;i-=1) {
            System.out.println("i: " + i);
            this.repaint();
            Thread.sleep(50);
        }

    }

    @Override
    public void paint(Graphics g) {
        // scrivi nel canvas la scritta in Rosso 
        g.setColor(Color.red);
        g.setFont(new Font("Bold", Font.PLAIN, 40+i));
        g.drawString("Space Invaders", 100+i, 100+i);
        g.setFont(new Font("Bold", Font.PLAIN, 10+i));
        g.drawString("          by Matteo Palitto", 110+i+i, 110+i+i);
    }

}
```


