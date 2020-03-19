## SPRITEs
Uno sprite e' una matrice di immagini che normalmente rappresentano un oggetto/personaggio animato nel gioco.

Se per esempio vogliamo un omino che cammina, nella matrice avremmo le immagini dell'omino con la posizione delle gambe  nelle varie posizioni durante la camminata

![image](https://user-images.githubusercontent.com/56297329/77118343-4794d000-6a34-11ea-9527-0db5ac06f892.png)


Per il nostro videogioco, per mantenerlo semplice, avremo 2 semplici immagini: una per l'astronave (ship) e una per gli alieni (alien).

Eventualmente potremmo aggiungere altre immagini (che sara' compito degli studenti) per magari mostrare l'esplosione di un alieno quando colpito...

Per poter caricare le immagini che ci servono, possiamo utilizzare le seguenti istruzioni
```
            alien = ImageIO.read(new File("/root/NetBeansProjects/spaceInvaders/alien.png"));
            ship = ImageIO.read(new File("/root/NetBeansProjects/spaceInvaders/ship.png"));
```
Per poterle aggiungere al nostro Canvas
```
            g.drawImage(alien, X, Y, W, H, null);
```
alien e' la variabile contente l'immagine dell'alieno

X e Y sono le coordinate relative all'angolo superiore sinistro dello schermo/finestra

W e H sono le dimensioni in pixel per la Larghezza(Width) e Altezza(Hight) che vogliamo l'immagine occupi (l'immagine verra' ridimensionata per avere le suddette dimensioni)

## inserire 10 alieni in fila
Usando un semplice for loop possiamo posizionare 10 alieni un di fianco all'altro
```
        for (int k = 0; k < 400; k += 40) { // numero di alieni da disegnare
            g.drawImage(alien, n * 4 + k, H, 50, 50, null);
        }
```
Nota: X e' sostituita dalla seguente espressione `n * 4 + k` dove 
* `n * 4` posiziona il primo alieno sullo schermo (visto che andranno da destra a sinistra e poi da sinistra verso destra, n sara' un numero che crescera' fino ad un certo valore e poi decrescera' fino a 0
* `k` che da 0 arriva a 400 in salti di 40 determina la posizione degli altri 9 alieni distanziati di 40 pixel l'uno dall'altro

Nota: Y e' sostituita da H (Height) e determina a che altezza la fila di alieni viene inserita nella finestra. H iniziera' da valore 0 (in cima alla finestra) e crescera' (facendo cosi' scendere gli alieni verso il basso) per poi ritornare a 0 una volta raggiunto il fondo dello schermo (600).

Quindi, ricapitolando, n determina la posizione sull'asse delle X della fila di alieni e H la posizione sull'asse Y nella finestra del gioco.

## Ship
L'astronave sara' visualizzata sulla parte bassa dello schermo e potra' essere mossa a destra e a sinistra premendo dei tasti.
```
g.drawImage(ship, Sx, 550, 50, 50, null);
```
* **ship** e' la variabile contenete l'immagine dell'astronave
* **Sx** e' la posizione X dell'astronave
* **550** e' la posizione Y dell'astronave (fondo finestra)

Il valore di **Sx** e' determinato dall'utente che preme i tasti

## Tastiera
Il nostro codice si deve registrare per ricevere i tasti dalla tastiera.

La tastiera viene gestita dal Sistema Operativo, e noi dobbiamo richiedere al sistema operativo di informarci quando un tasto viene premuto mentre la nostra finestra e' attiva.

```
        addKeyListener(new KeyInputHandler());
        // request the focus so key events come to us
        requestFocus();
```
1. aggiungiamo il codice per ricevere dal S.O. le notifiche della tastiera e forniamo come parametro l'oggetto responsabile a gestire le notifiche ricevute (KeyInputHandler)
2. Richiediamo di inviare le notifiche a noi quando la nostra finestra e' attiva

### gestire le notifche della tastiera
```
class KeyInputHandler extends KeyAdapter {
}
```
La classe che creiamo per gestire la tastiera **estende** la classe **KeyAdapter**

Ci sono 3 metody che vengono eseguiti quando un tasto viene premuto:
```
// Viene eseguito quando un tasto e' premuto ma non ancora rilasciato
public void keyPressed(KeyEvent e) {
}
```
```
// Viene eseguito quando un tasto e' stato rilasciato
public void keyReleased(KeyEvent e) {
}
```
```
// Viene eseguito quando un tasto e' premuto e poi rilasciato
public void keyTyped(KeyEvent e) {
}
```
In tutti e 3 i metody riceviamo **e** che contiene le informazioni di dettaglio del tasto.

Se per esempio volessimo sapere se il tasto che e' stato premuto e' la freccia destra:
```
if (e.getKeyCode() == KeyEvent.VK_RIGHT) {
    System.out.println("RIGHT");
    Space.rightPressed = true;
}
```

NOTA: `KeyEvent.VK_RIGHT` e' una costante che rappresenta il tasto **freccia destra**.

NOTA: la variabile `Space.rightPressed` e' una variabile di tipo **STATIC** della classe **Space** che e' la classe che estende la classe Canvas... Questo mi permette di vedere quando il tasto viene premuto anche dal codice all'interno della classe **Space**.

NOTA: voglio settare la varibile `Space.rightPressed` al valore **TRUE** quando il tasto e' premuto, e al valore **FALSE** quando il tasto e' rilasciato.

A questo punto basta incrementare o decrementare il valore della varibile **Sx** dell'immagine dell'astronave cosi' da generare il movimento dell'astronave...
```
        if(leftPressed) Sx -= 10;
        if(rightPressed) Sx += 10;
        if(Sx > 750) Sx = 750;
        if(Sx < 0) Sx = 0;
```