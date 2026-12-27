---
title: "La legge di gruppo delle curve ellittiche"
date: "2026-12-27"
description: "i punti delle curve ellittiche sono un gruppo!"
categories: "matematica"
---
## Cosa sono le curve ellittiche?
Ci sono tanti modi di definire le curve ellittiche: quello che consideriamo stavolta è quello più semplice, e cioè l'insieme dei punti di una curva del tipo $y^2 = x^3 + Ax+ B$.

In che senso? I punti sono le coppie $(x,y)$, dove $x$ e $y$ sono due numeri che soddisfano l'equazione sopra. Ma in che insieme sono questi numeri? Per ora prendiamoli nell'insieme più semplice da gestire, perlomeno quello che viene visto più spesso alle scuole superiori, e cioè i numeri reali.

(Poi parleremo anche di cosa succede quando $x$ e $y$ appartengono ad altri insiemi numerici, per esempio i numeri complessi oppure un campo finito.)

## Come trovare i punti di una curva ellittica?
Prendiamo per esempio la curva ellittica $y^2 = x^3 + x +6$.
Di sicuro le appartengono i punti $A = (2,4)$ e $ B = (3,6)$. Come facciamo a trovare altri punti?

Se considero la retta passante per $A$ e $B$ (cioè la retta $y = 2x$), può avere una terza intersezione con la nostra curva? Cerchiamola. Considero
\[ y^2 = x^3 + x + 6, y = 2x \implies x^3 - 4x^2 +x +6 = 0\]

Osservo poi che per ogni $a,b,c$ reali
\[(x-a)(x-b)(x-c) = x^3 - (a+b+c)x^2 + (ab + bc + ac)x -abc\]
In altre parole *l'opposto* del coefficiente di x^2 ci dà la somma delle tre radici. Due ce le ho già, $x_A = 2$ e $x_B = 3$, quindi
\[a+b+c = 2+3+c = 4 \implies c = -1\]

Ottengo quindi che $y = 2x \implies y = \pm -2$; in altre parole $C = (-1,-2)$.

Questo metodo per trovare punti (razionali, in questo caso) di una curva ellittica è molto antico, perché era noto già al matematico greco Diofanto; per chi volesse approfondire, ne parla meglio di me Washington in *Elliptic curves, number theory and cryptography*.

## Come potrei definire un'operazione sui punti?
Una cosa che dà sempre soddisfazione a noi matematici è scoprire che c'è un'operazione su un insieme, perché se ci pensiamo la matematica è proprio lo studio delle operazioni. Meglio ancora se quell'insieme si rivela un gruppo: un insieme con un'operazione che sia associativa, abbia un elemento neutro e abbia inversi per tutti gli elementi non neutri.

Ma quale potrebbe essere l'operazione che rende la nostra curva ellittica proprio un gruppo? Intanto: come la chiamo questa operazione? Facciamo *+*? Mi piace, dopotutto la somma è la prima operazione che incontriamo nella nostra vita matematica, da bambini alle elementari.

Ma non distraiamoci troppo! Come definisco questa somma? Forse posso provare un ragionamento simile a quello di prima: dire che $P+Q$ sia proprio la terza intersezione della retta passante per $P$ e $Q$ con la curva.

Allora cosa succede se sommo un punto con sè stesso? La retta che passa per un punto e sè stesso è la tangente rispetto alla curva, quindi in quel caso mi basterebbe prendere l'intersezione tra la tangente e la curva.

Questa operazione sembra molto promettente ma in realtà non è così bella, perché ha un problema che sembra piccolo ma in realtà è abbastanza grosso. Chiamiamo $R$ la terza intersezione tra la curva e la retta $PQ$. Allora però succedono queste due cose:
\[(p+q)+r = r+r\]
\[p+(q+r) = p+p\]

È vero? In generale no, come potete vedere nella figura [che quando sarò grande inserirò]

