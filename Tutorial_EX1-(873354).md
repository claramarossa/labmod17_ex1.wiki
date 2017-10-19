//_Immagine 1_: 
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipa1.png?raw=true)

//**Step 1**, immagine 1, inserire reference images: inserisco tre immagini:creo tre piani e li posiziono ortogonalmente tra loro. Dimensioni come il rapporto lunghezza/altezza della foto. (Esempio: foto di 4032x2268 pixel >> piano di 403,2x226,8).
Poi: material editor > standard > bitmap > scelgo foto > collego diffuse > assign to selection > show shaded material.

**PREMESSA**: pipa divisa in tre parti:
* "_parte superiore testa_": parte con incavo per tabacco (fornello), tronco di cono.
* "_parte inferiore curva_": base+cannello della pipa, cilindo ruotato e scalato progressivamente.
* "_manico_": bocchino+dente del boccino pipa, cilindro estruso secondo una spline e "appiattito" per creare il dente.
Anche per la modellazione digitale ho diviso il lavoro in queste tre parti, nominando gli oggetti in quest'ordine.

//_Immagini 2/3/4_:
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipa2.png?raw=true)
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipa4.png?raw=true)
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipa5.png?raw=true)

//**Step 2**, immagini 2/3/4, parte superiore testa: utilizzando come riferimento l'immagine dall'alto, creo un tronco di cono:
* create > cone > base, top > parametri: 8 lati (sufficienti per la curvatura con il turbosmooth a 2 iterations e utili per pezzo finale ottagonale della parte successiva).
* convert to: editable poly > applico edit poly modifier.
* polygon mode: tolgo faccia superiore ed inferiore.
* edge mode > seleziono edge in alto > loop > scale tool (R) + shift per creare piano interno (buco della pipa) > move tool (W) + shift in giù per chiudere buco (scale/rotate/move per aggiustarlo mentre creo una specie di "conca in dentro" alla parte superiore.
* edge mode > seleziono edge in basso > loop > scale tool + shift + drag per creare piccolo cerchio concentrico. Lo estrudo ancora una volta verso il basso (per avere un punto di riferimento per altra parte della pipa).

//_Immagini 5/6/7/8_:
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipa6.png?raw=true)
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipa9.png?raw=true)
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipa10.png?raw=true)
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipa11.png?raw=true)

//**Step 3**, immagini 5/6/7/8, parte inferiore curva: 
* shift+move e trascino per clonare gli ultimi due loop di edges della parte superiore (nuovo oggetto, nominato "parte inf curva").
* edit poly modifier > edge mode > seleziono il ring esterno di edges e modello verso il basso. 
Scale/rotate/move + shift (e non) per direzionare il cilindro verso il basso e restringerlo gradualmente. 
_NB_: realizzato usando principalmente la front view per le dimensioni e la perspective view per le proporzioni generali e una topologia ottimale. Così facendo, arrivo ad avere un cilindro con diametro inferiore rispetto a quello di partenza, ma con ancora otto lati, utili per creare la forma ottagonale finale del pezzo. Alla fine: border mode > select border > cap button, per "chiudere" la superficie ottagonale.

//_Immagini 9/10/11/12_:
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipa12.png?raw=true)
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipa13.png?raw=true)
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipa14.png?raw=true)
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipa15.png?raw=true)

//**Step 4**, immagini 9/10/11/12, manico: 
* clono superficie ottagonale della parte precedente. 
* seleziono poligono clonato > polygon mode > extrude along a spline button > settings: tutto a zero, check su "segui la normale" > pick spline: scelgo la spline da seguire (creata in precedenza usando create > shapes > curve e seguendo (front vp) l'andamento curvo dell manico) > click ancra su poligono e 3DsMax estrude la forma secondo quella spline. 
* edge mode > seleziono tutta la parte del manico > edit geometry: detach (era ancora tutto insieme ala parte curva)
* hierarchy tab > affect pivot only > centre to object (cambio il pivot, era ancora nella stessa posizione dell'elemento precedente). 
* edge mode: seleziono + canc, per eliminare parte finale superflua del polgono estruso.
* move, scale, rotate (+ shift) per aggiustare la posizione degli edges. Due consigli: seguire l'andamento della curva dalla front vp e usare lo scale tool su asse x per "schiacciare" parti finali dell'elemento.

//**Step 5**, i dettagli: 
* _DENTE_: parte finale del manico. Estrudo gli edges finali del manico, chiudendo la forma con una specie di "ovale" (W/E/R tools + shift). Chiudo la forma: border sub-object mode > cap. Seleziono edges più esternie opposti tra loro, al centro del'ovale e li scalo per "schiacciare" la forma e ottenere un elemento più affilato. Eseguo un swift loop per aggiungere edges dove necessito di una curva meno rotonda.
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipadentebocchino%20(1).png?raw=true)
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipadentebocchino%20(2).png?raw=true)
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipadentebocchino%20(3).png?raw=true)
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipadentebocchino%20(4).png?raw=true)
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipadentebocchino%20(5).png?raw=true)
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipadentebocchino%20(6).png?raw=true)
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipadentebocchino%20(7).png?raw=true)

* _COLLEGAMENTO MANICO-CANNELLO_:
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipa16.png?raw=true)
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipa17.png?raw=true)
//edge mode > seleziono ultimo anello di edges (loop tool, selection panel) > scale + shift per stringerlo verso l'interno > move + shift per estrudere il cilindro più piccolo > cap tool per chiudere la forma. (Posso così poi spostare la parte del manico per farla combaciare con la parte del cannello e avere comunque la parte cilindrica più piccola visibile).

* _INCISIONE SU FORNELLO_: swift loop per aggiungere edges > ne aggiungo quattro > estrudo appena verso l'interno le due file di edges centrali per ottenere una piccola conca. 
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipadettaglio2.png?raw=true)
https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipadettaglio2a.png?raw=true

* _CURVATURA BORDO FORNELLO_: seleziono loop di edge "più in alto" e estrudo ancora appena verso l'alto per avere un bordo più marcato. 
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipadettaglio1.png?raw=true)

* _ALCUNI LATI PIU' AFFILATI DEL MANICO_: swift loop per posizionare edges dove necessito di parti affilate. 
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipasharpedges%20(1).png?raw=true)
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipasharpedges%20(2).png?raw=true)
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipasharpedges%20(3).png?raw=true)

//_VIEW FINALE, CON TURBOSMOOTH_:
![](https://github.com/claramarossa/labmod17_ex1/blob/master/img/tutorial/tutpipaturbosmoothfinale.png?raw=true)