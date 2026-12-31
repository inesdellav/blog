---
title: "Test di ipotesi"
date: "2026-12-29"
description: ""
categories: "matematica"
---

## come si fanno i test di ipotesi?

### cappello filosofico
nella scienza si vogliono rifiutare modelli vecchi sicuramente falsi, per proporne di nuovi e plausibili. Allo stesso modo in statistica vogliamo rifiutare un'ipotesi che sospettiamo sia falsa (detta *ipotesi nulla*) e provare a proporne una che forse è vera, forse no, ma che al momento non sappiamo che sia falsa (detta *ipotesi alternativa*)

### def statistica test
nel test di hp vogliamo stimare un dato che non conosciamo (per esempio la media); per farlo calcolo una statistica di test, cioè un'approssimazione del dato sconosciuto a partire dal campione (per esempio la media campionaria).

### che errori potremmo fare?
l'errore di cui ci frega veramente è l'*errore di primo tipo*, cioè buttare via un'ipotesi che non era da buttare: più formalmente, rifiutare l'ipotesi nulla quando in realtà era vera.

Poi in realtà esiste anche l'*errore di secondo tipo*, cioè non rottamare un'ipotesi che era da rottamare (più formalmente, accettare l'ipotesi nulla quando questa è falsa). Secondo me a pelle ce ne frega di meno perché la verità viene a galla nella vita, se davvero l'ipotesi nulla è falsa allora prima o poi raccoglieremo più dati e riusciremo a rifiutarla. 

#### esempio con le condanne nei processi

errori tipo 1 <=> falsi positivi
errori tipo 2 <=> falsi negativi

### ma quindi come funziona?
Parto dal presupposto che l'ipotesi nulla sia vera. Se fosse vera, allora il dato su cui sto facendo il test sarebbe in un certa regione, che viene detta *regione critica*. Ma è vero che il nostro dato sconosciuto - o meglio l'approssimazione che ne diamo a partire dai dati che abbiamo raccolto - è veramente in questa regione critica? Se la risposta è no, allora vuol dire che l'ipotesi nulla non può essere vera, quindi la rifiutiamo. Se la risposta è sì, allora non possiamo escludere che l'ipotesi nulla sia falsa, ma non è che la accettiamo: semplicemente non la rifiutiamo. (A volte in statistica si dice che si accetta l'ipotesi nulla, ma a me questo termine non piace perché è in contrasto col cappello filosofico che ho fatto all'inizio.)

### Come calcolo questa regione critica?
Di solito per fare un test che non sia ovvio, cioè con una regione critica che non sia microscopica e quindi che renda probabilissimo (dunque poco significativo) rifiutare l'ipotesi nulla.

Imponiamo un *livello di significatività* $\alpha$, e faccio il test in modo tale che il sup della probabilità di fare uno dei due errori nel test sia minore di $\alpha$. Più concretamente, lo scelgo in modo tale che la probabilità che la nostra statistica test sia nella regione critica sia $1-\alpha$. Di solito $\alpha$ viene scelto piccolo, in modo tale che sia grossa la probabilità che la funzione test sia nella regione. Come a dire: se fosse vera l'ipotesi nulla, ci sarebbero grosse probabilità che il nostro campione sia nella regione critica; ma (nel caso in cui rifiuto l'ipotesi nulla, cioè quello che vorrei accadesse) siccome non è nella regione critica allora è più probabile che non sia vera l'ipotesi nulla.

[NB $\alpha$ non è il potere del test? cioè la probabilità di determinare un effetto, ossia rifiutare l'ipotesi nulla
comunque parla del concetto di potere del test]

### Il *p-value*
Ok, ma come faccio a scegliere questo $\alpha$? Volendo potrei sceglierlo quasi 1 e quindi rifiutare in allegria l'ipotesi nulla, anche se magari è vera, commettendo un errore del primo tipo, che è proprio quello che ci tenevamo a evitare. Oppure potrei sceglierlo quasi 0, così almeno i dati non saranno quasi mai fuori dalla regione di accettazione e accetterò sempre il mio test, tanto siamo sempre in tempo a rifiutare.

In altre parole, un test con $\alpha$ troppo vicino a 0 è un test ovvio che ci dice che non sappiamo se l'ipotesi nulla sia vera o no (ma quindi sull'ipotesi nulla ne sappiamo tanto quanto ne sapevamo prima di fare il test); un test con $\alpha$ troppo vicino a 1 è un test che ci dà tante informazioni sull'ipotesi nulla, però probabilmente sono informazioni troppo sbagliate. Un'opinione troppo vaga (cioè $\alpha$ vicino a 0) non ci dà informazioni; un'opinione troppo precisa (cioè $\alpha$ vicino a 1) ci dà molte informazioni ma non si adatta necessariamente alla realtà. $\alpha$ circa 0 è troppo lasco; $\alpha$ circa 1 è troppo rigido.

Ma allora quale $\alpha$ posso scegliere per avere delle informazioni? Quanto lo posso spingere più in là senza fare errori del primo tipo, cioè senza farmi convinzioni precise ma sbagliate?

Il più $\alpha$ da evitare, il più piccolo che dà un errore del primo tipo, è detto *p-value*. Se vogliamo il *p-value* è il non plus ultra delle soglie di significatività: andando oltre otterremmo un test troppo preciso per essere vero.


[inserisci animazione dove disegno la regione di accettazione e cambia a seconda di dove metti il p-value
fai magari un test facile tipo uno con la normale]