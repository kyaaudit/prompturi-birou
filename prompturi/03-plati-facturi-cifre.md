# 3. Plăți, facturi și cifre

[← Înapoi la cuprins](../README.md)

> Lucrezi cu cifre: verifică fiecare rezultat cu sursa. AI-ul greșește calcule mai des decât crezi, mai ales la tabele lungi.

---

## 3.1 Factura furnizorului comparată cu comanda

**Când îl folosești:** vrei să prinzi diferențele înainte să plătești.

```
Compară comanda noastră cu factura furnizorului.
COMANDA:
"""
[produs | cantitate | preț unitar]
"""
FACTURA:
"""
[produs | cantitate | preț unitar]
"""
Fă un tabel doar cu diferențele: produs | ce am comandat | ce s-a facturat | diferența în lei.
Apoi listează produsele care apar doar pe factură sau doar pe comandă.
La final, totalul diferențelor. Arată calculul pentru fiecare rând.
Separat, la sfârșit: ce ai presupus și ce trebuie să verific.
```

**Verifici:** recalculezi totalul în Excel. Dacă AI-ul și Excelul nu dau la fel, Excelul are dreptate.

---

## 3.2 Listă de restanțe, cu mesajul potrivit pentru fiecare

```
Folosește FIȘA FIRMEI de mai sus.
Mai jos e lista facturilor neîncasate (fără nume de persoane):
"""
[client | nr. factură | sumă | scadență | zile întârziere | ultimul contact]
"""
1. Sortează după prioritate: mai întâi suma mare și întârzierea mare.
2. Pentru fiecare client, propune pasul următor: e-mail de memento, telefon sau discuție cu patronul.
3. Scrie mesajul de memento pentru primii 3, de maximum 5 rânduri fiecare.
Nu modifica sumele și datele din listă.
Separat, la sfârșit: ce ai presupus și ce trebuie să verific.
```

---

## 3.3 Explică un raport pentru cineva care nu e contabil

**Când îl folosești:** patronul sau un manager vrea să înțeleagă cifrele, nu terminologia.

```
Mai jos e un raport [lunar / trimestrial] cu cifrele firmei:
"""
[LIPEȘTE TABELUL]
"""
Explică-l în 8-10 rânduri, pentru cineva care nu e contabil:
- ce a mers mai bine și ce a mers mai rău față de perioada anterioară, cu cifrele exacte;
- cele mai mari 3 schimbări și ce le-ar putea explica (formulate ca ipoteze, nu ca fapte);
- 3 întrebări pe care ar trebui să le pună contabilului.
Nu calcula nimic ce nu se poate verifica din tabel.
Separat, la sfârșit: ce ai presupus și ce trebuie să verific.
```

---

## 3.4 Verifică un calcul

```
Verifică acest calcul pas cu pas și spune-mi dacă e corect:
"""
[DESCRIEREA CALCULULUI: de ex. preț 1.250 lei fără TVA, discount 8%, TVA 21%, 14 bucăți]
"""
Arată fiecare pas. Dacă găsești o greșeală, spune unde e și care e rezultatul corect.
Separat, la sfârșit: ce ai presupus și ce trebuie să verific.
```

**Verifici:** cota de TVA și orice procent pe care l-ai dat. AI-ul folosește exact ce îi spui, chiar dacă e greșit.

---

## 3.5 Bugetul unei activități

```
Vreau să estimez costul pentru [ACTIVITATE: eveniment, campanie, proiect].
Ce știu: [ce include, câți oameni, cât durează, prețuri cunoscute].
Fă un tabel: element de cost | estimare minimă | estimare maximă | de unde vine cifra.
Unde nu am dat o cifră, scrie [DE COMPLETAT] și ce ofertă trebuie să cer.
Separat, la sfârșit: ce ai presupus și ce trebuie să verific.
```
