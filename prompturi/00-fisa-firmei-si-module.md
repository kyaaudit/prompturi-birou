# 0. Fișa firmei și modulele care fac un prompt mai bun

[← Înapoi la cuprins](../README.md)

Un prompt simplu e bun pentru o sarcină simplă: un răspuns scurt de pe telefon sau o formulă în Excel. Pentru un mesaj către un client, o reclamație sau o ofertă, asistentul are nevoie de același lucru ca un coleg nou: să știe cine sunteți, cum vorbiți și ce nu are voie să promită. Aici am pus ce merită adăugat și ce nu.

## Ce am analizat și ce am păstrat

| Îmbunătățire | Când ajută | La ce să fii atent |
|---|---|---|
| **Contextul firmei** (fișa de mai jos) | Aproape mereu. E cea mai mare diferență între un răspuns generic și unul care sună a voi. | Scrie-o o singură dată și salveaz-o în instrucțiunile asistentului (de exemplu, instrucțiunile personalizate sau un proiect în ChatGPT, un proiect în Claude, un Gem în Gemini). |
| **Căutare online despre client sau firma lui** | La oferte, follow-up, pregătirea unei întâlniri și reclamații de la firme. | Funcționează doar dacă asistentul are căutarea web activată. Caută doar informații publice despre firmă (site, registre, presă), nu profiluri personale. Cere linkuri și verifică-le. |
| **Ton politicos** | Mereu, dar „politicos” nu ajunge. | Spune exact: „dumneavoastră” sau „tu”, câte rânduri și ce formule să evite. Cel mai bine dai 1-2 mesaje bune trimise de voi, ca exemplu. |
| **Analiză juridică la reclamații** | Ca analiză preliminară: tipul relației (consumator sau firmă), legile probabil aplicabile, termenele. | Asistenții AI pot inventa articole de lege și hotărâri. Cere mereu linkul spre sursa oficială ([legislatie.just.ro](https://legislatie.just.ro), [anpc.ro](https://anpc.ro), jurisprudență pe [ReJust](https://www.rejust.ro) sau [ROLII](https://www.rolii.ro)) și verifică. Nu cita legi către client înainte de verificare. Pentru sume mari sau litigii, vorbește cu un avocat. |
| **Întrebări înainte de răspuns** | La sarcini importante, când îți dai seama că i-ai dat puține detalii. | Limitează la maximum 3 întrebări, altfel devine un interogatoriu. |
| **Pași de lucru** (analizează, propune, scrie, verifică) | La reclamații, oferte și contracte. | Pentru un mesaj de 3 rânduri, pașii doar lungesc răspunsul. |
| **Autoverificare** („recitește ca destinatarul”) | La mesajele care pleacă în afara firmei. | Nu înlocuiește verificarea ta. |
| **Ce a presupus și ce trebuie verificat** | Mereu. Arată unde a ghicit. | |
| **Două variante** | La mesaje sensibile: refuzuri, reclamații, negocieri. | La sarcinile de rutină doar te încetinește. |

**Ce nu am adăugat:** formule de tipul „ești cel mai bun expert din lume”. Ajută mai puțin decât contextul concret și exemplele.

## Fișa firmei

Completeaz-o o singură dată. O lipești la începutul conversației sau o salvezi în instrucțiunile asistentului. Toate prompturile care încep cu „Folosește FIȘA FIRMEI” se bazează pe ea.

```
FIȘA FIRMEI
Firma: [NUME], [ORAȘ], [DOMENIU], aproximativ [NR] angajați.
Ce vindem: [PRODUSE / SERVICII PRINCIPALE].
Clienții noștri: [FIRME SAU PERSOANE FIZICE, DOMENII, MĂRIME].
Ce ne diferențiază: [2-3 lucruri reale și verificabile].
Condiții standard: [livrare, plată, garanție, valabilitatea ofertei].
Ton: [DUMNEAVOASTRĂ / TU], direct și politicos, fără formule pompoase (de ex. „vă asigurăm de toată considerația”).
Semnătură: [NUME, FUNCȚIE, TELEFON sau doar numele firmei].
Ce nu promitem niciodată fără aprobare: [de ex. reduceri peste 5%, livrare sub 3 zile, termene de plată peste 30 de zile].
Exemple de mesaje bune trimise de noi:
"""
[1-2 MESAJE REALE, FĂRĂ DATE PERSONALE]
"""
Reguli: nu inventa prețuri, termene sau nume. Ce lipsește marchezi [DE COMPLETAT]. Nu trimiți nimic; eu verific și decid.
```

## Module pe care le adaugi la orice prompt

**M1. Întrebări înainte**
```
Înainte să scrii, verifică dacă îți lipsește ceva esențial. Dacă da, pune-mi maximum 3 întrebări și așteaptă răspunsul meu.
```

**M2. Caută online despre firmă** (doar dacă asistentul are căutare web)
```
Caută informații publice despre [NUMELE FIRMEI / SITE-UL]: ce face, unde lucrează, mărime aproximativă, știri recente relevante. Folosește doar surse publice despre firmă (site, registre, presă), nu profiluri personale. Dă linkurile. Separă ce ai găsit de ce presupui. Dacă nu găsești nimic sigur, spune asta.
```

**M3. Analiză juridică preliminară**
```
Spune dacă e o relație cu un consumator sau între firme. Spune ce acte normative din România par relevante, cu articolul, și ce termene legale contează, cu link la sursa oficială (legislatie.just.ro, anpc.ro). Menționează hotărâri judecătorești doar cu link din ReJust sau ROLII; dacă nu ai link, nu le menționa. Marchează ce nu e sigur. Este o analiză preliminară, nu consultanță juridică.
```

**M4. Autoverificare**
```
Recitește ce ai scris ca și cum ai fi destinatarul: ce l-ar irita, ce nu e clar, ce promitem fără acoperire? Corectează, apoi dă-mi doar versiunea finală.
```

**M5. Ce ai presupus**
```
La final, separat: ce ai presupus și ce trebuie să verific înainte să trimit.
```

**M6. Două variante**
```
Dă-mi 2 variante: una mai scurtă și una mai caldă. Spune în ce situație aș alege-o pe fiecare.
```
