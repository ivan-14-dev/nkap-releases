# Nouveautés de Nkap

Toutes les versions publiées de Nkap pour Android. Les numéros suivent le [versionnage sémantique](https://semver.org/lang/fr/).

## [1.0.0-beta.3] · 31 décembre 2026

### Sécurité
- La session du compte Baysiva n'est plus incluse dans les sauvegardes Android (Google Drive, transfert vers un nouveau téléphone). Restaurer une sauvegarde sur un autre appareil demande désormais de se reconnecter.
- La copie locale des espaces synchronisés est aussi exclue de la sauvegarde : elle est déjà sur les serveurs de Baysiva. Les réglages et les données du mode sans compte restent sauvegardés.
- La mise à jour se fait sans déconnexion. **Mise à jour recommandée** pour toutes les personnes connectées avec un compte.

## [1.0.0-beta.2] · 29 décembre 2026

### Contrôle des dépenses
- **Limites de dépense** : un plafond par jour, par semaine, par mois ou entre deux dates, sur une ou plusieurs catégories, certains membres, certains moyens de paiement ou tout l'espace. Nouveau type « Limite » dans le bouton **+** et dans Plans.
- **Alerte avant d'enregistrer** : Nkap indique quel budget ou quelle limite la dépense fait dépasser, et de combien.
- **Validation par le propriétaire** (option d'une limite) : au-delà du plafond, la dépense d'un éditeur reste « À valider ». Le propriétaire la valide ou la refuse depuis l'accueil, et l'auteur est prévenu.
- **Drapeau rouge** sur les dépenses qui dépassent, dans l'accueil, dans Suivi et dans l'export Excel.
- **Drapeaux manuels** : « À vérifier », « Rembourser », « Justificatif manquant » ou un drapeau libre, posés à la saisie ou ensuite.
- Filtres **Dépassements**, **Drapeaux** et **À valider** dans Suivi ; colonnes Dépassement, Validation et Drapeaux dans Excel.

### Espaces
- **Photo de profil d'un espace**, choisie et retirée par le propriétaire, visible par tous les membres.

### Interface
- Motifs de fond avec billets et pièces.

## [1.0.0-beta.1] · 29 décembre 2026

Première version publique.

### Saisie
- Bouton **+** unique pour ajouter une dépense, un revenu, un budget, un programme, une tâche, un rappel, un objectif, un versement, une catégorie, un champ, un espace ou une invitation. Le dernier type utilisé est retenu, et un appui long ouvre une dépense.
- Clavier de montant plein écran, catégories et moyens de paiement en un geste, champs personnalisés par espace.
- Revenus classés : salaire, prestation, vente, autres.

### Plans
- Budgets sur de vraies dates, avec répétition, filtres par catégorie, membre et moyen de paiement, et rattachement manuel.
- Programmes avec lignes prévues, transformées en dépenses une fois payées.
- Objectifs d'épargne alimentés par des revenus et des versements.
- Calendrier mois, semaine et jour.

### Suivi et rapports
- Grille des opérations avec filtres par membre et par catégorie.
- Rapports par jours, mois et années ; tableau croisé choisi depuis une feuille dédiée ; évaluation des budgets et des objectifs.
- Export Excel : la grille, ou un classeur complet de 6 feuilles.

### Partage
- Espaces partagés avec les rôles propriétaire, éditeur et lecteur.
- Invitations par l'e-mail du compte Baysiva (envoyer, renvoyer, annuler, accepter, refuser), par lien ou par code QR.
- Synchronisation en temps réel et pastille « en ligne » sur les membres connectés.

### Notifications
- Échéances, budgets (80 % puis dépassement), activité des membres, nouveaux membres, invitations, rappels personnels, bilan du mois.
- Détails masqués ou visibles sur l'écran verrouillé, au choix.

### Interface
- Material 3 Expressive, barre de navigation en verre avec icônes seules, mode clair ou sombre, français et anglais.
- Squelettes de chargement et transitions animées entre les écrans et les sections.
- Devise par espace : XAF, XOF, EUR, USD, GBP, CAD, CHF, NGN, GHS, MAD, CNY.

### Limites connues
- Pas encore de version iPhone.
- Les notifications sur l'activité des autres membres arrivent environ toutes les 15 minutes.

[1.0.0-beta.1]: https://github.com/ivan-14-dev/nkap-releases/releases/tag/v1.0.0-beta.1
[1.0.0-beta.2]: https://github.com/ivan-14-dev/nkap-releases/releases/tag/v1.0.0-beta.2
[1.0.0-beta.3]: https://github.com/ivan-14-dev/nkap-releases/releases/tag/v1.0.0-beta.3