In matematica ci capita spesso di avere a che fare con operazioni che non siano commutative, non è bellissimo ma lo possiamo affrontare, ma operazioni *non associative*? Fanno un po' schifo. 

### Ma quindi quest'operazione?
Proviamo a vedere se riusciamo a riciclare questa idea della tangente. Se riflettessimo rispetto all'asse x?

Vediamo se effettivamente è associativa. 
\[(P+Q)+R = [\text{calcoli calcoli calcoli} = P+(Q+R)]\]

Effettivamente è associativa! Yuhuu! Una spiegazione chiarissima.

(Per chi volesse leggersi una spiegazione vera può guardare su *The Arithmetic of Elliptic Curves* di Silverman. Dovrebbe esserci anche una spiegazione che usa il teorema di Riemann-Roch, ma ci riaggiorneremo quando avrò capito il teorema di Riemann-Roch.)

### Ci sono *davvero* sempre tre intersezioni?
La storia che ci sono sempre tre intersezioni tra una retta e la curva forse vi puzza un po' di bruciato, e in effetti avete ragione: prendete per esempio il caso delle tangenti, che hanno due intersezioni con la curva. Anzi, a volte ci sono addirittura rette che hanno solo un'intersezione: che cosa succede per esempio se faccio il doppio di questo punto?

[fotina di un punto dove la tangente va a infinito]

Dove si intersecano la retta e la curva? Da nessuna parte.

Ma non perdiamoci d'animo! Siamo matematici, no? E come fanno i matematici quando non riescono a trovare qualcosa? Introducono un simbolo che è esattamente la cosa che stanno cercando. [^1] E quindi dove si incontrano in senso lato la retta e la curva? A infinito. Questo fantomatico punto dove la retta e la curva si incontrerebbero potremmo chiamarlo proprio così: infinito. Molto suggestivo!

[^1]: Quante volte noi matematici l'abbiamo sfangata così: la radice di -1 (e le radici in generale), pi greco, i polinomi (quella $x$ vuol dire semplicemente "numero misterioso che stiamo cercando"), ma in senso più ampio anche gli integrali, se ci pensi, un integrale è proprio quella funzione che toh! ha come derivata esattamente la funzione che c'è oltre al segno di integrale. (Gli analisti non sono molto contenti della mia definizione, però vabbè, questo è il mio sito e io faccio algebra nella vita.)

(Tra l'altro questo nome in realtà è più profondo di quello che sembrerebbe a prima vista: una curva ellittica si può anche definire come una curva su un piano proiettivo che abbia almeno un punto razionale. L'infinito della curva è quindi proprio l'infinito del piano proiettivo. Ma a questo potremmo dedicare un altro post.)

Ma come si comporta questo fantomatico infinito nella somma? Cosa succede se sommo questo punto che non è niente a un punto normale? A ben pensare ci capita spesso di sommare un numero che non è niente ai numeri normali, questo numero che non è niente si chiama zero e ha una storia molto interessante, e soprattutto ha la proprietà che se lo sommo a un altro numero ottengo il numero di partenza. È così anche per il nostro infinito? Salta fuori che la risposta è sì. (La spiegazione penso sia ancora sul Silverman, dopo ripasso e vi faccio sapere.)

Questo infinito forse non è così campato per aria: cosa succede per esempio se sommiamo questi due punti? [foto della somma di due punti uno l'inverso dell'altro]. 
La terza intersezione non c'è. È quel fantomatico infinito, appunto.

Ma quindi per ogni punto, se prendo il simmetrico rispetto all'asse x come in foto ottengo un inverso? (Traducendo dal matematichese: se ho un punto $P$ e considero $P'$ il punto simmetrico a $P$, è vero che $P+P' = \infty$?) Effettivamente sì, per dei pazzi calcolozzi che non saprei bene replicare.

Ma quindi, ripensando a quel discorso che ho fatto prima... ho ottenuto **un gruppo!!** Yuhuu!!


