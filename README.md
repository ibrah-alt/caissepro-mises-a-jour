# CaissePro — mises à jour

Ce dépôt sert uniquement à **distribuer les mises à jour** du logiciel de caisse CaissePro.

- Chaque version est publiée dans l'onglet **Releases**. Elle contient l'annonce `latest.json`
  (avec sa signature `latest.json.sig`) et les paquets de mise à jour `.cpmaj`.
- CaissePro vérifie lui-même toutes les 6 heures la dernière version publiée, la télécharge en
  arrière-plan, puis propose à l'administrateur de l'installer.
- Tous les fichiers sont **signés** : CaissePro refuse tout fichier qui n'a pas été signé par
  son éditeur ou qui a été modifié.

Le code source du logiciel ne se trouve **pas** ici.

Pour toute question, contactez votre prestataire CaissePro.
