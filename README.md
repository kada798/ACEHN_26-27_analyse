# ACEHN_26-27_analyse
Projets pour le cours de Méthode et outils d'analyse

```mermaid

classDiagram
    direction TB

    class Formulaire {
        +String titre
    }

    class Reponse {
        +DateTime horodateur
    }

    class Profil {
        +String situation
        +List~String~ domaines
    }

    class InventaireTaches {
        +List~String~ recherche_analyse
        +List~String~ apprentissage
        +List~String~ conception_production
        +List~String~ communication_collaboration
        +List~String~ organisation_gestion
        +List~String~ developpement_professionnel
    }

    class TachesComplementaires {
        +String autres_taches
        +String taches_oubliees
    }

    Formulaire "1" --> "0..*" Reponse : collecte
    Reponse "1" *-- "1" Profil : contient
    Reponse "1" *-- "1" InventaireTaches : contient
    Reponse "1" *-- "1" TachesComplementaires : contient

    ```