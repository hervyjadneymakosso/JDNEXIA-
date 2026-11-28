JDNEXIA — NOUVELLE VERSION

DESIGN
- Interface claire inspirée des codes visuels des réseaux sociaux : bleu, blanc, gris, cartes arrondies.
- Police Inter avec fallback Arial/Helvetica.
- Responsive téléphone, tablette et ordinateur.
- Navigation latérale dans l’espace connecté.

FONCTIONS
- Inscription, connexion, déconnexion, récupération du mot de passe.
- Création d’un espace et adhésion par code.
- Tableau de bord.
- Déclaration et validation des dépôts avec justificatif.
- Demandes et traitement des retraits.
- Gestion des membres et des statuts.
- Paramètres mensuels des taux et objectifs.
- Classement et annonces.
- Paramètres du profil et liens légaux.
- Conditions d’utilisation, politique de confidentialité et aide.

CONFIGURATION
config.js contient déjà l’URL Supabase et la clé publique de ton projet.
Ne jamais mettre une clé service_role dans le navigateur.

IMPORTANT — BASE DE DONNÉES
Cette version réutilise les tables et fonctions déjà présentes dans le SQL JDNEXIA :
organizations, profiles, monthly_settings, deposits, withdrawals, announcements,
create_organization, join_organization, handle_new_user.
Elle ne demande pas de réexécuter le SQL.

PUBLICATION
1. Décompresse l’archive.
2. Importe les fichiers à la racine de ton dépôt GitHub, sans dossier parent.
3. Laisse Netlify publier depuis GitHub.
4. Après publication, ouvre le site dans un nouvel onglet.

LIMITES À CONNAÎTRE
- L’application a besoin d’Internet et du projet Supabase actif.
- Les e-mails de confirmation et de récupération dépendent des réglages Auth de Supabase.
- Les droits réels dépendent des politiques RLS de la base.
- Les commissions présentées sont des estimations basées sur les taux et dépôts disponibles ; elles ne déclenchent aucun paiement.
- Les conditions et la politique sont un modèle initial à adapter aux coordonnées de l’exploitant et aux lois applicables.
