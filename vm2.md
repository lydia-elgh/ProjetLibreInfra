La VM2 correspond au serveur LDAP. Son rôle principal est de gérer tous les utilisateurs de l’entreprise de manière centralisée.

Concrètement, au lieu de créer des comptes utilisateurs sur chaque service séparément, tous les comptes sont stockés dans LDAP. Cela permet de simplifier l’administration et d’avoir une gestion unique des identifiants.

Sur cette machine, on utilise OpenLDAP. Ce service permet de stocker les informations des utilisateurs sous forme d’une arborescence. Par exemple, on retrouve un domaine comme dc=entreprise,dc=local, puis des unités organisationnelles comme ou=users, dans lesquelles sont stockés les utilisateurs.

Chaque utilisateur possède plusieurs informations, comme un identifiant, une adresse mail et un mot de passe. Ces informations sont ensuite utilisées par les autres services, comme le serveur mail, pour authentifier les utilisateurs.

La VM2 joue donc un rôle essentiel dans la sécurité, car elle permet de contrôler qui a accès au système. Lorsqu’un utilisateur se connecte à sa messagerie, les identifiants sont vérifiés via LDAP.

Cela permet aussi une meilleure gestion des droits et une plus grande cohérence dans tout le système.