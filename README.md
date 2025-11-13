# Student Management Project 

## Description
Ce projet est une application Java de gestion des étudiants.  
Il permet de :
- Ajouter, modifier, supprimer et afficher des étudiants (CRUD).
- Sauvegarder et charger les données depuis un fichier (`students.txt`) grâce à la sérialisation.
- Calculer des statistiques (moyenne, note maximale, minimale) en utilisant le **Strategy Pattern**.
- Valider les entrées (nom, email, note) pour garantir la cohérence des données.

---

## Technologies utilisées
- **Java 17**
- **Collections** : `ArrayList`, `HashMap`
- **Fichiers** : `File`, `FileInputStream`, `FileOutputStream`, `ObjectInputStream`, `ObjectOutputStream`
- **Design Pattern** : Strategy
- **Encapsulation** : attributs privés + getters/setters
- **Try-with-resources** : gestion automatique des flux

---

## Structure du projet
src/ 
├── Student.java                               # Classe représentant un étudiant 
├── StudentService.java                        # Service CRUD pour gérer les étudiants 
├── StatisticsService.java                     # Service pour calculer les statistiques 
├── strategies/ 
│ ├── AverageCalculationStrategy.java 
│ ├── MaxGradeStrategy.java 
│ └── MinGradeStrategy.java 
└── Main.java                                   # Menu console principal


---

## Fonctionnalités
- **CRUD complet** : ajouter, modifier, supprimer, afficher les étudiants.
- **Persistance** : sauvegarde et lecture des étudiants dans un fichier via sérialisation.
- **Validation** : contrôle des entrées (email valide, note correcte).
- **Statistiques** : calcul de la moyenne, de la note max et min avec le Strategy Pattern.
- **Menu console** : interface simple pour interagir avec l’utilisateur.

---

## Exemple d’utilisation
```bash
1. Add Student
2. Update Student
3. Delete Student
4. Show All Students
5. Show Statistics
6. Exit
