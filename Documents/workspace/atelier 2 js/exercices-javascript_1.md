# Exercices JavaScript pour débutants

Ces exercices progressent du plus simple au plus complexe, à travers des situations de la vie courante. Une série par séance, c'est déjà bien !

---

## Série 1 — Variables et types de données

> **Notions :** `let`, `const`, `var`, types primitifs (string, number, boolean, null, undefined), `typeof`, template literals.

1. Déclare une variable `prenom` contenant ton prénom, et une variable `age` contenant ton âge. Affiche les deux dans la console.

2. Déclare une constante `TAUX_TVA` valant `0.20`. Essaie ensuite de lui réassigner une valeur. Que se passe-t-il ? Pourquoi ?

3. Crée trois variables : `estConnecte` (booléen), `score` (nombre), `pseudo` (chaîne). Affiche le type de chacune avec `typeof`.

4. Déclare une variable `resultat` sans lui donner de valeur. Affiche-la. Que vaut-elle ? Quel est son type ?

5. Crée une variable `message` avec la valeur `null`. Affiche son type. Pourquoi le résultat est-il surprenant ?

6. Construis une phrase avec des **template literals** : `"Bonjour, je m'appelle [prénom] et j'ai [age] ans."`. Utilise tes variables de l'exercice 1.

7. Tu gères un stock de magasin. Déclare des variables pour : le nom du produit (`"Café moulu"`), son prix unitaire (`4.50`), la quantité en stock (`120`), et s'il est en promotion (`false`). Affiche un résumé en console avec un template literal.

8. Crée une variable `anneeNaissance` et calcule l'âge approximatif en soustrayant de `2025`. Stocke le résultat dans `ageCalcule` et affiche : `"Né(e) en 1995 → environ 30 ans"`.

9. Déclare une variable `ville` puis réassigne-la trois fois avec trois villes différentes. Affiche la valeur finale. Pourquoi utilise-t-on `let` et pas `const` ici ?

10. Crée une variable `prixBillet` à `12.5` et `nombrePersonnes` à `4`. Calcule le coût total et affiche : `"Total pour 4 personnes : 50 €"`.

11. Un capteur météo renvoie des données. Déclare : `temperatureActuelle` (nombre décimal), `humidite` (entier en %), `ventEnKmh` (nombre), `pluie` (booléen). Affiche chaque valeur avec son unité via un template literal.

12. Quelle est la différence entre `var`, `let` et `const` ? Teste le comportement de `var` dans un bloc `if` versus `let`, et explique ce que tu observes.

13. Déclare une constante `VITESSE_LUMIERE` à `299792458` (m/s). Calcule le temps en secondes que met la lumière pour parcourir 150 000 000 km (distance Terre-Soleil). Affiche le résultat.

14. Un restaurant enregistre une commande. Crée des variables : `nomClient`, `nombreCouverts`, `tableNumero`, `commandeEnCours` (booléen). Affiche un ticket simplifié avec template literals.

15. Crée deux variables `x = "5"` (string) et `y = 5` (number). Affiche leurs types. Sont-elles égales avec `==` ? Avec `===` ? Explique pourquoi.

---

## Série 2 — Opérations et conditions

> **Notions :** opérateurs arithmétiques, opérateurs de comparaison, `if`/`else if`/`else`, opérateur ternaire, `switch`.

1. Crée `a = 15` et `b = 4`. Calcule et affiche leur somme, différence, produit, quotient, et reste (`%`).

2. Déclare `heure` (entre 0 et 23). Affiche `"Bonjour"` (6-11), `"Bon après-midi"` (12-17), `"Bonsoir"` (18-21), `"Bonne nuit"` sinon.

3. Crée `temperature`. Affiche `"Chaud"` (> 30°C), `"Froid"` (< 10°C), sinon `"Tempéré"`.

4. Utilise un **opérateur ternaire** pour assigner `"majeur"` ou `"mineur"` à `statut` selon `age`.

5. Teste et explique ces comparaisons : `5 == "5"`, `5 === "5"`, `null == undefined`, `null === undefined`.

