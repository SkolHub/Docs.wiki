# Descriere

Sentensi este un Whiteboard interactiv ce permite desenarea și manipularea de cuvinte, special făcut pentru predarea și evaluarea eleviilor din ciclul primar și gimnazial când vine vorba de gramatică și analiză contextuală. În Sentensi, există 2 moduri, cel de profesor și cel de elev. Cel de profesor presupune crearea canvas-urilor și a activităților, care ulterior pot fi încercate de elevi.

# Canvas

![Untitled 1](https://github.com/user-attachments/assets/cbdd0b19-a4ec-4b93-9b4d-2dce95f334d1)

Pagina canvas permite adăugarea de cuvinte, desenarea și manipularea acestora. Cuvintele pot fi manipulate în următoarele moduri:

- Stretch
- Scale
- Resize
- Move
- Color
- Double color
- Rotate
- Bend

În momentul în care profesorul consideră că pagina curentă este pe propriul plac, acesta poate intra în modul de activiate (Text maker) pentru a gestiona paginile curente și pentru a crea activități.

# Text maker

![Untitled 2](https://github.com/user-attachments/assets/4cc79a37-4c23-4caa-b1da-13e40b9e1feb)

În modul de activitate, profesorul poate da click pe cuvintele de pe tablă, pe punctuație, pe lipire sau pe capitalizare pentru a modifica textbox-ul din partea de jos a ecranului. Acesta poate alege și un tip de activitate (Right or Wrong, Listen and Write, Remember and Write). Din acest ecran putem și să gestionăm paginile, să creăm, și să ștergem pagini.

# Player

![Untitled](https://github.com/user-attachments/assets/d4da450d-ef9c-4656-9bd9-6cb4396f6745)

În modul player, pot juca activitățile generate de profesor, încercând să obțin un scor cât mai bun.

# Tehnologii

- NextJS
- Tailwind CSS
- Canvas API
- PostgreSQL
- Prisma

# Baza de date

În baza de date sunt stocate informații legate de canvas-uri salvate și încercări ale activităților.

# Matematică

Toată partea de interacționare și randare se realizează în browser low level direct prin Canvas API context 2d. Cuvintele sunt așezate pe arce bezier de gradul 1, având un punct de control. Randarea efectivă a cuvintelor se face calculând în mod iterativ lungimea totală a arcei bezier, calcularea mărimii totale a cuvântului de pe arc și distanțierea egală a literelor. Acest sistem a fost gândit să fie adaptabil la orice fel de acțiuni externe, astfel putem aplica manipulările de care am vorbit anterior folosind trigonometrie și geometrie în plan fără a strica poziționarea literelor.

Desenarea funcționează prin intermediul a mai multe puncte care au fost conectate prin arce bezier care se intersectează pentru efectul organic al linilor, evitând cotiri bruște.

De menționat că absolut toată partea de generare, randare, calculare și interacționare a fost făcută fără niciun fel de librărie, nativ în browser prin Canvas API și JS events.