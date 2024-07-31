# Descriere

Chemify este un simulator de reacții anorganice chimice simple interactiv pentru elevii de gimnaziu și început de liceu.

Chemify funcționează prin selectarea elementelor dintr-un tabel periodic inițial ascuns, urmând folosirea lor într-un spațiu de lucru.

# Tabelul periodic

![Untitled 1](https://github.com/user-attachments/assets/9a50b372-f386-494c-982d-33b37d23807f)

Tabelul periodic poate fi accesat prin apăsarea butonului inferior. Acesta prezintă informații legate de elementele tabelului periodic, numărul de electroni, denumire, simbol, masă și straturi. Elementele care pot fi folosite în reacții sunt aprinse, iar cele interzise sunt închise.

# Spațiul de lucru

![Untitled 2](https://github.com/user-attachments/assets/492e17cc-6827-471a-be6f-9529e84cb258)

Elementele pot fi trase din side bar în spațiul de lucru cu mouse-ul, unde pot fi suprapuse pentru a reacționa. La reacție, toate posibilitățile combinării celor două substanțe vor fi create. În exemplul dat, am combinat calciu și potasiu pentru clorură de potasiu și fier cu oxigen pentru oxid de fier (II), iar apoi am combinat oxidul de fier (II) cu clorura de potasiu, realizând o reacție de dublă înlocuire și rezultând clorură de fier (II) și oxid de potasiu.

# Popup cu detalii

![Untitled](https://github.com/user-attachments/assets/e8dbbb35-f812-408b-b49e-3fd57eceb888)

Putem apăsa un element / compus pentru a afișa mai multe detalii, precum masă, formulă, elemente și detalii despre aceste elemente.

# Tehnologii

- Angular 16
- Ionic
- SCSS

# Realizare

Tot sistemul se bazează pe event-uri native de JS și pe randare prin SVG-uri. Totul a fost făcut de noi de la 0.

# Posibile ecuații

În Chemify, au fost definite următoarele reacții chimice:

- $H_2 + O_2 → H_2O$
- $H_2O + O_2 → H_2O_2$
- $Acid + Bază → Reacție \; de \; neutralizare$
- $Acid + Sare → Reacție \; de \; dublă \; înlocuire$
- $Acid + Oxid \; metalic \; cationic → Sare + Apă$
- $Bază + Sare → Dublă \; înlocuire$
- $Bază + Oxid \; nemetalic → Sare + Apă$
- $Oxid \; metalic + Sare → Dublă \; înlocuire$