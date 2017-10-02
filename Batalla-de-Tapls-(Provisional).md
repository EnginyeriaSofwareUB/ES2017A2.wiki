## Introducció

El joc es desenvolupa en una granja on els protagonistes principals són talps i altres animals de l'hort.
Els principals atacs dels animals no és altra cosa que hortalisses de l'hort, com poden ser tomàquets, cebes, albergínies, pebrots i pastanagues.

## Aspectes Fonamentals

La idea bàsica del joc és la mateixa que en el joc del Worms, on els personatges d'un equip llancen objectes amb la intenció de destruir l'equip contrari. Aquests personatges seran animals de l'hort i els objectes que es llençaran entre ells seran hortalisses. 

Així doncs es tracta d'un joc d'estratègia per torns de 2 jugadors. Cada jugador disposa de n animals (que poden ser repetits) on cada animal té unes característiques pròpies i unes de comunes. Disposa també d'un inventari d'hortalisses que es podrà anar omplint abans de cada partida mitjançant una tenda. La moneda del joc serà la puntuació obtinguda a cada partida. 

El mapa serà en 2 dimensions amb una possible ampliació a 2,5D. Els animals tindran un estil de llançament d'hortalisses semblant al d'Angry Birds, amb presència d'un possible vent i amb la destrucció del terreny. Hi ha la possibilitat que caiguin objectes del cel (bons i dolents) per tal de donar dinamisme al joc. 

Els personatges tenen una quantitat de vida prefixada. El fet que una hortalissa toqui a un animal implica que perdrà una certa quantitat de vida. El personatge morirà quan no tingui més vida. Vam decidir que els animals aliats i el llançador poden prendre mal del propi equip, també. La distribució inicial dels animals (dels dos equips) dins el terreny (o mapa) serà aleatòria. 

## Flux del joc

El jugador començarà picant "Play" i definirà el nombre d'animals que vol portar al camp de batalla (mínim 1 i màxim 6). Llavors, en paral·lel, se seleccionaran els personatges que volen fer jugar: hi haurà dos cursors que seran controlables amb les tecles de fletxa i les tecles a,s,d,w. Segons els punts que tingui cada jugador, procediran a la compra d'hortalisses. Cal tenir en compte que, com direm després, el jugador pot visitar el seu inventari durant la partida, però no podrà afegir-hi munició. Seguidament, se seleccionarà el mapa que volen jugar i després començarà la partida. 

El transcurs de la partida es dividirà en rondes i cada ronda tindrà diferents torns. El joc es podrà posar en pausa. 

### Torn

S'inicialitza un temporitzador a 30 segons (quantitat variable a definir quan haguem fet les primeres proves). Durant aquest temps, el jugador pot realitzar una sèrie d'accions en un ordre concret: es pot moure i després, atacar disparant una hortalissa. Un cop ha disparat, s'acaba el torn encara que quedi temps disponible. Si el temporitzador s'acaba, el torn finalitza encara que el jugador no hagi llançat. Un cop el jugador ha disparat, podrà consultar el seu inventari per canviar l'hortalissa que llançarà al següent torn. Abans de disparà, també tindrà la possibilitat de consultar l'inventari. 

El primer jugador que es quedi sense animals al terreny de joc, perdrà. Es farà aquesta comprovació després de cadascun dels torns. 

### Ronda

Quan comença la partida, s'escull aleatòriament quin serà el jugador que actuarà primer. 

Quan comença la ronda, se selecciona, també aleatòriament, un animal del jugador que ha de començar a dispara. Aquest animal realitza el seu torn, que ja hem comentat més amunt. Seguidament, se selecciona aleatòriament un animal de l'altre jugador i realitza el seu torn. Després, aquesta dinàmica segueix, però tenint en compte que dos animals del mateix jugador no jugaran més d'una vegada, és a dir, que sempre se selecciona un animal entre els animals que no han actuat en l'actual ronda. 

Aquesta dinàmica segueix fins que el personatge amb menys animals al terreny de joc els ha fet actuar a tots, és a dir, si el jugador 1 en té 3 i el 2, en té 2, aquesta ronda tindrà 4 torns: dos pel jugador 1 i dos pel jugador 2. En el cas que durant aquest temps, el jugador 2 perd un animal, el jugador 1 continuarà tenint 2 torns i el jugador 1, 1. Quan es comenci una nova ronda, s'igualaran els torns i llavors el jugador 1 només en tindrà 1, de torn. 

Acaba ara la ronda. Cau algun objecte del cel (extres pels personatges) o passa quelcom que pot perjudicar als dos equips, el que hem anomenat com un "desastre natural". 

Comença ara la següent ronda. Els jugadors podran moure estratègicament els seus animals per "agafar" els objectes que han caigut del cel. El primer que el toqui, es queda la millora. Començarà el jugador que no ha començat l'anterior ronda, és a dir, que els jugadors comencen de manera alternada cadascuna de les rondes, triant aleatòriament qui comença la primera. 

## Disseny dels elements del joc