6. Crée `note` (0-20). Affiche la mention : `"Insuffisant"` (< 10), `"Passable"` (10-11), `"Assez bien"` (12-13), `"Bien"` (14-15), `"Très bien"` (16-17), `"Excellent"` (18-20).

7. Un parking facture 2€/heure, maximum 15€/jour. Crée `heuresGarees` et calcule le montant à payer.

8. Une boutique applique des remises selon le montant : 0% (< 50€), 5% (50-99€), 10% (100-199€), 15% (≥ 200€). Calcule et affiche le prix final.

9. Utilise `switch` pour afficher le nom du jour selon un numéro (1 = lundi ... 7 = dimanche). Gère les cas invalides.

10. Un cinéma : `"enfant"` (< 12 ans) → 5€, `"etudiant"` → 7€, `"adulte"` → 10€, `"senior"` (> 65 ans) → 6€. Calcule le tarif à partir de `typeSpectateur` et `ageSpectateur`.

11. Écris une condition qui vérifie si une année est **bissextile** (divisible par 4, sauf par 100, sauf par 400).

12. Un distributeur automatique vérifie si le montant inséré couvre le prix. Affiche soit la monnaie à rendre, soit le montant manquant.

13. Calcule l'IMC (`poids / taille²`). Affiche la catégorie : `"Insuffisance pondérale"` (< 18.5), `"Normal"` (18.5-24.9), `"Surpoids"` (25-29.9), `"Obésité"` (≥ 30).

14. Une app de livraison : gratuit si commande > 30€, sinon 2.99€. Si distance > 10 km, ajoute 1€. Calcule et affiche les frais.

15. Un jeu attribue un rang selon le score : `"Bronze"` (0-999), `"Argent"` (1000-4999), `"Or"` (5000-9999), `"Platine"` (10000-49999), `"Diamant"` (≥ 50000).

---

## Série 3 — Listes (tableaux / arrays)

> **Notions :** déclaration, index, `.length`, `.push()`, `.pop()`, `.shift()`, `.unshift()`, `.indexOf()`, `.includes()`, `.splice()`, `.slice()`, `.sort()`, `.reverse()`, spread sur tableaux.

1. Crée `fruits = ["pomme", "banane", "cerise", "mangue"]`. Affiche le premier et le dernier élément.

2. Ajoute `"fraise"` à la fin et `"citron"` au début. Affiche le tableau.

3. Supprime le dernier élément, puis le premier. Affiche à chaque fois l'élément supprimé et le tableau restant.

4. Affiche l'index de `"cerise"`. Vérifie si `"kiwi"` est présent.

5. Crée un tableau de 5 nombres. Calcule et affiche leur somme et leur moyenne.

6. Depuis `["lundi","mardi","mercredi","jeudi","vendredi","samedi","dimanche"]`, extrait les 5 jours de semaine avec `.slice()`.

7. Remplace `"mercredi"` par `"mercredi (férié)"` avec `.splice()`.

8. Crée un tableau de prénoms. Si un prénom donné est présent, affiche son index ; sinon `"Prénom introuvable"`.

9. Liste de courses : `["pain","lait","oeufs","beurre","fromage"]`. Ajoute `"café"`, supprime `"lait"`. Affiche la liste finale.

10. Tableau de 7 températures journalières. Trouve la plus haute et la plus basse **sans** `Math.max`/`Math.min` (avec une boucle).

11. Tableau de numéros de loterie : `[14, 7, 32, 5, 18, 42, 9]`. Trie-les en ordre croissant. Explique pourquoi `.sort()` nécessite une fonction de comparaison pour les nombres.

12. Playlist musicale. Ajoute 3 chansons, supprime la deuxième, déplace la première en dernière position. Affiche la playlist à chaque étape.

13. Tableau de 10 notes. Compte combien sont au-dessus de la moyenne. Affiche le nombre et le pourcentage.

14. Fusionne `["Alice","Bob"]` et `["Claire","David"]` avec le **spread operator**.

15. Tableau avec doublons : `[1, 2, 3, 2, 4, 1, 5]`. Crée un tableau sans doublons avec `Set` et le spread.

