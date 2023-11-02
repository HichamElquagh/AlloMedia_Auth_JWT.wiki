### La page de connexion
C'est la page qui offre à l'utilisateur la possibilité de se connecter en fournissant son adresse e-mail et son mot de passe. La route est : `http://localhost:3000/login`

### La page d'inscription
C'est la page qui offre à l'utilisateur la possibilité de s'inscrire en fournissant une adresse e-mail valide qui n'existe pas dans la base de données, un nom et un mot de passe valide. La route est : http://localhost:3000/register

### La page d'activation
Lorsque l'utilisateur s'inscrit avec succès, il recevra un e-mail avec des instructions pour vérifier son compte. Après avoir suivi les instructions, il obtient une confirmation de la page d'activation. La route est : `http://localhost:3000/verifemail`

### La page de mot de passe oublié
C'est la page qui offre à l'utilisateur la possibilité de récupérer son compte et de définir un nouveau mot de passe en cas d'oubli de son mot de passe actuel. L'utilisateur doit fournir son adresse e-mail et attendre un e-mail avec des instructions. La route est : `http://localhost:3000/forgot-password`

### La page de réinitialisation du mot de passe
C'est la page qui offre à l'utilisateur la possibilité de définir un nouveau mot de passe après avoir cliqué sur le lien reçu par e-mail, puis de saisir un nouveau mot de passe valide. La route est : `http://localhost:3000/reset-password`

### La page du tableau de bord du client
C'est la page qui offre à l'utilisateur (rôle client) une vue d'ensemble de ses données et activités après s'être connecté avec succès. Le tableau de bord peut contenir des informations telles que des statistiques, des graphiques et des liens rapides vers d'autres fonctionnalités. La route est : `http://localhost:3000/home/client`

### La page du tableau de bord du manager
C'est la page qui offre à l'utilisateur (rôle manager) une vue d'ensemble de ses données et activités après s'être connecté avec succès. Le tableau de bord peut contenir des informations telles que des statistiques, des graphiques et des liens rapides vers d'autres fonctionnalités. La route est : `http://localhost:3000/home/manager`

### La page du tableau de bord du livreur
C'est la page qui offre à l'utilisateur (rôle livreur) une vue d'ensemble de ses données et activités après s'être connecté avec succès. Le tableau de bord peut contenir des informations telles que des statistiques, des graphiques et des liens rapides vers d'autres fonctionnalités. La route est : `http://localhost:3000/home/livreur`

### La page de déconnexion
C'est la page qui permet à l'utilisateur de se déconnecter de son compte. Lorsqu'il accède à cette page, il est déconnecté et redirigé vers la page d'accueil ou une page de connexion. La route est :`http://localhost:3000/logout`
