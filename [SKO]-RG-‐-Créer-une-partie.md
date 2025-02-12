Une partie doit pouvoir contenir entre 1 et 8 joueurs.
Si la partie comporte moins de 1 joueur, celle-ci est automatiquement supprimée.
Si la partie comporte 8 joueurs, elle n'est plus joignable et l'utilisateur en est informé par le message : 'Partie complète. Vous ne pouvez pas la rejoindre'
Elle possède un identifiant unique qui ne peut pas être réutilisé tant qu'une partie ayant cet identifiant existe déjà.
L'identifiant unique sera au format : `Math.random().toString(36).substring(2,9);`.