16. Génère un tableau de sièges numérotés de 1 à 120 avec une boucle `for`, puis extrais les sièges 50 à 60 avec `.slice()`.

17. Tableau de noms : `["Zara","Alice","Marc","Eva","Bob"]`. Trie-les alphabétiquement, puis dans l'ordre inverse.

---

## Série 4 — Boucles

> **Notions :** `for`, `while`, `for...of`, `for...in`, `.forEach()`, `break`, `continue`, boucles imbriquées.

1. Affiche les nombres de 1 à 20 avec une boucle `for`.

2. Affiche uniquement les nombres pairs de 1 à 50.

3. Parcours `fruits` avec `for...of` et affiche chaque élément en majuscules.

4. Crée un tableau de notes. Avec `.forEach()`, affiche chaque note et si elle est au-dessus ou en dessous de la moyenne.

5. Simule une connexion avec `while` : teste un tableau de tentatives `["azerty","pass","secret123"]`. Affiche le résultat pour chaque tentative.

6. Affiche la table de multiplication de 7 (7×1 à 7×10).

7. Parcours un tableau de nombres. Saute les multiples de 3 (`continue`). Arrête au premier nombre négatif (`break`).

8. Compte à rebours de 10 à 0. Affiche `"Décollage !"` à la fin.

9. Rendu de monnaie : à partir d'un montant (ex. 83€), calcule combien de billets/pièces de chaque valeur (50, 20, 10, 5, 2, 1) avec une boucle sur un tableau de valeurs.

10. Affiche un triangle d'étoiles avec des boucles imbriquées (hauteur 5) :
    ```
    *
    **
    ***
    ****
    *****
    ```

11. Tableau de produits avec prix. Calcule le total du panier. Affiche chaque produit et le total.

12. Un distributeur attribue des tickets numérotés 100 à 150. Génère ce tableau avec `for`, puis affiche uniquement les numéros pairs.

13. Jeu de devinette : nombre secret = `42`. Tableau de tentatives : `[10, 55, 42, 30]`. Pour chaque tentative affiche `"trop petit"`, `"trop grand"` ou `"trouvé !"`. Arrête dès que trouvé.

14. Parcours un bulletin scolaire avec `for...in` :
    ```js
    { maths: 14, français: 12, histoire: 16, anglais: 11 }
    ```
    Affiche chaque matière/note et calcule la moyenne.

15. Génère les 20 premiers termes de la suite de Fibonacci et stocke-les dans un tableau.

16. Tableau de produits avec stock. Trouve le premier produit en rupture (quantité = 0) et affiche son nom. Utilise `break`.

17. Tableau de phrases. Pour chaque phrase, affiche le nombre de mots qu'elle contient (avec `.split(" ")`).

---

## Série 5 — Objets

> **Notions :** déclaration, dot/bracket notation, ajout/modification/suppression, `Object.keys()`, `.values()`, `.entries()`, `for...in`, méthodes dans un objet, objets imbriqués.

1. Crée `personne` avec `nom`, `prenom`, `age`, `ville`. Affiche chaque propriété.

2. Ajoute `email`, modifie `ville`, supprime `age`. Affiche l'objet.

3. Affiche les clés avec `Object.keys()`, les valeurs avec `Object.values()`, les deux avec `Object.entries()`.

4. Objet `produit` : `{ nom:"Laptop", prix:899, stock:12, disponible:true }`. Affiche : `"Le Laptop est disponible pour 899€ (12 en stock)."`.

5. Objet `voiture` avec propriété `moteur` imbriquée. Accède au nombre de chevaux et à la cylindrée.

6. Parcours `personne` avec `for...in` et affiche `"clé : valeur"` pour chaque propriété.

7. Tableau de 5 élèves `{nom, note}`. Trouve et affiche l'élève avec la note la plus haute.

8. Crée un objet `compteBancaire` avec `titulaire`, `solde`, et deux méthodes : `deposer(montant)` et `retirer(montant)` (ne descend pas sous 0). Teste les deux.

9. Objet `rectangle` avec `largeur`, `hauteur`, et deux méthodes `aire()` et `perimetre()`. Affiche les résultats.

