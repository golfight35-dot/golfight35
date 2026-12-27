# Jeu de cartes — consignes de contribution

Le nom est provisoire. Préserver l’autonomie du jeu sans compte, avec sauvegarde locale. La League sert uniquement de référence visuelle. Ne pas partager de données, de sessions, de services ni de ressources privées entre les applications.

- Vérifier la branche, le commit et le travail local existant avant intervention. Préserver les 32 cartes, les règles, le tirage, l’état de partie et les anciennes sauvegardes. Ne jamais exposer une main privée lors du passage du téléphone, du retour ou de la reprise.
- Servir `index.html` et ses ressources en HTTP local sur le port 8765. Suivre le README pour Node.js, Playwright et Chromium. À la racine, lancer les suites pertinentes avec `node tests/<suite>.cjs`. Pour la régression complète, exécuter `verify`, `audit`, `recovery`, `lot1`, `lot2` et `visual`. Examiner les fichiers générés avant tout commit.
- Tester à origine constante une partie existante, 2 et 4 joueurs, 9 et 18 trous, attaque, chaos, bonus, interruption, reprise et fin. Vérifier aussi le stockage indisponible et l’affichage des surnoms comme texte. Justifier séparément tout changement d’assertion visuelle sans affaiblir les tests métier.

## Test de Toto — AI Engineering Standard V1

Commencer en lecture seule. Identifier la version de départ, le parcours concerné, les contraintes du dépôt et les risques. Reproduire le problème et relever les résultats avant correction. Privilégier le plus petit changement vérifiable et réversible.

Travailler sur copie isolée avec des données fictives. Sans autorisation explicite, aucune modification de données ou systèmes réels, publication, modification de droits, dépense ou souscription. Expurger les preuves de toute donnée personnelle et de tout secret.

### Procédures de revue

Ces intitulés désignent des procédures à suivre, pas des commandes installées. `/TECH-AUDIT` examine les neuf axes suivants et hiérarchise les constats par gravité, preuve et impact.

1. Architecture — `/ARCHITECT` délimite les responsabilités, les interfaces et les flux.
2. Cybersécurité — `/SECURITY` vérifie défensivement les contrôles OWASP pertinents, les entrées, les accès et les secrets. `/REDTEAM` conteste les hypothèses sur cas simulés et autorisés.
3. Maintenabilité — `/REFACTOR` simplifie sans changer le comportement et sépare la refonte du correctif.
4. Fiabilité et SRE — `/PREMORTEM` anticipe les pannes et la reprise. `/INCIDENT` mesure l’impact, préserve les preuves et propose le confinement. `/POSTMORTEM` documente causes et prévention.
5. Intégrité — `/DATA-INTEGRITY` contrôle invariants, compatibilité, doublons et restauration.
6. Qualité — relire le diff, les erreurs et l’accessibilité. `/DEPENDENCIES` examine nécessité, versions, licences, risques et coûts.
7. Tests — `/TEST` couvre le parcours nominal, les limites et les échecs. `/REGRESSION` compare avant et après à scénario identique.
8. DevOps — `/RELEASE` applique la liste ci-dessous. `/HANDOVER` transmet révision, preuves, risques résiduels et procédure de retour arrière.
9. Performances — `/PERFORMANCE` compare poids, temps de chargement et réactivité à conditions égales.

Pour une retouche cosmétique, cibler le parcours modifié, les captures avant/après et l’absence de changement fonctionnel. Pour les accès, le stockage, les règles métier, la synchronisation ou le déploiement, séparer conception, réalisation et contre-expertise indépendante dans une autre session sur une révision identifiée.

### Décision de release

- [ ] Non-régression et intégrité vérifiées depuis le point d’entrée utilisateur.
- [ ] Sécurité, confidentialité, erreurs, interruption et reprise contrôlées.
- [ ] Ergonomie mobile vérifiée sur petit écran, y compris lisibilité, débordements et cibles tactiles.
- [ ] Architecture et périmètre du diff conformes, sans dépendance inattendue.
- [ ] Dépôt, branche, commit, projet, environnement, domaine et déclenchements automatiques confirmés avant publication. Identifier la version à restaurer, les étapes de retour arrière et les contrôles après déploiement.
- [ ] Autorisation explicite pour la cible et l’action prévues, coût validé.

Distinguer **observé**, **testé**, **fusionné** et **déployé**. Citer fichiers et lignes ou résultats reproductibles, SHA, environnement et limites. Ne cocher que ce qui est vérifié. **GO** si les contrôles applicables passent, **GO conditionnel** si des réserves non critiques restent à lever avec responsable et échéance, **NO GO** si risque critique, cible, restauration ou autorisation non établies. Un avis favorable ne vaut jamais autorisation de publier.
