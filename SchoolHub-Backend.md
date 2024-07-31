# Descriere

Backend-ul ecosistemului SchoolHub este menit să ofere un API prin care diversele produse și servicii SchoolHub pot interacționa cu baza de date.

# Tehnologii folosite

- Backend Framework: NestJS
- Limbaje: JavaScript, TypeScript, SQL
- ORM: Drizzle
- Bază de date: PostgreSQL
- AI: Gemini 1.5-pro

# Endpoint-uri

Endpoint-urile pentru serviciile și produsele noastre au fost generate folosind Swagger, exportate în format OpenAPI și descrise în Postman:

[SchoolHub Classroom Backend docs](https://documenter.getpostman.com/view/29814213/2sA3kbgyKd)

# Organizare Postman

Pentru a lucra rapid și eficient, ne-am creat 4 environment-uri pentru cele 4 roluri din aplicație (admin, teacher, student și parent). În loc să ne logăm și delogăm constant, am stocat la nivel de environment tokenele de authentificare, eficientizând mult procesul de development. Integrarea cu autentificarea a fost făcută prin adăugarea unui script care adaugă automat token-ul în environmentul curent.

# Stocarea parolelor

Parolele sunt stocate criptate cu librăria Bcrypt pe care o folosim pentru a aplica SHA-256 cu 10 runde de salting.

# Autentificare

Autentificarea este realizată cu user și parolă, la o logare cu succes generându-se un token care conține următoarele informații des accesate pe backend care nu provoacă probleme de securitate:

- organizationID
- userID
- role
- studentID (În cazul părinților)

# Permisiuni

Pentru a ne asigura să niciun utilizator nu are acces la resursele altuia, utilizăm în mod direct măcar una dintre userID, organizationID sau studentID în fiecare request, exceptând cel de creat organizație.

# Organizarea Datelor

Datele sunt stocate într-o bază de date SQL de tip PostgreSQL în mai multe tabele, iar fișierele vor fi stocate într-un S3 bucket (în production) și local în file system (în development)