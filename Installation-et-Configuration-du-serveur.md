Installation
------------

1. Télécharger la dernière release ou le master de github

2. Installer les dépendances via `pip install -r requirements.txt`

Configuration
-------------

1. Pour installer des plugins, il suffit de mettre le plugin dans le dossier "Plugins". Les plugins doivent être dans des dossiers et composé d'un fichier "plugin.json" et d'un ou plusieurs fichiers python.

2. Une fois les plugins installé, vous pouvez ouvrir le fichier config.json. Voici les informations qu'il contient : 
- "motd" : Message affiché sur la liste des serveurs minecraft
- "online_mode" : False si vous acceptez les versions crackés, sinon true
- "max_players" : Nombre maximum de joueurs
- "log_level" : Niveau des logs ("debug", "info", "warning", "error", "critical")
- "port" : Port du serveur
- "ip" : IP du serveur
- plugins : Liste des dossiers des plugins contenant les "plugins.json"
- messages : Liste des traductions des messages utilisés par le serveur
- ops : Liste des ops du serveur

3. Une fois ça fait, vous pouvez lancer le serveur via `python PyMine.py`