Les extensions BasicConfig et AdvanceConfig permettent de configurer l'application xPL. Elles se chargent aussi de sauvegarder ces éléments de configuration sur le disque. Pour plus d'informations sur ces extensions consulter la section Extensions prédéfinies du [wiki de la librairie xPLLib](https://github.com/FragJage/xPLLib/wiki).
## Nom du fichier de configuration
Le fichier de configuration est stocké dans le dossier personnel de l'utilisateur, dans un sous-dossier avec un . et le nom du vendeur du module. Le nom du fichier prend le nom du module xPL. L'extension est ini ou conf suivant le système d'exploitation.

Par exemple, le fichier de configuation pour le module `fragxpl-chrono.default` démarré par l'utilisateur `lambda` sera
* `C:\User\lambda\.fragxpl\chrono.ini` sous Windows
* `/home/lambda/.fragxpl\chrono.conf` sous linux

## Extension BasicConfig
L'extension BasicConfig crée une section xPL dans le fichier de configuration. Chaque paramètre initialisé dans cette extension ajoute une ligne dans la section.

Exemple :

    [xPL]
    interval=10
    newconf=default

## Extension AdvanceConfig
L'extension AdvanceConfig crée une section par device paramétré dans le fichier de configuration. Chaque paramètre initialisé dans cette extension ajoute une ligne dans la section, sauf pour le nom du device qui est utilisé pour le nom de section.

Exemple :

    [Sauna]
    source = fragxpl-onewire.sauna:chauffage
    unit = HOUR
    resetperiod = 1
    resetunit = MONTH
    savevalue = 0

## Classe xPLDevCfg

La classe xPLDevCfg utilise l'extension BasicConfig pour paramétrer 
    AddBasicConfig("newconf", ConfigItem::Reconf, GetInstance());
    AddBasicConfig("interval", ConfigItem::Reconf, "5");
    #ifdef DEBUG
    AddBasicConfig("logdestination", ConfigItem::Reconf, "cout");
    AddBasicConfig("loglevel", ConfigItem::Reconf, "5");
    #else
    AddBasicConfig("logdestination", ConfigItem::Reconf, "cerr");
    AddBasicConfig("loglevel", ConfigItem::Reconf, "2");
    #endif // DEBUG
    AddBasicConfig("logmodule", ConfigItem::Option, "");
    AddBasicConfig("logfunction", ConfigItem::Option, "");
    AddBasicConfig("group", ConfigItem::Option, 16);
    AddBasicConfig("filter", ConfigItem::Option, 16);
    AddBasicConfig("network", ConfigItem::Config, "");