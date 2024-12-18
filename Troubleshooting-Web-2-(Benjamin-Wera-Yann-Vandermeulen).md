# Identification du problème
Après avoir run le fichier de réparation de config `repair-config.sh` pour que le serveur démarre correctement, je teste la connexion au serveur depuis le poste de direction en faisant la commande links `http://www.woodytoys.lab`

![image](https://github.com/user-attachments/assets/5ead687a-460a-4c85-b621-b8e4e3ef41a8)
![image](https://github.com/user-attachments/assets/36d22e45-1e5b-44b7-8df1-e83028729e1e)
![image](https://github.com/user-attachments/assets/a6b5849a-fdad-4c18-8901-9cd6ba6bcff3)



On peut voir depuis l'interface links et la trace wireshark qu'une connexion a bien été établie avec le serveur, mais que celui-ci renvoie le code d'erreur 404 ce qui signifie que le serveur ne trouve pas la ressource qu'on lui demande. Netstat nltpu nous montre aussi que le serveur écoute sur le bon port 80 donc le serveur est bien actif

# Collecte des symptômes

Comme je demande au serveur l'url de base sans chemin il se pourrait que ce soit un problème de chemin par défaut mal configuré. Je teste donc links avec l'url `http://www.woodytoys.lab/index.html` pour voir si j'obtiens quelque chose en spécifiant la ressource explicitement

![image](https://github.com/user-attachments/assets/d81d35d4-fc56-4f73-a493-69e710413b99)
![image](https://github.com/user-attachments/assets/c9db03f3-a3e2-4152-9bf8-ff053f13fb3a)

On peut voir avec links qu'une page apparait, sur wireshark on voit le code de retour 200 qui prouve que cette fois le serveur a bien pu identifier la ressource, il y a donc un problème lorsque l'on ne spécifie pas la ressource explicitement

# Description du problème

![image](https://github.com/user-attachments/assets/30181f37-228a-4f40-83ab-9938b17e45a5)

On peut voir dans le fichier de configuration www.woodytoys.lab que le DirectoryIndex est configuré sur `home.html` au lieu de `index.html`, la vraie page d'accueil si aucune ressource n'est spécifiée

# Proposition de solution

Il suffit de remplacer `home.html` par la bonne page d'accueil `index.html `

![image](https://github.com/user-attachments/assets/192e95ed-034e-4b75-814a-e08031b0d3a6)

Et le problème est résolu