10. Carnet d'adresses : tableau d'objets `{nom, telephone, email}`. Ajoute 3 contacts, puis trouve `"Alice"` avec `.find()`.

11. Objet `etudiant` avec notes imbriquées par matière :
    ```js
    { nom:"Lucas", notes:{ maths:15, anglais:13, sport:18 } }
    ```
    Calcule sa moyenne générale.

12. Objet `config` : `{ theme:"clair", langue:"fr", notifications:true, fontSize:14 }`. Affiche uniquement les paramètres qui valent `true` ou un nombre > 10.

13. Écris une fonction `creerUtilisateur(nom, email, role)` qui retourne un objet avec ces champs plus `creeLe` (date du jour). Crée 2 utilisateurs.

14. Compare `{ nom:"Alice", age:25 }` et `{ nom:"Alice", age:25 }` avec `===`. Explique le résultat et propose une alternative correcte.

15. Objet `panier` avec un tableau `articles` (objets `{nom, prix}`) et une méthode `total()`. Ajoute 3 articles et affiche le total.

---

## Série 6 — Fonctions

> **Notions :** déclaration, expression, fonctions fléchées, paramètres, valeurs par défaut, `return`, portée, callbacks, closures.

1. Écris `direBonjour(prenom)` qui retourne `"Bonjour, [prenom] !"`.

2. Écris `addition(a, b)`. Réécris-la en fonction fléchée.

3. Écris `estPair(nombre)` → `true` si pair, `false` sinon.

4. Écris `maxDeDeux(a, b)` sans `Math.max()`.

5. Écris `repeter(texte, fois = 3)` : `repeter("yo")` → `"yo yo yo"`.

6. Écris `calculerPrix(prixHT, taux = 0.20)` → prix TTC arrondi à 2 décimales.

7. Écris `inverserTableau(tableau)` → copie inversée sans modifier l'original.

8. Écris `filtrerPairs(tableau)` avec une boucle, puis avec `.filter()`.

9. Écris `convertirTemperature(valeur, unite)` : `"C"` → Fahrenheit, `"F"` → Celsius. Arrondi à 1 décimale.

10. Écris `genererEmail(prenom, nom, domaine = "entreprise.fr")` → `"prenom.nom@entreprise.fr"` en minuscules.

11. Écris `estAnagramme(mot1, mot2)` → `true` si mêmes lettres dans un ordre différent. (`"chien"` / `"niche"`).

12. Écris `compterMots(texte)` → nombre de mots. Gère le texte vide.

13. Écris `appliquer(tableau, fn)` qui applique `fn` à chaque élément et retourne le nouveau tableau. Teste avec une fonction qui double les nombres.

14. Écris `memoiser(fn)` : retourne une fonction qui mémorise les résultats pour éviter de recalculer deux fois avec les mêmes arguments. (Introduction aux closures.)

15. Écris `creerCompteur(debut = 0)` qui retourne un objet avec trois méthodes : `incrementer()`, `decrementer()`, `valeur()`. (Closure en pratique.)

---

## Série 7 — Méthodes avancées sur les tableaux

> **Notions :** `.map()`, `.filter()`, `.find()`, `.findIndex()`, `.some()`, `.every()`, `.reduce()`, `.flat()`, `.flatMap()`, `.sort()` avec comparateur.

1. Tableau de prix → augmente tous de 10% avec `.map()`.

2. Tableau de prénoms → filtre ceux de plus de 5 lettres avec `.filter()`.

3. Tableau d'élèves `{nom, note}` → trouve le premier avec note > 15 avec `.find()`.

4. `.some()` : au moins un élève sous 10 ? `.every()` : tous au-dessus de 8 ?

5. Calcule la somme d'un tableau de nombres avec `.reduce()`.

6. Tableau de mots → tableau des longueurs avec `.map()`, puis filtre ceux > 4 lettres.

7. Tableau de produits `{nom, prix, categorie}` → filtre `"electronique"`, trie par prix croissant, retourne les noms.

8. Tableau de transactions `{type:"credit"/"debit", montant}` → calcule le solde avec `.reduce()`.

9. Tableau d'employés `{nom, salaire, departement}` → noms des employés de `"Marketing"` (`.filter()` + `.map()`).

