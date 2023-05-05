En aquesta practica he creat el joc basic del memory amb Phaser introduint diferents modes de joc.
Mode 1: Aquest és el mode simple. Començara amb la dificultat i el numero de parelles cartes escollits en les opcions, o normal i 2 parelles cartes si no s'escull res. La dificualtat canvia varis espectes:
   -Facil: Es mostra durnat 1.5s i resta 10 punts per error
   -Mig: Es mostra durnat 1s i resta 20 punts per error
   -Dificil: Es mostra durnat 0.5s i resta 30 punts per error
Mode 2: En aquest mode es comença amb 2 parelles de cartes, resta 1 punt, i es mostra cada 1s. Quan es supera un nivell, es resta 0.2s al temps de mostra i resta un punt més. Cada 5 nivells es suma una parella de cartes i es reinicia el temps de mostra fins a haver-hi 6 parelles, despres el temps es resta fins arribar a 0s.

El sistema de carregar la partida, esculls quina partida guardada continuar i si tornes a guardar es sobreescriu la partida.
El ranking mostra depent dels nivells compeltats i, si estan en el mateix, depenen de la puntuació.