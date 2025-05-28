# P1
* [18/03/25] Comentari: Entrega de la P1 amb documentació
* [18/03-1/04] Comentari: Canvis en html,css,js i wiki per millorar el responsive i la funcionalitat de la web.
# P2
[15/04/25]
Comentari: Aixo es una primera versió
S'han afegit els següents per poder realitzar el control remot amb un dispositiu mòbil: 
* ControlRemoto.html: És l'HTML que veu l'usuari que es connecti per controlar el vídeo. En aquest fitxer, es tenen l'estructura bàsica de visualització i s'anirà modificant dinàmicament mitjançant JS.
* DragPokeball.js: Aquest script permet realitzar l'animació de llançament quan l'usuari faci el llançament de la Pokeball.
* SpinPokeball.js: Aquest script permet que una Pokéball giri en ser pressionada i s'aturi en deixar-la anar.
* controlremoto.js: Script que permet ocultar els controls i mostrar l'escena del llançament de la pokeball

[19/04/25]
Comentari: S'ha afegit el manual d'usuari i d'instal·lació. S'han realitzat modificacion a JS per efectes css.
* ADD: Socket.io
* UPDATED: changes in styles of videos
* UPDATED: control remoto v1

[23/04/25]
Comentari: S'han implementat les comunicacions amb el sockets. Aixo inclou tots els js i modificacions necessaries.
* ADD: Controler msg via sockets
* ADD: Basic Controller Working
* UPDATED: HTML whithout javascript
* ADD: Controller detect pokemon event
* FIX: No token

[25/04/25]
Comentari: Actualització de la wiki, merge al main amb tots els canvis al JS  necessaris per al funcionament.

**Canvis respecte a l'exposició:** S'han arreglat els errors que sortien sobre l'audio d'aparició del Pokémon, s'ha arreglat l'error que hi havia a la cridada del JS per girar la Pokeball.

[25/05/25]
**Canvis per a la recuperació/millora:** Xat global mitjançant WebSockets i s'ha arreglat la IA Online i ara carreguen les descripcions. La IA online s'ha implementat amb els transformers.js.

# P3
[25/05/25]
Implementació dels reproductors DASH.js y HLS.js
* REMOVED: audioPlayer (on es reproduia la música de fons) i els documents javascript
* ADD: manifest y contingut per dur a terme la reproducció de videos de manera adaptativa
* UPDATED: complementary changes to set up tracks and socket behaviour with new players
* ADD: Theta IPFS link selectable as a player
* ADD: music now inserted into manifest!
* ADD: Global notifications chat. Now you can see which kind of pokemons users capture in their matches
* ADD: fullScreen option in controller

