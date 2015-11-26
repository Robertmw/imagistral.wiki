# Despre
Dezvoltați o aplicație Web responsivă care permite editarea pozelor de pe rețele sociale sau încărcate de utilizator. Pe lângă setul minimal de pensule, creion, radieră, gradient și posibiltatea de crop, utilizatorii vor putea să deseneze graffiti după un șablon ales de ei sau vor putea aplica filtre și/sau emoticoane/text. Opțional, implementați un algoritm de convertire a pozei în desen/caricatură. Persistența pozelor se va face via autentificare cu una din rețelele sociale.

Aplicația va avea și un perete unde vor fi expuse pozele cu opțiunea de filtrare a acestora în funcție de popularitate, culorile dominante sau data adăugării.

Aplicatia trebuie sa fie user-friendly si securizata (sa asigure protectia informatiilor personale puse la dispozitie de utilizator).

## Echipa
- Mosnegutu Ioana A4
- Turnea Diana B6
- Bicu Vlad A6
- Pamfile Robert A6

## Actorii

Diferite tipuri de utilizator

## Scenarii de utilizare

Pentru toate scenariile de utilizare utilizator la urma initial urmatorii pasi:
1. Utilizatorul acceseaza aplicatia.
2. Se logheaza cu cont si parola.
2.1 In cazul in care utilizatorul nu are creat un cont acesta alege optiunea de a crea un nou cont completand un formular.
2.2 Daca informatiile sunt invalide user-ul va primi un mesaj de eroare, si va putea sa isi reintroduca user-ul si parola pana cand acestea vor fi corecte.
2.3. Daca informatiile exista in baza de date, logarea s-a realizat cu succes si se deschide fereastra principala.

I. Utilizatorul doreste sa editeze o fotografie
Pentru editarea unei fotografii utilizatorul alege optiunea de uploadare foto si apoi se foloseste de meniurile aplicatiei pentru a o edita.

II. Utilizatorul doreste sa creeze o imagine
Pentru crearea unei imagini utilizatorul foloseste optiunea "New Canvas" iar apoi se foloseste de brushurile din meniu.

III. Utilizatorul doreste sa caute o imagine 
Pentru a cauta o imagine utilizatorul va accesa wallul aferent aplicatiei unde va putea cauta prin imaginile uploadate de ceilalti utilizatori, dupa numele acestora sau tagurile aferente. 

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

#### Back-end

##### 1. Node Js

Node.js este o multi-platformă folosită pentru a construi partea de server a aplicaţiilor web. Aplicaţiile Node.js sunt scrise în JavaScript şi pot fi rulate pe cele mai cunoscute sisteme de operare. Acesta oferă comunicare în timp real printr-un I/O API neblocant, fără a suprasolicita serverul cu cereri inutile.