# Organigramme de mon-site-YH

```mermaid
flowchart TD
    accueil["Accueil<br/>index.html"]
    exploration["Exploration Européenne<br/>exploration.html"]
    pays["20 pays<br/>dossier pays"]
    collections["Collections Thématiques<br/>Mes_Tableaux/index.html"]
    categories["8 catégories<br/>tableaux de 50"]
    stylecss["style.css<br/>apparence"]
    scriptjs["script.js<br/>fonctionnement"]
    github["GitHub Pages<br/>site public"]
    accueil --> exploration
    exploration --> pays
    accueil --> collections
    collections --> categories
    accueil -.-> stylecss
    accueil -.-> scriptjs
    accueil --> github
```
