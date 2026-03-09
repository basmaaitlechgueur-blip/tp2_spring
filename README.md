# TP 2 – Spring IoC et Injection de Dépendances

## Objectif

L'objectif de ce TP est de comprendre le principe de **l’Inversion de Contrôle (IoC)** et de **l’Injection de Dépendances (DI)** avec le framework **Spring** en utilisant les **annotations**.

Nous avons développé :

* une interface **DAO**
* plusieurs implémentations de cette interface
* une couche **métier**
* une classe **de présentation** qui utilise le conteneur Spring

---

## Technologies utilisées

* Java JDK 11+
* Spring Context
* Maven
* Intellij

---

## Structure du projet

```
src
 ├── main
 │   ├── java
 │   │   ├── dao
 │   │   │   ├── IDao.java
 │   │   │   ├── DaoImpl.java
 │   │   │   └── DaoImpl2.java
 │   │   ├── metier
 │   │   │   ├── IMetier.java
 │   │   │   └── MetierImpl.java
 │   │   └── presentation
 │   │       ├── Presentation2.java
 │   │       └── PresentationXML.java
 │   └── resources
 │       └── applicationContext.xml
 └── test
     └── java
         └
           └── MetierImplTest.java
```

---

## Principe de fonctionnement

### 1. Couche DAO

L’interface **IDao** définit la méthode :

```
double getValue();
```

Deux implémentations existent :

* **DaoImpl** → retourne `170`
* **DaoImpl2** → retourne `170`

---

### 2. Couche Métier

La classe **MetierImpl** utilise l’interface **IDao** grâce à **l’injection de dépendance avec ****`@Autowired`**.

La méthode principale :

```
double calcul()
```

Elle effectue le calcul suivant :

```
resultat = dao.getValue() * 2
```

---

### 3. Injection avec Qualifier

Pour choisir l’implémentation utilisée :

```
@Autowired
@Qualifier("dao2")
private IDao dao;
```

Cela force Spring à utiliser **DaoImpl2**.

---

## Résultat obtenu

Comme **DaoImpl2 retourne 170**, le calcul devient :

```
170 × 2 = 340
```

Affichage dans la console :

```
Résultat = 340.0
```

---

## Test unitaire

Un test JUnit est ajouté pour vérifier le fonctionnement de la classe **MetierImpl**.

Le DAO est simulé avec une valeur fictive afin de tester uniquement la logique métier.

---

## Configuration alternative XML

Le projet contient aussi une configuration Spring avec **XML** via le fichier :

```
applicationContext.xml
```

Cela montre une autre façon de configurer l’injection de dépendances dans Spring.

---
# Capture d ecran
<img width="1920" height="1080" alt="Screenshot (723)" src="https://github.com/user-attachments/assets/b4f835e6-853b-4bd8-bdaa-fee49dfded42" />


## Conclusion

Ce TP permet de comprendre :

* le principe **IoC (Inversion of Control)**
* **l’injection de dépendances**
* l'utilisation de **Spring avec annotations**
* l'utilisation de **Qualifier**
* la configuration **Java et XML** de Spring
