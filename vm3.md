La VM3 correspond au serveur de sauvegarde. Son rôle est de protéger les données de l’entreprise, en particulier les emails, contre toute perte.

Sur cette machine, on utilise BorgBackup, un outil qui permet de réaliser des sauvegardes automatiques et régulières. Concrètement, il copie les données importantes, comme les boîtes mail, depuis le serveur principal vers un espace sécurisé.

L’intérêt principal de cette VM est d’assurer la continuité du service. En cas de panne du serveur mail, d’erreur humaine ou même d’attaque, il est possible de restaurer les données à partir des sauvegardes.

BorgBackup permet également d’optimiser le stockage grâce à la déduplication. Cela signifie que seules les modifications sont enregistrées, ce qui économise de l’espace disque.

De plus, les sauvegardes peuvent être planifiées automatiquement, ce qui évite les oublis et garantit une protection constante des données.