10. Tableau avec doublons `[3,1,4,1,5,9,2,6,5,3]` → déduplique avec `.filter()` et `.indexOf()` (sans `Set`).

11. Tableau de films `{titre, annee}` → trie du plus récent au plus ancien.

12. Matrice `[[1,2],[3,4],[5,6]]` → aplatit avec `.flat()`, calcule la somme totale.

13. Tableau de commandes `{client, produits:[...]}` → liste tous les produits commandés (tous clients) avec `.flatMap()`.

14. Notes `[12,8,15,10,18,6,14]` → calcule moyenne, note max, note min, nombre de notes au-dessus de la moyenne.

15. Tableau de personnes `{nom, ville}` → regroupe par ville avec `.reduce()` : `{ Paris:["Alice","Bob"], Lyon:["Claire"] }`.

---

## Série 8 — Manipulation de chaînes de caractères

> **Notions :** `.length`, `.toUpperCase/toLowerCase()`, `.trim()`, `.includes()`, `.startsWith()`, `.endsWith()`, `.replace()`, `.replaceAll()`, `.split()`, `.join()`, `.substring()`, `.padStart()`.

1. `phrase = "  Bonjour le monde !  "` → supprime les espaces aux extrémités.

2. Vérifie si la phrase contient `"monde"`, commence par `"Bonjour"`, finit par `"!"`.

3. Remplace `"monde"` par `"JavaScript"` dans la phrase.

4. Transforme la phrase en tableau de mots, inverse l'ordre, réassemble.

5. Écris `capitaliser(texte)` → première lettre en majuscule, reste en minuscule.

6. Écris `compterOccurrences(texte, caractere)` → compte les apparitions avec une boucle.

7. Écris `estPalindrome(mot)` → `true` si le mot se lit pareil dans les deux sens.

8. Numéro de téléphone `"06 12-34.56 78"` → nettoie pour n'avoir que les chiffres : `"0612345678"`.

9. Génère un slug d'URL : `"Le Guide du Développeur Web"` → `"le-guide-du-developpeur-web"`.

10. Code de suivi de 12 chiffres : si trop court, complète avec des zéros à gauche avec `.padStart()`. Ex : `"4521"` → `"000000004521"`.

11. Écris `tronquer(texte, longueurMax)` → retourne les premiers `longueurMax` caractères suivis de `"..."` si nécessaire.

12. Écris `validerMotDePasse(mdp)` → `true` si au moins 8 caractères, une majuscule et un chiffre.

13. Écris `inverserMots(phrase)` → inverse l'ordre des mots sans inverser les lettres. `"Je suis dev"` → `"dev suis Je"`.

14. Formate un nombre en prix : `1234.5` → `"1 234,50 €"` (avec `.toLocaleString()` ou manipulation manuelle).

15. Écris `masquerEmail(email)` → `"alice@gmail.com"` → `"al***@gmail.com"` (garde les 2 premiers caractères).

16. Écris `initiales(nomComplet)` → retourne les initiales en majuscules. `"jean-pierre martin"` → `"JM"`.

---

## Série 9 — Objets avancés et déstructuration

> **Notions :** déstructuration d'objets et tableaux, renommage, valeurs par défaut, spread, rest, copie superficielle vs profonde.

1. Déstructure `personne` pour extraire `nom` et `ville` dans deux variables.

2. Déstructure `["Alice", 25, "Paris"]` → variables `nom`, `age`, `ville`.

3. Déstructure avec valeur par défaut : `const { nom, pays = "France" } = { nom:"Alice" }`. Affiche `pays`. Explique.

4. Copie `utilisateur` avec spread. Modifie la copie. Vérifie que l'original est intact.

5. Fusionne `adresse` et `contact` en un seul objet avec spread.

6. Écris `afficherInfos({ nom, age, ville = "inconnue" })` qui affiche les propriétés. (Déstructuration en paramètre.)

7. Écris `somme(...nombres)` → somme de tous les arguments.

8. Déstructure en **renommant** : `const { nom: nomDuProduit, prix: prixUnitaire } = produit`. Affiche les deux variables.

