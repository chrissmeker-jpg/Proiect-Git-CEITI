# Documentația aplicației „Biblioteca”

## 1. Introducere
Lucrarea prezintă proiectarea unei aplicații desktop pentru evidența cărților și gestionarea împrumuturilor într-o bibliotecă.

## 2. Scopul aplicației
Aplicația urmărește să organizeze informațiile despre fondul de carte și cititori și să simplifice evidența cărților împrumutate și returnate.

## 3. Descriere generală
Utilizatorul principal este bibliotecarul. Acesta lucrează cu un catalog de cărți, cu datele cititorilor și cu înregistrările de împrumut. Interfața propusă cuprinde trei zone principale: catalogul, formularul de adăugare a unei cărți și formularul pentru împrumut sau retur.

## 4. Cerințe funcționale
- **CF1.** Afișarea listei de cărți din catalog.
- **CF2.** Căutarea cărților după titlu, autor sau categorie.
- **CF3.** Adăugarea unei cărți noi și modificarea datelor existente.
- **CF4.** Înregistrarea și actualizarea datelor cititorilor.
- **CF5.** Înregistrarea unui împrumut pentru o carte disponibilă.
- **CF6.** Înregistrarea returnării unei cărți.
- **CF7.** Afișarea istoricului împrumuturilor.

## 5. Cerințe non-funcționale
- **CNF1.** Interfața trebuie să fie clară și ușor de înțeles.
- **CNF2.** Câmpurile obligatorii trebuie verificate înainte de salvare.
- **CNF3.** Datele trebuie păstrate într-o structură organizată.
- **CNF4.** Mesajele de eroare trebuie să indice ce informație trebuie corectată.

## 6. Arhitectura modulară
Aplicația este împărțită în trei părți:
- **Interfața grafică** – primește comenzile utilizatorului și afișează informațiile.
- **Logica aplicației** – verifică datele și controlează operațiile de împrumut și retur.
- **Stratul de date** – gestionează informațiile despre cărți, cititori și împrumuturi.

Separarea acestor părți permite modificarea interfeței fără a schimba direct modul de păstrare a datelor.

## 7. Diagrama cazurilor de utilizare
Fișierul `diagrams/UML-Use-Case.mmd` prezintă actorii și principalele operații prevăzute. Bibliotecarul gestionează catalogul și împrumuturile, iar cititorul poate consulta catalogul și istoricul.

## 8. Machetele interfeței
Machetele sunt realizate în Figma și includ:
1. catalogul cărților;
2. formularul de adăugare a unei cărți;
3. formularul de înregistrare a unui împrumut sau retur.

Linkul către fișier se găsește în `prototype/LINK-FIGMA.md`.

## 9. Concluzie
Proiectarea stabilește funcțiile de bază ale unei aplicații pentru bibliotecă, modul de organizare a componentelor și aspectul principalelor ecrane. Următoarea etapă este implementarea funcțiilor și verificarea lor.
