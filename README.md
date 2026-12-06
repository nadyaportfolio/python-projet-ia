# Détecter les anomalies avant le nettoyage, avec l'IA

**Outil** : Python (pandas, Pandera, fg-data-profiling) · Claude en assistant de code · **Projet 11** · reprise du P6 BottleNeck

**Objectif** : produire, avant le nettoyage, une synthèse des anomalies pour le Data Analyst et un export pour le métier, reproductible sur de nouveaux exports.

**Démarche**
- Veille : 3 axes tirés des faiblesses du P6 (automatiser l'EDA, détecter les anomalies, écrire le code avec l'IA), les outils comparés avec la même grille
- Cadrage : une Baseline (les 9 anomalies trouvées à la main dans le P6), 2 hypothèses et 10 critères fixés avant les tests
- Tests : 2 options, chacune sans puis avec les 9 règles métier, sur l'export du P6 et 2 exports simulés
- Protocole : l'IA ne reçoit que la structure des fichiers (df.info()), dans un chat neuf ; 15 essais tracés dans un journal

**Résultats**
- Sans règles métier, l'outil passe à côté : 1 anomalie sur 9 (option A), 3 sur 9 (option B)
- Avec les 9 règles : 9 sur 9, avec les mêmes chiffres que la Baseline
- Sur un nouvel export de même structure : A retrouve les 9 anomalies, B se trompe sur une règle sans prévenir
- Quand des colonnes sont renommées : les deux options s'arrêtent

**Décision** : option A retenue (fg-data-profiling + Pandera, avec les règles métier), 8 critères sur 10 contre 6.

**Ce que l'IA a fait, ce que j'ai fait**
- L'IA : écrire le code, générer les exports de test, pré-trier les alertes
- Moi : le besoin, les 9 règles métier, la Baseline, les critères, la vérification de chaque chiffre et les décisions

**Pour le métier** : un fichier Excel de 80 lignes, une ligne par anomalie, avec une fiche de prise en main d'une page (dans la documentation).

**Limites** : seule la détection est automatisée ; une anomalie d'un type nouveau demande une nouvelle règle ; le code dépend des noms de colonnes.

**Compétences** : veille et choix d'outils, conduite de tests comparatifs, usage critique de l'IA, contrôle qualité des données, documentation

**Fichiers** : `NA_P6_ameliore.ipynb`, `Documentation de la demarche.docx`, `Présentation.pptx`
