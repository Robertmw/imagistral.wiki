## Tehnologii folosite

#### Front-end

##### 1. React Js

React.js este dezvoltat de Facebook şi reprezintă intreaga interfaţă a Instagramului şi, după cum au anunţat cei de la Facebook, încă 15 000 de componente în interfaţa de la Facebook.

React este un ansamblu de concepte şi librării transformat rapid într-un mod de dezvolta interfaţa web. Ideea din spatele lui este împărţirea elementelor dintr-un site în componente independente ce pot fi refolosite oricând fără să afecteze celelalte componente.

Adevăratul lucru impresionant din spatele React-ului îl reprezintă concepul nou de virtual DOM, concept ce realizează randarea elementelor super repede dar şi controlabil. Pentru a observa schimbările din model şi să le aplicăm în DOM trebuie să fim atenţi la 2 lucruri:
	- Când modelul s-a schimbat;
	- Ce element din DOM trebuie adaptat;

Pentru primul lucru, React foloseste un Observer în locul ‘dirty checking’, de aceea nu trebuie să calculeze ce s-a schimbat. Pentru al doilea lucru, React construieşte în memorie o reprezentare a DOM-ului şi calculeaza ce nod trebuie updatat încercând să păstreze cât mai multe elemente intacte.

Deoarece componentele React reprezinta doar JavaScript, acesta vine cu o nouă sintaxă pentru HTML şi anume JSX ceea ce reprezintă HTML în JavaScript. 
Ideea folosirii acestui limbaj este de a ţine totul într-un singur loc, fără fişiere separate de HTML.

##### 1.1 Flux 

Deoarece React reprezinta doar View din MVC, Flux completează Modelul si Controllerul utilizând un data flow unidirectional. Aplicaţiile bazate pe Flux au trei părţi majore: 
- Dispatcher
- Store
- View

Când un utilizator interacţionează cu un view, acesta (n.r. view-ul) propagă o acţiune prin dispatcher către store-urile ce ţin datele şi logica aplicaţiei care mai departe updatează toate view-urile ce sunt afectate.

Pe lângă aceste framework-uri, pentru un process de dezvoltare al aplicaţiei ne putem folosi şi de unele librării cum ar fi:
- **Underscore.js:** Underscore este o librărie ce oferă o multitudine de functional programming helpers fără a extinde obiecte built-in. Este răspunsul la întrebarea: “Dacă mă aşez în faţa unei pagini HTML goală şi vreau să fiu productive imediat, de ce am nevoie?”.
- **Babel:** Babel este un compilator pentru ECMAScript 6. Deoarece browserele nu suportă decât partial ES6, pentru a ne putea folosi de îmbunătăţirile aduse trebuie să compilăm codul în ES5.
- **ESLint:** Este un linting utility pentru JavaScript, un tip de analiză statică ce este frecvent folosită pentru a găsi pattern-uri problematice sau cod care nu aderă la anumite reguli de stil.

##### 2. Canvas

Deoarece proiectul are la bază desenarea de obiecte 2D, evident pentru partea de desem vom folosi Canvas. 

##### 2.1 Fabric Js

Fabric JS este o librarie Javascript care faciliteaza interactiunea cu elementul `canvas` din HTML5, oferind suport pentru multe din functionalitatile pe care vrem sa le implementam.

##### 3. CSS

Cascading Style Sheets, sau CSS pe scurt, este un standard simplu al zilelor noastre, ce ofera designerilor/programatorilor un mod eficient de a controla modul de prezentare a paginilor "WEB". In zilele noastre CSS a ajuns sa fie in mod primar, un limbaj folosit exclusiv doar pentru web design. 

##### 3.1 LESS Preprocessor

LESS este un limbaj dinamic de foi de stiluri care se compileaza in limbaj CSS. Acesta vine cu o serie de features cum ar fi: nesting, variabile, mixins, functii si operatii etc.

#### Back-end

##### 1. Node Js

Node.js este o multi-platformă folosită pentru a construi partea de server a aplicaţiilor web. Aplicaţiile Node.js sunt scrise în JavaScript şi pot fi rulate pe cele mai cunoscute sisteme de operare. Acesta oferă comunicare în timp real printr-un I/O API neblocant, fără a suprasolicita serverul cu cereri inutile.