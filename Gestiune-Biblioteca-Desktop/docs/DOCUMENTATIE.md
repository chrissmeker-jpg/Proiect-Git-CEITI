# Documentația tehnică

## 1. Introducere
Gestiune-Biblioteca-Desktop este conceptul unei aplicații desktop destinate evidenței fondului de carte și a împrumuturilor.

## 2. Scop
Scopul aplicației este organizarea informațiilor despre cărți și cititori și simplificarea înregistrării împrumuturilor și returnărilor.

## 3. Descriere generală
Aplicația este destinată în principal bibliotecarului. Interfața include catalogul, formulare pentru cărți și o zonă de gestionare a împrumuturilor și retururilor.

## 4. Cerințe funcționale
- CF1: Sistemul afișează catalogul cărților.
- CF2: Sistemul permite căutarea și filtrarea cărților.
- CF3: Bibliotecarul poate adăuga și edita cărți.
- CF4: Bibliotecarul poate gestiona cititorii.
- CF5: Bibliotecarul poate înregistra un împrumut.
- CF6: Bibliotecarul poate înregistra returnarea unei cărți.
- CF7: Sistemul permite consultarea istoricului împrumuturilor.

## 5. Cerințe non-funcționale
- CNF1: Interfața trebuie să fie clară și ușor de utilizat.
- CNF2: Datele introduse trebuie validate.
- CNF3: Informațiile trebuie păstrate în mod organizat.
- CNF4: Funcțiile principale trebuie să fie ușor accesibile.

## 6. Arhitectura modulară
- **Interfața grafică (UI):** afișează informațiile și preia comenzile utilizatorului.
- **Logica aplicației:** verifică datele și aplică regulile de împrumut și retur.
- **Stratul de date:** păstrează informațiile despre cărți, cititori și împrumuturi.

## 7. Diagrama UML
Diagrama cazurilor de utilizare se găsește în `diagrams/UML-Use-Case.mmd`.

## 8. Prototipul
Prototipul Figma include ecranele pentru catalog, adăugarea unei cărți și înregistrarea unui împrumut/retur. Linkul este în `prototype/LINK-FIGMA.md`.

## 9. Concluzie
Proiectul prezintă etapele de proiectare a unei aplicații desktop, de la identificarea funcționalităților și proiectarea interfeței până la documentarea arhitecturii și organizarea fișierelor cu Git și GitHub.
