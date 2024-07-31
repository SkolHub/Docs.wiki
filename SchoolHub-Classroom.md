# Descriere

SchoolHub Classroom este o platformă tip classroom adaptată pe cerințele și nevoile sistemului educațional românesc unde diferite instituții își pot desfășura activitatea într-un mod organizat și ușor de folosit.

# Organizații, clase, materii

Unitatea principală organizatorică din cadrul SchoolHub este organizația. O organizație conține la rândul ei clase și materii. Clasele și materile se află într-o relație many to many.

# Roluri

Pe partea de useri, există 4 roluri: student, profesor, admin și părinte. Studentul este în relație many to many atât cu clasele, cât și cu materiile și profesorul este în relație many to many cu materiile.

# Avantaje

Deși pare un sistem complex, această infrastructură ne permite să avem clase în care anumiți copii fac anumite ore (ex. jumătate fac germană, cealaltă jumătate franceză), ne permite să avem mai mulți profesori într-o clasă, să avem clase și materiii extra școlare și multe alte relații care nu ar fi fost posibile pe alte soluții existente.

# Diriginți

Clasa are și un singur diriginte, care poate motiva absențele elevilor din clasa respectivă care sunt prin intermediul acelei clase în anumite materii.

# Alte obiecte

Materiile conțin la rândul lor postări, categorii de postări, note, absențe și observații.

# Postări

Postările pot fi de 4 tipuri (material, test, anunț și temă). Toate pot avea atașamente de tip link sau fișier, iar temele pot primi submisii de la elevi. Submisile la rândul lor pot avea atașamente de tip link sau fișier. O submisie poate să fie predată sau nepredată (de către elev). Profesorul poate să se uite peste submisie și să îi dea o notă / să o marcheze completă, sau poate să îi spună elevului că trebuie să refacă tema, putând să lase un comentariu referitor la ce trebuie schimbat. Comentariul poate fi atribuit și la atribuirea notei. Postările, indiferent de tip, pot avea și comentarii.

# Note

Notele pot fi un string pentru libertate deplină, permițându-i profesorului să atribuie, pe lângă note de la 1 la 10, plusuri, minusuri etc. Notele sunt explicite, având o dată de atribuire, oră la care au fost atribuite, profesorul care a atribuit, valoare, elev, materie și motiv (ex. Test).

# Absențe

Absențele, asemănător cu notele, sunt explicite, având o dată de atribuire, oră la care au fost atribuite, profesorul care a atribuit, status, elev, materie și motiv (motivul este atribuit la motivare, ex. Scutire medicală). Numai diriginții pot motiva absențe.

# Observații

Observațiile sunt o metodă de comunicare între părinți și profesori prin care aceștia pot sesiza părinții rapid despre comportamentul sau acțiunile copilului lor.