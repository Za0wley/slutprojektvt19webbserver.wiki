**## 1. Projektbeskrivning**
Projektet ska vara ett forum, tänkt vara likt flashback eller reddit. Forumet ska ge användare funktionen att registrera sig, logga in, skapa inlägg, kommentera på andra inlägg samt kunna redigera sitt konto såsom namn, email. 

**## 2. Vyer (sidor)**
Appen ska ha en hemsida, där man ska kunna se alla inlägg som blivit upplagda samt att kunna logga in eller registrera sig på den sidan. Den ska även ha en sida för användarens konto, en redigerings sida där användaren kan ändra konto uppgifter osv. Varje inlägg ska också ha en egen sida.

-Hemsida(alla inlägg + log in / sign up
-Specifikt inlägg
-Konto redigering

**## 3. Funktionalitet (med sekvensdiagram)**

**## 4. Arkitektur (Beskriv filer och mappar)**
Mapp strukturen ser ut såhär

slutprojektvt19webbserver

-app.rb #ruby filen och koden för appen
-er diagram.png #bild på er diagram
 -db #mapp för databas filen, här ifrån tas och sätts in alla data in och från databasen
  -database.db #själva databas filen
 -public #mapp för css filer, har dock inga css filer

 -views #mapp för slim filer
  -index.slim #denna filen är hemsidan
  -layout.slim #denna filen är för HTML kod
  -posts.slim #denna filen är för sidan med alla inlägg
  -cposts.slim #denna filen är för sidan där man skapar inlägg
  -login.slim #denna filen är för post knappen där man loggar in
  -ped.slim #denna filen är för sidan där man redigerar och kan ta bort sin profil från databasen
  -profile.slim #denna filen är för sidan där man ser sin egna sida
  -reg.slim #denna filen är för sidan där man registrerar sig

**## 5. (Databas med ER-diagram)**
ER DIAGRAMMET LIGGER I PROJEKT MAPPEN 