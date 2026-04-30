Login : Admin Projet / sysadmin
Password : Admin123 !


Sujet : Infrastructure complète de messagerie d’entreprise sécurisée et résiliente
Contexte du projet
Une PME en pleine croissance souhaite reprendre le contrôle de ses communications électroniques en remplaçant les services de messagerie externes par une infrastructure interne complète.
L’entreprise souhaite une solution sécurisée, accessible à distance, tolérante aux pannes et intégrée à son système d’information. Cette plateforme devra également répondre aux exigences de sécurité, de sauvegarde et de traçabilité des communications.
L’infrastructure devra être déployée dans un environnement virtualisé et permettre une administration simple et documentée.

Brief client
Le client souhaite une solution de messagerie interne permettant :
•	aux employés d’envoyer et recevoir des emails
•	d’accéder à leurs mails depuis leur poste, un navigateur ou un smartphone
•	de garantir la sécurité des communications
•	de maintenir le service même en cas de panne d’un serveur
•	de gérer automatiquement les comptes utilisateurs via un annuaire
•	de conserver et sauvegarder les emails pour éviter toute perte de données
•	d’autoriser un accès sécurisé depuis Internet pour les employés en télétravail
La solution devra être économique, open source et facilement administrable.

Objectif
Concevoir et déployer une infrastructure complète de messagerie d’entreprise intégrant :
•	un serveur mail sécurisé
•	une architecture redondante
•	une gestion centralisée des utilisateurs
•	un système d’archivage et de sauvegarde
•	un accès distant sécurisé


Infrastructure virtualisée : vmware
Serveur d’envoi d’emails : postfix
Serveur de réception et stockage des emails : Dovecot
Accès web aux emails : roundcube
Gestion des utilisateurs : openldap
Sécurisation des connexions : 
Pare-feu :
•	UFW
Protection brute force :
•	Fail2ban
Anti-spam :
•	SpamAssassin

Accès depuis Internet : Nginx (proxy)
Sauvegarde des emails : BorgBackup
Système d’exploitation des serveurs : ubuntu (vmware)

Répartition : 
-Mica : Serveur mail sécurisé, architecture redondante, accès distant sécurisé
-Lydia : gestion centralisé des utilisateurs, système d’archivage et de sauvegarde

