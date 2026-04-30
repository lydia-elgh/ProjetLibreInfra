La VM1 correspond au serveur mail, c’est la machine la plus importante de toute l’infrastructure. Son rôle est de gérer l’ensemble des échanges d’emails, c’est-à-dire l’envoi, la réception et le stockage des messages.

Pour assurer ces fonctions, plusieurs services sont installés sur cette machine.

Tout d’abord, on utilise Postfix, qui est le serveur SMTP. Son rôle est de gérer l’envoi des emails. Lorsqu’un utilisateur envoie un message, c’est Postfix qui se charge de l’acheminer vers le bon destinataire, que ce soit en interne ou vers l’extérieur.

Ensuite, on utilise Dovecot, qui permet la réception et le stockage des emails. Il utilise des protocoles comme IMAP pour permettre aux utilisateurs de consulter leurs messages depuis différents supports, comme un ordinateur ou un smartphone.

La VM1 intègre également des outils de sécurité indispensables. Par exemple, SpamAssassin permet de filtrer les emails indésirables, ce qui protège les utilisateurs contre le spam. Fail2Ban, quant à lui, permet de bloquer automatiquement les tentatives de connexion suspectes, notamment les attaques par force brute.

En plus de cela, un pare-feu est configuré avec UFW pour contrôler les accès au serveur et limiter les connexions non autorisées.

Cette machine est donc essentielle, car elle centralise tous les flux de messagerie et garantit à la fois le bon fonctionnement et la sécurité des échanges.