## Observations
La commande `links http://www.woodytoys;lab` nous amenent bien vers le le bon site mais la commande `http://blog.woodytoys.lab` nous envoie aussi vers le site de www

## Outils

### Wireshark 
On voit qu'on envoie bien une requête à blog et pas www donc pas de problème ici

![image](https://github.com/user-attachments/assets/9dc3973e-1ac9-4e4a-9a93-1797f1521513)


### netstat
Par contre ici le netstat nous montre que le service apache2 écoute sur le port 80 mais aussi le port 8000 ce qui n'est pas normal

![image](https://github.com/user-attachments/assets/e07e7485-9495-4439-9035-c566c05b9f28)


## Problème
Je vérifie que blog écoute bien sur le port 8000 avec la commande `apache2 -S`

![image](https://github.com/user-attachments/assets/78950339-7b74-4dec-afd2-3aec4bfc3f23)
Et c'est bien le cas, je regarde si il n'y a pas d'autres problème en essayant de me connecter au site en précisant le port 8000 et je me connecte bien au site blog donc le port est le seul problème

![image](https://github.com/user-attachments/assets/4aa83e72-ee1c-4f88-8f7e-b5c7372140f3)


## Résolution
Modification du port d'écoute dans le fichier `blog-woodytoys-lab.conf`

![image](https://github.com/user-attachments/assets/f267b856-30d6-4dd8-a6a0-6ee0ca05503c)
Et maintenant on peut voir que le links marche sans soucis

![image](https://github.com/user-attachments/assets/62ec1aba-2436-4421-9f8d-2e0406267873)

