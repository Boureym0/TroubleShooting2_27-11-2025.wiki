# TroubleShooting 
Auteur(s) : JUNION Benjamin
Date : 22-11-2025
Usage des IAGs : /
Situation 1

## Bug Report

Le directeur se plaint de ne pas avoir d'accès à internet ou à d'autres services de son entreprise. 

Au lancement du service dhcp avec la commande _**dhcpd -d**_ tout semble bien se passer
<img width="797" height="465" alt="image" src="https://github.com/user-attachments/assets/27a1c6ef-c1a1-4042-b8b9-12beeb36ddb0" />

J'utilise netstat -nltpu pour vérifier que le service est bel et bien : 
<img width="803" height="148" alt="image" src="https://github.com/user-attachments/assets/33443fa4-2454-42d0-9585-8b62ed07342b" />

Le service est en cours
Verification sur le pc de direction l'adressage ip du service dhcp au moyen de la commande _**ip a**_ .
<img width="814" height="353" alt="image" src="https://github.com/user-attachments/assets/f9795999-157f-490b-bdac-86f567e5c3fa" />

L'adressage ip est correcte.
On tente de _**ping**_ internet : 
<img width="2055" height="246" alt="image" src="https://github.com/user-attachments/assets/1c1da78b-353e-400e-966c-9a1aaadc1c69" />

La trace wireshark semble correcte et on reçoit bel et bien une réponse de l'exterieur.

Lançons le service DNS :
<img width="806" height="499" alt="image" src="https://github.com/user-attachments/assets/6cbd5aa1-6711-4227-8381-00b8b0b8081d" />

On tente de _**ping www.google.com**_ : 
<img width="667" height="47" alt="image" src="https://github.com/user-attachments/assets/e1f6a640-f188-45eb-800b-7267bb9394d3" />


Résultat observé : 
- Les pcs du réseau savent accéder à internet mais ne savent pas résoudre les adresses

Résultat attendu : 
- On aimerait que les pcs accèdent à internet et sachent résoudre les adresses données


Nommez-le
Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres
Indiquez quel serait le résultat que vous obtiendriez en situation normale (= output attendu)
Donnez l'output obtenu (screenshot ou output textuel selon les circonstances)
Indiquez ce que vous déduisez de cet output (comparaison output attendu/output obtenu + analyse)
Liste des outils :
Dans le cadre de ce cours, vous devez autant que possible utiliser systématiquement :

Wireshark,
netstat,
les logs du/des services concernés
Selon les cas, vous pourriez aussi utiliser :

ping,
traceroute,
ip a,
dig/nslookup,
affichage de fichiers systèmes,
nmap, ...
Note : Au stade actuel, vous ne devez toujours pas aller examiner les fichiers de configuration. Ce sont vos déductions qui vous indiqueront où regarder dans les configs.

3. Identification et description du problème
Sur base de vos indices, vous devriez à présent arriver à comprendre le problème.

Décrivez et expliquez, sur base d'une synthèse des indices récoltés et des conclusions que vous en avez tiré, une hypothèse expliquant le bug observé. Il doit y avoir un lien clair entre les indices et l'hypothèse.
Exemple fictif et non technique :

Mon "bug" est la disparition du chocolat de l'armoire à friandise alors qu'il y avait une tablette complète une heure plus tôt.
J'investigue et récolte un indice : mon fils a du chocolat sur le visage
Hypothèse : mon fils a mangé le chocolat.
Ici, le lien entre l'indice observé et l'hypothèse est assez évident.
Votre hypothèse devrait vous indiquer une erreur probable dans les configurations. Allez à présent vérifier dans les fichiers de configuration si elle est correcte.
4. Proposition de solution
Une fois le problème identifié, il faut le corriger.

Expliquez les changements effectués pour rétablir l'état attendu du système.
Validez votre résolution :
donnez les commandes à utiliser pour prouver que le bug est résolu.
montrer une preuve (screenshot) que c'est bien le cas