Welcome to the Stormshield_logs_viwer wiki!

## Présentation
 Stormshield_logs_viwer (SLV), vous permez de visualiser les logs stormshield (syslog) dans une interface web, simple. C'est une alternative au logiciel intergre Event Report.
### Fonctions
* Résumé mensuel des logs
* Résumé journalier des logs
* Stats par utilisateurs
* Stats par machines
* Stats par interface (VPN, VLAN, Internet)

## Pré requis
ACtuellement l'application n'a été test que sous Windows avec un serveur IIS, PHP 5.X et MySQL

## Installation
Copier le contenu dans le repertoire web de votre serveur (vhost)
Créer une base de données et injecter le fichier sql dans extra
Configurer la connexion à la base de donné en modifier le fichier config/config.php
Modifier le fichier fwlog_parser.cmd pour le faire corresponde à votre configuration

## Utilisation
Copier les fichiers logs dans log/fw
executer fwlog_parser.cmd
Ouvrer votre nagigateur et aller à l'adresse de votre site.

## Automatisation
Il est possible de créer des taches planifiers pour que les fichiers de logs soient copiés automatiquement dans log/fw et ensuite excuter le script php pour la generation des stats 
