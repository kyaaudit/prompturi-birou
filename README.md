# Prompturi pentru birou, în română

**48 de prompturi pentru sarcinile de zi cu zi dintr-o firmă:** e-mailuri, oferte, plăți, Excel, ședințe, contracte, angajări și comunicare.

Funcționează în ChatGPT, Claude, Gemini, Copilot sau orice asistent AI. Le copiezi, completezi ce e între paranteze drepte și primești un rezultat pe care îl verifici în două minute.

Scrise de [Echipa KYA Audit](https://kya-audit.com/ro/). Licență: [CC BY 4.0](LICENSE). Le poți folosi, adapta și distribui, inclusiv comercial, cu mențiunea sursei.

---

## Cuprins

| # | Categorie | Prompturi |
|---|---|---|
| 0 | [Fișa firmei și module](prompturi/00-fisa-firmei-si-module.md) | contextul firmei, căutare online, analiză juridică preliminară, autoverificare: ce adaugi ca să obții răspunsuri mai bune |
| 1 | [E-mailuri și clienți](prompturi/01-emailuri-si-clienti.md) | răspuns la reclamație, follow-up, cerere de plată, refuz politicos, răspuns scurt de pe telefon, cine e clientul |
| 2 | [Oferte și vânzări](prompturi/02-oferte-si-vanzari.md) | ofertă din cererea clientului, obiecția „e prea scump”, rezumat de apel, comparație între variante |
| 3 | [Plăți, facturi și cifre](prompturi/03-plati-facturi-cifre.md) | factură vs. comandă, listă de restanțe, explicarea unui raport pentru patron, verificarea unui calcul |
| 4 | [Excel și date](prompturi/04-excel-si-date.md) | formulă din descriere, curățarea unei liste, duplicate, tabel pivot, graficul potrivit |
| 5 | [Ședințe și organizare](prompturi/05-sedinte-si-organizare.md) | agendă, minută din notițe, plan de săptămână, cine ce face până când |
| 6 | [Documente și contracte](prompturi/06-documente-si-contracte.md) | rezumat de contract, ce s-a schimbat între două versiuni, listă de acte, procedură scrisă, analiză juridică preliminară |
| 7 | [Oameni și angajări](prompturi/07-oameni-si-angajari.md) | anunț de angajare, întrebări de interviu, plan pentru prima săptămână, feedback |
| 8 | [Comunicare și marketing](prompturi/08-comunicare-si-marketing.md) | anunț intern, postare LinkedIn, întrebări frecvente din e-mailuri, descriere de produs |
| 9 | [Pe domenii](prompturi/09-pe-domenii.md) | imobiliare, transport, construcții, service, distribuție |
| | [Lista de verificare după AI](prompturi/10-verificare.md) | ce verifici înainte să trimiți ceva generat de AI |

---

**Începe cu [fișa firmei](prompturi/00-fisa-firmei-si-module.md).** O completezi o dată și asistentul îți răspunde ca un coleg care știe cine sunteți.

## Cinci reguli care fac diferența

1. **Dă-i contextul unui coleg nou.** Cine ești, cine e clientul, ce s-a întâmplat până acum. Un prompt de o frază primește un răspuns generic.
2. **Spune exact formatul.** „Maximum 5 rânduri”, „tabel cu 3 coloane”, „ton politicos, fără formule pompoase”.
3. **Interzice-i să inventeze.** Adaugă la orice prompt cu cifre: *„Dacă nu ai o informație (preț, termen, cantitate, nume), scrie [DE COMPLETAT] în loc să o inventezi.”* Este cel mai util rând din tot ghidul.
4. **Nu lipi date personale sau confidențiale.** Înlocuiește numele, CNP-urile, adresele, IBAN-urile și datele de contact cu [CLIENT], [ADRESĂ] etc. Verifică politica firmei despre ce ai voie să introduci într-un asistent AI.
5. **Tu decizi, AI-ul pregătește.** Citește tot, verifică fiecare cifră cu sursa și abia apoi trimite. Lista de verificare e [aici](prompturi/10-verificare.md).

---

## Cum arată un prompt bun

```
Ești asistentul meu de birou. Lucrez la [FIRMA], care [CE FACE FIRMA].
Am primit acest e-mail de la un client:
"""
[LIPEȘTE E-MAILUL, FĂRĂ DATE PERSONALE]
"""
Scrie un răspuns de maximum 6 rânduri, politicos și concret.
Răspunde la fiecare întrebare a clientului, în ordinea în care le-a pus.
Dacă nu ai o informație (preț, termen, stoc), scrie [DE COMPLETAT] în loc să o inventezi.
La final, listează separat ce trebuie să verific înainte să trimit.
```

---

## Când un prompt nu mai ajunge

Prompturile sunt perfecte pentru câteva sarcini pe zi. Când e vorba de zeci de e-mailuri, oferte sau documente zilnic, copiatul în și din chat devine el însuși muncă manuală. Atunci are sens un asistent AI conectat la programele firmei, care pregătește lucrul cu datele reale și îți lasă ție aprobarea. Despre asta scriem pe [kya-audit.com](https://kya-audit.com/ro/).

---

## Contribuie

Ai un prompt care îți economisește timp în fiecare săptămână? Deschide un *issue* sau un *pull request* cu: sarcina, promptul, ce completezi și ce verifici. Fără date personale.

— Echipa KYA Audit
