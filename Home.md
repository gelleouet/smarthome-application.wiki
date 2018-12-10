[Documentation de l'application Raspberry](https://github.com/gelleouet/smarthome-raspberry/wiki)

# Présentation

L'application smarthome est développée en Java et est déployée sous forme d'une webapp (war). La plupart des services nécessaires sont démarrés via des containers Docker, hormis la base de données. 2 instances de l'application sont systématiquement démarrées pour faire du load-balacing et permettre le déploiement de mises à jour sans interruption de service.