Les hortalisses i els diferents animals seran modelats en Blender. En el cas dels animals, se'ls afegirà un esquelet perquè pugui ser fàcilment animat des de Unity. El fons de la partida serà dissenyat usant Photoshop amb la possibilitat d'afegir elements creats amb Blender.

## Característiques de joc

L'usuari, a l'entrar, podrà iniciar una nova partida, canviar paràmetres d'audio (i vídeo) i obrir la tenda per comprar hortalisses. 

- En el menú d'iniciar partida, es podrà seleccionar el mapa. Un cop seleccionat el mapa, es donarà l'opció de seleccionar el personatge (o llista de personatges) per formar l'equip d'atac. Inicialment, serà un joc 1 contra 1, però es dissenyarà internament perquè ben aviat es permeti jugar n contra n animals. 

- En el menú de canvi de paràmetres, es podrà, en principi, tancar l'audio del joc i activar o desactivar la música de fons. 

- En el menú de la tenda, l'usuari podrà comprar hortalisses per afegir-les al seu inventari. Es mostrarà el seu inventari juntament amb les hortalisses disponibles amb el seu preu. Com hem dit abans, la moneda del joc serà la puntuació que es vagi acomulant a les partides que s'han jugat. Es podrà tenir de 0 a més hortalisses de cada tipus, tenint-ne una amb disponibilitat infinita i gratuïta (la que sigui més feble en característiques de "destrucció"). 

Durant la partida, l'usuari podrà visualitzar el seu inventari, però no podrà comprar hortalisses. És un joc per torns, per tant, mentre el contrincant actua, l'usuari no podrà fer cap de les accions que ara descriurem. Cada torn disposarà de 30 segons per seleccionar el personatge i realitzar una d'aquestes dues accions: moure's o disparar. Un cop el jugador hagi disparat, es canviarà de torn encara que quedi temps. Si durant aquests 30 segons, l'usuari no ha disparat, hi haurà canvi de torn. Durant el torn que actua el contrincant, el jugador podrà visualitzar l'inventari per poder preparar la següent estratègia. El joc acabarà quan un jugador hagi liquidat tots els animals del seu contrincant. 

Cada personatge disposarà de característiques que els diferenciaran entre ells. Tenim pensat començar amb un sol personatge, però amb la idea d'afegir-ne més ben aviat.

Personatges i característiques:

- Talp: 
    Força de llançament: 10
    Vida: 40
    Armadura: 10

Hortalisses i característiques

- Tomàquet:
    Pes: 10
    Mal: 2
    Radi d'acció: 2 

- Pastanaga:
    Pes: 7
    Mal: 3
    Radi d'acció: 1

- Ceba:
    Pes: 9
    Mal: 6
    Radi d'acció: 4

- Albergínia:
    Pes: 3
    Mal: 3
    Radi d'acció: 5

- Pebrot:
    Pes: 2
    Mal: 2
    Radi d'acció: 5

Quan s'acabi la partida, apareixarà una pantalla amb el missatge de victòria o derrota i la puntuació obtinguda a la partida. Hi haurà un botó per anar a la pantalla principal, un altre per anar a la tenda i un tercer per tornar a jugar, que portarà a l'usuari a la pantalla per seleccionar el camp de joc de la següent partida, tal com ho fa el botó de nova partida de la pantalla principal. 

## Animacions

Els personatges, el talp i els altres animals que dissenyarem, tindran un esquelet dissenyat amb Blender perquè puguin ser fàcilment animants des de Unity. Tindrà dues postures principals: la de disparar (primera foto) i la de caminar o desplaçar-se (segona foto). Hi haurà una transició entre les dues postures. 

Les hortalisses no tindran cap mena d'animació pròpia; tant sols, durant el llençament, tindran una rotació sobre el pla de la pantalla. 

(TODO explosions / destrucció del terreny)

## Esbossos de diferents elements

![](https://github.com/EnginyeriaSofwareUB/ES2017A2/blob/master/dissenys/hortalisses_png/IMG_20170924_200712.jpg)
![](https://github.com/EnginyeriaSofwareUB/ES2017A2/blob/master/dissenys/hortalisses_png/IMG_20170924_200728.jpg)
![](https://github.com/EnginyeriaSofwareUB/ES2017A2/blob/master/dissenys/hortalisses_png/alberg%C3%ADnia_2.png)
![](https://github.com/EnginyeriaSofwareUB/ES2017A2/blob/master/dissenys/hortalisses_png/ceba.png)
![](https://github.com/EnginyeriaSofwareUB/ES2017A2/blob/master/dissenys/hortalisses_png/pastanaga.png)
![](https://github.com/EnginyeriaSofwareUB/ES2017A2/blob/master/dissenys/hortalisses_png/pebrot.png)
![](https://github.com/EnginyeriaSofwareUB/ES2017A2/blob/master/dissenys/hortalisses_png/tomaquet.png)
![](https://github.com/EnginyeriaSofwareUB/ES2017A2/blob/master/dissenys/paisatges/paisatge_test_1.png)