# Plugin pont de l'AIOS

Le pont. La navigation de SM4RT autour d'un cockpit 3D : tu es au centre, entouré de murs d'écrans, un écran par onglet du menu, avec ses chiffres du moment. Un clic déplie l'écran en vraie page SM4RT ; Jarvis s'appelle de partout avec « / ». Il devient ton accueil.

C'est un plugin du socle de l'AIOS ([thomrichard/aios-V2](https://github.com/thomrichard/aios-V2)). Il ne se télécharge que si tu le branches : dans ton AIOS, dis à ton agent « branche le plugin pont ». Il lit le catalogue du socle (`plugins/catalogue.json`), pose ce dépôt dans `plugins/pont/` avec `python3 systeme/scripts/plugins.py telecharger pont`, puis suit [PLUGIN.md](PLUGIN.md).

Une version = un tag (`v1.0.0`). Ce README et `.gitattributes` ne partent pas dans l'archive.
