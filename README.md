# Lab 6 — Automatisation des tests avec GitHub Actions

## Préparer le projet

![Versions et structure du projet dans VS Code](captures/01-projet.png)

Node.js, npm et Git sont disponibles. Le premier commit contient la calculatrice et le fichier de test.

![Installation de Jest et vérification dans VS Code](captures/02-installation.png)

Jest est installé. Il signale que le fichier de test ne contient encore aucun test.

## Tester la calculatrice

![Addition et soustraction validées dans VS Code](captures/03-tests.png)

Les deux tests passent, pour l’addition et la soustraction.

![Échec volontaire du test d’addition dans VS Code](captures/04-regression.png)

Jest affiche le résultat attendu et le résultat obtenu après la modification volontaire de l’addition.

![Test de multiplication en échec dans VS Code](captures/05-multiplication-manquante.png)

Le test échoue parce que la fonction de multiplication n’existe pas encore.

## Automatiser les tests

![Configuration du workflow sur GitHub](captures/06-workflow.png)

Le workflow récupère le dépôt, prépare Node.js, installe les dépendances et lance Jest.

![Première exécution du workflow sur GitHub Actions](captures/07-premiere-ci.png)

La première exécution du workflow réussit.

![Rapport JUnit sur GitHub Actions](captures/08-junit.png)

Le rapport JUnit est disponible dans l’artéfact `test-report`.

![Pipeline en échec sur GitHub Actions](captures/09-ci-echec.png)

Le commit qui ajoute le test de multiplication fait échouer le pipeline. Le rapport JUnit reste disponible.

![Journal du test en échec dans GitHub Actions](captures/09-journal-jest.png)

Le journal indique que la fonction `multiply` est absente. Les deux autres tests passent.

## Corriger et mesurer la couverture

![Tests après correction dans VS Code](captures/10-correction-locale.png)

Une fois la multiplication ajoutée, les trois tests passent.

![Pipeline réussi après correction sur GitHub Actions](captures/11-ci-reussie.png)

GitHub Actions confirme que la correction passe en CI.

![Couverture Jest dans VS Code](captures/12-couverture-locale.png)

Jest mesure 100 % de couverture sur la calculatrice.

![Rapport de couverture sur GitHub Actions](captures/13-couverture-ci.png)

Le pipeline publie les deux artéfacts `coverage-report` et `test-report`.
