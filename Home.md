# Bienvenue sur le wiki xPLLib
xPLLib est une librairie C++ pour interagir avec le protocole application xPL.
Son code est cross-plateform et a déjà compilé avec succès sous Windows et Linux avec des processeurs x86 et ARM. Certains projets l'utilisant génère des executables pour Raspberry PI.
Pour plus d'information sur le protocole xPL, consulter [Wikipédia](http://fr.wikipedia.org/wiki/XPL_(protocole)) ou le site du [projet xPL](http://xplproject.org.uk/).

xPLLib est déjà utilisée dans plusieurs projets :
* [xPLThermostat](https://github.com/FragJage/xPLThermostat), crée des thermostats.
* [xPLChrono](https://github.com/FragJage/xPLChrono), crée des compteurs
* [xPLCalcul](https://github.com/FragJage/xPLCalcul), effectue des calculs
* [xPLFictif](https://github.com/FragJage/xPLFictif), crée des devices fictifs
* [xPLOwfs](https://github.com/FragJage/xPLOwfs), tous vos capteurs 1-wire sur le réseau xPL
* [xPLCron](https://github.com/FragJage/xPLCron), le célèbre cron version xPL

# Mise en oeuvre
Copier le contenu du dossier src dans votre projet

    int main(int argc, char* argv[])
    {
        xPL::xPLDevice m_xPLDevice;

        m_xPLDevice.Initialisation("fragxpl", "chrono", "default");
        m_xPLDevice.SetAppName("xPL Chrono", "1.0.0.0");
        m_xPLDevice.Open();

        while(true)
        {
            m_xPLDevice.WaitRecv(500);
        }

        m_xPLDevice.Close();

        return 0;
    }