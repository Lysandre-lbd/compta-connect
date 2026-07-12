# Compta Connect — site de retour bancaire

Ce dossier est un site statique prévu pour GitHub Pages. Il fournit les trois URL
HTTPS exigées par Enable Banking, sans héberger l’application Compta, la clé RSA,
ni les données bancaires.

## Contenu

- `privacy/` : politique de confidentialité concise.
- `terms/` : conditions d’utilisation concises.
- `callback/` : page de retour bancaire. Elle lit `code` et `state`, propose de
  copier le code ou l’URL d’origine, puis retire les paramètres de la barre
  d’adresse avec `history.replaceState`.

Le code du site ne charge aucune ressource tierce et n’utilise ni cookie, ni
analytics, ni formulaire.

## Avant publication

1. Relisez les textes pour vous assurer qu’ils correspondent à votre usage réel.
2. Créez un dépôt GitHub, puis activez GitHub Pages depuis sa branche de
   publication. Les trois URLs publiées doivent être accessibles publiquement en
   HTTPS pour qu’Enable Banking et la banque puissent les atteindre.
4. Après publication, vos URL auront typiquement cette forme :

   ```text
   https://<utilisateur-github>.github.io/<nom-du-depot>/privacy/
   https://<utilisateur-github>.github.io/<nom-du-depot>/terms/
   https://<utilisateur-github>.github.io/<nom-du-depot>/callback/
   ```

4. Saisissez les deux premières URLs dans les champs *Privacy URL* et *Terms URL*
   d’Enable Banking. Enregistrez la troisième comme URL de redirection/callback.

## Utilisation du callback

Après l’autorisation bancaire, la page affiche le code et l’état reçus. Copiez
l’URL de retour complète dans Compta.
Les paramètres sont ensuite retirés de la barre d’adresse. Fermez l’onglet après
avoir finalisé la connexion.

Ne partagez jamais le code, l’URL de retour complète, ni la clé privée RSA.
