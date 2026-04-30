La VM4 correspond au serveur webmail. Son rôle est de permettre aux utilisateurs d’accéder à leurs emails facilement, depuis un navigateur web.

Sur cette machine, on utilise Roundcube, qui est une interface web de messagerie. Elle permet aux utilisateurs de lire, envoyer et organiser leurs emails sans avoir besoin d’un logiciel comme Outlook. Il suffit simplement d’un navigateur.

Cette VM utilise également Nginx, qui est configuré comme un reverse proxy. Son rôle est de gérer les connexions entrantes, notamment depuis Internet, et de les rediriger vers le bon service.

Un point très important est la sécurisation des échanges. Grâce à Nginx, les connexions sont chiffrées en HTTPS avec des certificats TLS. Cela garantit que les données échangées, comme les identifiants ou les emails, ne peuvent pas être interceptées.

Cette machine joue donc un rôle clé pour l’accessibilité, notamment pour les employés en télétravail, qui peuvent consulter leurs emails à distance de manière sécurisée.