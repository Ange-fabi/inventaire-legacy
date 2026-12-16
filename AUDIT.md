-------------------------------
LISTE DES VULNERABILITES
-------------------------------

1- fichier .env : peut contenir des secrets 
solution : le retirer de l'historique et l'ignorer 

2- pas de gitignore : abscent, necessaire pour les fichiers qui ne doivent 
pas etre suivi par git 
solution: le creer

3-target/ : fichier de compilation Java 
solution : l'exclure avec git

4-README : Absent
solution : le creer 
