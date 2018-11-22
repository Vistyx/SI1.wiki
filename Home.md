# 1. Les rudiments

##### Statut d'un script 

```
l.barbier@www ~ > $ whoami    
l.barbier

l.barbier@www ~                                                                                               
> $ echo $?  
0

l.barbier@www ~ > $ ls /zOrG       
ls: impossible d'accéder à '/zOrG': Aucun fichier ou dossier de ce type

l.barbier@www ~ > $ echo $?                       
2
```

 * Ensuite pour pouvoir créer le fichier affiche_param.sh on tape la commande touch et pour écrire le Listing 1, on exécute la commande nano.

#### Script bash/ Listing 1 : 

- Ce script bash permet d'afficher certains arguments passés en paramètre en fonction de leur position.

```
> $ touch affiche_param.sh
```
```
l.barbier@www ~ > $ nano affiche_param.sh
```
```bash
#!/bin/bash 
# affiche_param.sh

echo "Le nom de ce script est : $0"
echo "Le 1er parametre est : $1"
echo "Le 3eme parametre est : $3"
echo "Le 10eme parametre est : ${10}"
echo "Le 15eme parametre est : ${15}" 
```

#### Droits d'exécution au fichier script/ Listing 2 : 

 - Maintenant il faut donner les droits d'exécution au fichier de script pour pouvoir l'exécuter.

```
l.barbier@www ~ > $ ./affiche_param.sh                             
zsh: permission non accordée: ./affiche_param.sh

l.barbier@www ~ > $ chmod u+x affiche_param.sh                                                                       
l.barbier@www ~ > $ ./affiche_param.sh 
Le nom de ce script est : ./affiche_param.sh
Le 1er parametre est : 
Le 3eme parametre est : 
Le 10eme parametre est : 
Le 15eme parametre est : 
```

#### Travail à faire 

### 1. Tester le script du Listing 1 dans le fichier avec comme paramètres, les nombres de 1 à 16 :

```
> $ ./affiche_param.sh 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16
```
  * Le résultat qui est obtenu est que les différents paramètres ont un chiffre qui leur sont attribués ; le résultat est : 

```
Le nom de ce script est : ./affiche_param.sh
Le 1er parametre est : 1
Le 3eme parametre est : 3
Le 10eme parametre est : 10
Le 15eme parametre est : 15
```


### 2. Tester à nouveau ce script avec un nouvel appel :

```  
> $ ./affiche_param.sh un 2 trois 4 5 6 7 8 9 dix 11 12 13 14 quinze 16
```

  * Avec ce nouvel appel on a remplacé les chiffres par des chiffres écrient en lettres ; le résultat est :

```
Le nom de ce script est : ./affiche_param.sh
Le 1er parametre est : un
Le 3eme parametre est : trois
Le 10eme parametre est : dix
Le 15eme parametre est : quinze
```

### 3. Tester ce script avec l'appel suivant :

``` 
> $ ./affiche_param.sh un 2 le 3eme 4 5 6 7 8 9 dix 11 12 13 14 le 15eme 16 
```

  * Avec ce nouvel appel on a remplacé les chiffres en mots ; le résultat est :

``` 
Le nom de ce script est : ./affiche_param.sh
Le 1er parametre est : un
Le 3eme parametre est : le
Le 10eme parametre est : 9
Le 15eme parametre est : 14
```

### 4. Tester enfin avec le script avec cet appel :

```
> $ ./affiche_param.sh un 2 "le 3eme" 4 5 6 7 8 9 dix 11 12 13 14 "le 15eme" 16
```   

  * Avec ce nouvel appel on a remplacé les chiffres en mots mais cette fois ci on les a mis entre guillemets ; le résultat est :

```
Le nom de ce script est : ./affiche_param.sh
Le 1er parametre est : un
Le 3eme parametre est : le 3eme
Le 10eme parametre est : dix
Le 15eme parametre est : le 15eme
```

### 5. Conclusion :
* On peut rentrer des paramètres comme ci dessus, mais lorsqu'on veut écrire des mots contenant un espace (le 3eme) il faut obligatoirement mettre les "" sinon ils ne seront pas liés.

 
# 2. Les variables spéciales


* Ensuite pour pouvoir créer le fichier affiche_param_2.sh on tape la commande touch et pour écrire le Listing 3, on exécute la commande nano.

#### Script bash mettant plusieurs variables en oeuvre/ Listing 3 :