9. Déstructure une réponse API imbriquée en une ligne :
   ```js
   const reponse = { statut:200, data:{ utilisateur:{ nom:"Alice", age:28 } } };
   ```

10. Rest dans la déstructuration : `const [premier, deuxieme, ...reste] = [10,20,30,40,50]`. Affiche et explique `reste`.

11. Tableau de commandes `[client, produit, quantite]` (tableaux). Déstructure chaque commande dans un `for...of` et affiche une phrase.

12. Écris `mettreAJour(objet, modifications)` → retourne un nouvel objet fusionnant les deux sans modifier l'original.

13. Démontre la limite du spread (copie superficielle) : modifie une propriété imbriquée de la copie. Que se passe-t-il dans l'original ?

14. Écris `extraireChamps(objet, ...champs)` → retourne un objet avec seulement les propriétés demandées.

15. Échange les valeurs de `a` et `b` sans variable temporaire, avec la déstructuration de tableau.

---

## Série 10 — Asynchrone : Promesses et async/await

> **Notions :** `setTimeout`, `Promise`, `.then()`, `.catch()`, `.finally()`, `async`/`await`, `Promise.all()`, `Promise.race()`.

1. `setTimeout` : affiche `"3 secondes se sont écoulées"` après 3000ms. Qu'illustre cela sur l'asynchrone ?

2. Crée une Promise qui se résout après 2s avec `"Succès !"`. Enchaîne `.then()` pour afficher.

3. Fonction `diviser(a, b)` → Promise résolue (résultat) ou rejetée (`"Division par zéro"`). Gère avec `.then()` et `.catch()`.

4. Réécris l'exercice 3 avec `async/await` et `try/catch`.

5. Utilise cette fonction pour simuler une API :
   ```js
   function fakeApi(id) {
     return new Promise((resolve, reject) => {
       setTimeout(() => {
         if (id > 0) resolve({ id, nom: "Produit " + id, prix: id * 10 });
         else reject("ID invalide");
       }, 1000);
     });
   }
   ```
   Appelle avec `id = 3` puis `id = -1`. Affiche résultat ou erreur.

6. Deux appels simultanés à `fakeApi` (`id = 1` et `id = 2`) avec `Promise.all()`. Affiche quand les deux sont résolus.

7. Ajoute `.finally()` à la promesse de l'exercice 3 pour afficher `"Opération terminée"` dans tous les cas.

8. Écris `attendreEtAfficher(message, delaiMs)` → Promise qui se résout après `delaiMs` ms en affichant `message`. Chaîne 3 appels avec `.then()`.

9. Simule le chargement d'un profil en deux étapes asynchrones (récupérer l'ID → récupérer le profil). Utilise `async/await`.

10. `Promise.race()` : deux promesses (1s et 3s). Affiche laquelle gagne. Quel est l'usage pratique de `Promise.race()` ?

11. Écris `reessayer(fn, tentativesMax)` : réexécute `fn` si elle échoue, jusqu'à `tentativesMax` tentatives. Simule une fonction qui échoue 2 fois puis réussit.

12. Simule le chargement parallèle de 3 ressources avec `Promise.all()`. Affiche un message de chargement pendant l'attente, puis les résultats.

---

## Récapitulatif des compétences visées

| Série | Compétences |
|---|---|
| 1 | Variables, types, template literals, `var`/`let`/`const` |
| 2 | Opérateurs, conditions, `switch`, opérateur ternaire |
| 3 | Tableaux et méthodes de base, `.sort()`, spread, `Set` |
| 4 | Boucles (`for`, `while`, `for...of`, `forEach`), `break`, `continue` |
| 5 | Objets, propriétés, méthodes, objets imbriqués |
| 6 | Fonctions, paramètres, valeurs par défaut, fléchées, callbacks, closures |
| 7 | `.map()`, `.filter()`, `.reduce()`, `.flat()`, `.flatMap()` |
| 8 | Manipulation de chaînes, formatage, validation |
| 9 | Déstructuration, spread, rest, copie superficielle vs profonde |
| 10 | Asynchrone, Promesses, `async/await`, `Promise.all`, `Promise.race` |
