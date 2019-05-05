Mapp strukturen ser ut såhär 

slutprojektvt19webbserver
- app.rb #ruby filen och koden för appen

 -db #mapp för databas filen, här ifrån tas och sätts in alla data in och från databasen
  - database.db #själva databas filen

 -public #mapp för css filer, har dock inga css filer

 -views #mapp för slim filer
  - index.slim #denna filen är hemsidan
  - layout.slim #denna filen är för HTML kod
  - posts.slim #denna filen är för sidan med alla inlägg 
  - cposts.slim #denna filen är för sidan där man skapar inlägg
  - login.slim #denna filen är för post knappen där man loggar in
  - ped.slim #denna filen är för sidan där man redigerar och kan ta bort sin profil från databasen
  - profile.slim #denna filen är för sidan där man ser sin egna sida
  - reg.slim #denna filen är för sidan där man registrerar sig