```bash
#!/bin/bash
# affiche_param_2.sh

#affichage du nom du script
echo "Le nom de mon script est : $0"

#affichage du nombre de parametres
echo "Vous avez passe $# parametres"

#Liste des parametres (un seul argument)
for param in "$*"
do
        echo "Voici la liste des parametres (un parametre par argument) : $param"
done

#Liste des parametres (un parametre par argument)
echo "Voici la liste des parametres (un parametre par argument) :"
for param in "$@"
do
        echo -e "\tParametre : $param"
done

# Affichage du processus
echo "Le PID du shell qui execute le script est : $$"

# Execution commande qui s'execute en arriere-plan
sleep 100 &
# Affichage du processus lance en arriere-plan
echo "Le PID de la derniere commande executee en arriere-plan est : $!"

# Affichage du code retour de la derniere commande "echo"
echo "Le code retour de la commande precedente est : $?"

#Generation d'une erreur
echo "Generation d'une erreur..."
#Affichage de la mauvaise commande
echo "ls /etc/password 2>/dev/null"
ls etc/password 2>/dev/null 

#Affichage du code retour de la derniere commande  
echo "Le code retour de la commande precedente est : $?" 

exit
```

##### Tester le script du Listing 3 :

*  Avant de le tester il faut lui donner les droits pour pouvoir l'exécuter

```
l.barbier@www ~ > $ chmod u+x affiche_param_2.sh 
```

*  Maintenant on peut tester le script

```
l.barbier@www ~ > $ ./affiche_param_2.sh 1 2 3 quatre 5 six             

Le nom de mon script est : ./affiche_param_2.sh
Vous avez passe 6 parametres
Voici la liste des parametres (un parametre par argument) : 1 2 3 quatre 5 six
Voici la liste des parametres (un parametre par argument) :
-e 	Parametre : 1
-e 	Parametre : 2
-e 	Parametre : 3
-e 	Parametre : quatre
-e 	Parametre : 5
-e 	Parametre : six
Le PID du shell qui execute le script est : 28907
Le PID de la derniere commande executee en arriere-plan est : 28908
Le code retour de la commande precedente est : 0
Generation d'une erreur...
ls /etc/password 2>/dev/null
Le code retour de la commande precedente est : 2
```

* On peut remarquer que les valeurs 28907 et 28908 sont les processus qui sont lancés lors de l'exécution du script


# 3. Les structures de contrôle


## Travail à faire :


### 1. Ecrire un script pour permettre d'afficher le contenu du fichier /etc/hostname mais seulement si il existe (Il s'appellera script_hostname.sh) 


```bash
if [ -f /etc/hostname ]

then
        cat etc/hostname

else
        echo "le fichier n'existe pas"

fi
```

* Ensuite il faut exécuter le script pour pouvoir le tester. 

``` 
> $ ./script_hostname.sh                                                                                          
cat: etc/hostname: Aucun fichier ou dossier de ce type
```

* Comme nous pouvons le remarquer, le fichier n'existe pas.

### 2. Ecrire un script qui va permettre de créer un répertoire **TEST** à la racine du répertoire personnel de l'utilisateur si il n'existe pas déjà. (On l'appellera script-test.sh)

```bash
if [ -d /home/l.barbier/TEST ]

then
        echo "Le Repertoire existe deja"

else
        mkdir /home/l.barbier/TEST
        echo "le Repertoire a bien ete cree"
fi
```

*  Maintenant nous pouvons tester ce script.

```
> $ ./script-test.sh                                                                                       
le Repertoire a bien ete cree
```

* Ici le Répertoire n'était pas crée donc grâce au script, on a pu le créer.

### 3. Ecrire un script qui prend en entrée le nom d'un programme et qui affiche la liste des numéros de processus qui correspondent au programme (On l'appellera aff_pid.sh)

```bash
for param in "$1"
do
echo "PID du programme $1"
done

ps -C $1 -o pid

sleep 100 &

echo "$!"
```

* Ensuite après avoir crée ce script, il faut maintenant l'exécuter avec un programme existant comme **zsh**.

```
> $ ./aff_pid.sh zsh   
PID du programme zsh
13058
19267
22755
23213
23342
23424
23577
23621
23875
24095
24419
24683
25089
25756
26445
26537
26742
27254
29200
```

### 4. Ecrire un script qui s'appellera **jeter.sh** qui va permettre de manipuler une poubelle de fichiers.

* Pour pouvoir effectuer ce script il va falloir créer un fichier **jeter.sh** en faisant la commande ****touch****, puis écrire avec ****nano**** mais il ne faut surtout pas oublier de lui donner les droits nécessaires afin de pouvoir l'exécuter.  


```bash
if [ $# -gt 1 ]
then
        case $1 in -l)

                ls  /home/l.barbier/poubelle
                ;;

        -c)
                rm -r /home/l.barbier/poubelle
                ;;

        *)
                for parametre in $@
        do 
        if [ -f /home/l.barbier/poubelle ]
        then
                mv $@ home/l.barbier/poubelle
                ;;

fi
esac
done
exit 0
```