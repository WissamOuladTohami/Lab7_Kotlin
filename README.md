# Lab 7 — Kotlin Nullability : !! et ?:

## Objectifs
À la fin de ce lab, l’étudiant sera capable de :
- Comprendre `null` et la différence entre `Student` et `Student?`
- Utiliser l’assertion non-null `!!` et observer un **NullPointerException** (NPE)
- Utiliser l’opérateur Elvis `?:` pour fournir une valeur par défaut
- Tester différents scénarios de recherche dans une liste d’étudiants

## Objectif final
Créer un programme console qui :
- Demande un ID et affiche l’étudiant correspondant (ou déclenche un NPE si l’ID n’existe pas)
- Demande un nom et affiche l’étudiant correspondant (ou un message par défaut si introuvable)

## Étape 1 — Créer le modèle Student et la liste
- Définir une **data class Student** avec les propriétés `fullName`, `id` et `grade`
- Créer une liste d’exemples d’étudiants

## Étape 2 — Fonction `getStudentById` (utilise `!!`)
- Créer une fonction qui retourne un étudiant à partir de son ID
- Utiliser l’assertion non-null `!!` pour déclencher une erreur si l’ID n’existe pas

## Étape 3 — Fonction `searchInStudents` (retour nullable)
- Créer une fonction qui cherche un étudiant par nom
- Retourne un type nullable `Student?` pour gérer le cas où l’étudiant n’est pas trouvé

## Étape 4 — Lire les entrées utilisateur
- Dans la fonction `main`, demander :
  1. L’ID d’un étudiant et afficher le résultat avec `getStudentById`
  2. Le nom d’un étudiant et afficher le résultat avec l’opérateur Elvis `?:` pour gérer les cas inexistants

## Étape 5 — Exécuter et vérifier (3 tests)
### Test A : Tout existe
- Entrées :  
  - ID = 223  
  - Name = Sara  
- Résultat attendu : l’étudiant correspondant à l’ID puis celui correspondant au nom

### Test B : ID inexistant → NPE attendu
- Entrée : ID = 140  
- Résultat attendu : crash avec **NullPointerException** à cause de `!!`

### Test C : Nom inexistant → message par défaut
- Entrées :  
  - ID = 781  
  - Name = Adam  
- Résultat attendu : l’étudiant correspondant à l’ID puis le message `"the student is not found"`

## Concepts abordés
- Nullabilité en Kotlin (`Student` vs `Student?`)  
- Utilisation de l’assertion non-null `!!` et compréhension du NPE  
- Opérateur Elvis `?:` pour fournir une valeur par défaut  
- Recherche dans une liste d’objets  
- Lecture des entrées utilisateur et affichage conditionnel

## Screenshots : 

<img width="1325" height="233" alt="7" src="https://github.com/user-attachments/assets/58790d4e-0466-4ab6-89be-0ffa884515e2" />

