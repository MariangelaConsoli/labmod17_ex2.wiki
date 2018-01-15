## Realizzazione base
### Per realizzare il mobile in questione bisogna avere un immagine di riferimento, successivamente procedere con la creazione dei componenti.
### Per la base del mobile creare un parallellepipedo e con l'opzione Edit Poly "Edges" creare dei segmenti che divideranno la superficie in 4, quindi dividire prima con l'opzione "Connect Setting" 
### Ora selezionare le nuove facce create che saranno le "braccia" della base e estruderle.
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/M01.JPG)

### Per creare gli elementi ad incastro presenti sul componente creare nuovi segmenti sulle facce del solido appena creato in modo da creare le superfici dei futuri incastri.
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/M02.JPG)

### Selezionare solo le facce che fanno la "base" agli incastri e estruderle impostando il valore a 2,3.
### Per creare la sporgenza all'estremità che permette l'incastro con gli altri componenti, selezionare le facce superiori estruse e con il comando "Bevel" modificare i valori di Outline e Height per ottenere lo spessore e le altezze desiderate.(io ho impostato il valore di Height a 0,2 e di Outline a -0,02)
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/M03a.JPG)
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/M03.JPG)

### Per ottenere i fori dove andranno avvitate le viti (2 per ogni incastro) per prima cosa dividiamo i nostri incastri in due selezionando i lati più lunghi dell'altezza (alt+r) e impostando a 1 il parametro di "Connect Edges"
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/M04.JPG)

### Creiamo un cilindro di 8 lati con un raggio che rispetti le dimensioni del foro, impostiamo Cup Segments e Height Segments a 1 e eliminiamo tutte le facce tranne la base e la cloniamo. Dopo di che con il comando tassellate selezioniamo entrambe le facce e le dividiamo in 4 in modo da ottenere 8 lati per ognuna come quelli dei poligoni a 8 lati
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/M05.JPG)
### Con l'aiuto degli snap posizionare i 2 poligoni sulle facce precisamente all'incontro tra gli edges e renderli parte dell'oggetto stesso con il comando "Attach"
### Successivamente eliminare le facce del mobile e rimanere solo il poligono. Poi connettere tutti i della faccia con quelli del poligono conil comando "Bridge"
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/M06.JPG)
### Eliminare il poligono centrale, ripetere lo stesso procedimento anche nel lato opposto e unirli creando lo spessore con il comando bridge
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/M07.JPG)
### Con lo stesso procedimento creare anche i fori sulla superficie di base dove andranno avvitate le rotelle.
### Per creare le sporgenze all'estremità del componente selezionare i segmenti  della faccia già presenti e crearne altri due con il comando Connect (2 Segment, 79 Pinch e 0 Slide) e così si viene a creare una superficie interna e estruderla.
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/M08.JPG)
### Infine selezionare tutto il solido e con il comando Simmetry creare anche l'altra metà della base del mobile
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/M09.JPG)

## Realizzazione parte superiore 
### Per realizzare la parte superiore del mobile creare una struttura con le dimensioni di quella inferiore creando solo una metà per poi creare la seconda parte con il comando Simmetry alla fine.
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/PS01.JPG)
### Dopo avere creato la struttura principale, molto simile a quella inferiore già spiegata, bisogna creare i dettagli di incastro posizionati sulle parti interne del solido. Per farlo creiamo nuovi segmenti con il comando "Connect Setting" in modo da formare 3 rettangoli uguali e equidistanti
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/PS02.JPG)
### Selezionare le facce rettangolari create e estruderle con valore 0,45
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/PS03.JPG)
### Fare una nuova estrusione di 0,22 e seleziono con Edges i lati più lunghi della faccia e con Connect Edges creo un nuovo segmento che divide il solido in due 
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/PS04.JPG)
### Seleziono con Edges i lati delle facce laterali e con Connect Edges creo un nuovo segmento che divide il solido in due. 
### A questo punto seleziono i segmenti che devono essere smussati ed applico Chamfer
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/PS05.JPG)
### Con il Comando Simmetry vado a creare anche l'altra parte
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/PS06.JPG)

## Realizzazione gambe
### Per realizzare le "gambe" del mobile, creare un box leggermente più grande degli incastri (Length 1,1 - Width 1,1 e Height 9) e impostare l'Height Segs a un numero tale da ottenere più quadrati sulle superfici (Ad esempio io ho impostato come valore di Height Segs 6). Questo sarà solo la metà della gamba, con il comando Symmetry infine a creare la gamba intera.
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/G01.JPG)
### Selezionare le facce alle due estremità e poi eliminarle in modo da avere un parallelipepedo concavo. 
### Con il comando "Shell" creare lo spessore interno con valore Inner Amount a 0,1
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/G02.JPG)
### Per creare i fori utilizzare lo stesso procedimento di quelli creati negli incastri della base del mobile precendemente spiegati (comandi Tassellete, attach, ecc) sulle prime due facce e successivamente dare spessore con Shell a tutte le facce (0,05)
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/G03.JPG)
### Comando Simmetry per avere il parallelepipedo nella sua interezza e clonare il solido creato 3 volte per avere le 4 gambe del mobile
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/G04.JPG)

## REALIZZAZIONE FILETTATURA VITE
### Creare una spring di altezza 12 che abbia come numero di segmenti del giro 12 e come "turn" 8. Attivo l'opzione "Rectangular Wire in modo da avere delle facce rettangolari modificando i valori di Width e Depth come nell'immagine
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/V01.JPG)
### Cancello le facce interne in modo da ottenere delle superfici piane e non più rettangoli.
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/V02.JPG)
### Con attivo il comando Edit Poly>> Edge, selezionare il lato in basso del primo pezzo della "spirale" e quello sottostante e con il comando "Bridge" si andrà a formare una superficie tra i due.
### Ripetere lo stesso procedimento anche alla fine dell'oggetto con l'ultimo segmento.
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/V03.JPG)
### Poi selezionare tutti i bordi dell'oggetto con il comando "border" di edit poly, e deselezionare con "edge" i bordi delle superfici di unione create precendentemente. A questo punto riutilizzando il comando bridge tutte le superifici si uniranno formando quasi un cilindro. 
### Attivando "Polygon" in Edit Poly, selezionare la terza faccia in alto nella seconda riga e la terzultima faccia nella penultima riga in bassa e selezionare tutte le facce intermedie tra queste 2 estremità con il comando Step Loop.
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/V04.JPG)
### Con il comando Bevel su Local Normal si andranno a formare le sporgenze della filettatura della vite cambiando in modo opportuno i valori della larghezza e dell'altezza (come nell'immagine qui sotto)
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/V05.JPG)
### Selezionare solo i bordi superiori dell'oggetto e con il comando "Allign" allinearli rispetto all'asse z. Ripetere la stessa cosa con i bordi inferiori. 
### Per evitare la formazione di triangoli con l'aiuto dei comandi collalpse e move sposto i punti in modo da avere una continuità dei punti
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/V06.JPG)
### Selezionare gli edges superiori e con il comando Cap Holes chiudere la superficie. Ripetere la stessa cosa anche nel lato inferiore
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/V07.JPG)
### Con Edit Poly>>Polygon selezionare la faccia superiore appena creata e estruderla per creare successivamente la testa della vite.
![](https://github.com/MariangelaConsoli/labmod17_ex2/blob/master/img/tutorial/V08.JPG)