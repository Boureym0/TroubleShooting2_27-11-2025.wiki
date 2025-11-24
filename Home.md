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


## 3. Identification et description du problème

Le problème lié à ce troubleshooting devrait venir de la résolution D?S d'une adresse donnée. 
Je vérifie l'addresse ip du serveur DNS et tente un ping depuis l'ordinateur de direction pour vérifier si le serveur est joignable
<img width="156" height="28" alt="image" src="https://github.com/user-attachments/assets/f5035f63-b1a5-4e2d-b889-af6b3b3e8755" />
<img width="615" height="147" alt="image" src="https://github.com/user-attachments/assets/4b83baba-37b1-4219-9860-e08b4be8e87b" />

J'utilise la commande dig pour vérifier si le serveur DNS répond correctement, avec une erreur ou ne réponds pas
<img width="787" height="184" alt="image" src="https://github.com/user-attachments/assets/bcd3a366-1ce1-4326-820d-41294e7c758c" />

La ligne d'erreur _**WARNING : Recursion requested but not available**_ nous indique qu'il ya un problème au niveau de la récursion dans le fichier de configuration. On demande la recursion mais celle-ci n'est pas disponible.

Je me rends dans le fichier de configuration afin de confirmer mon hypothèse 

<img width="669" height="299" alt="image" src="https://github.com/user-attachments/assets/7b5747f7-6bf8-4483-85c7-b4efc64931f7" />

L'adresse de recursion ne correspond a aucune adresse du réseau et ne permet donc aucune récursion.


4. Proposition de solution

Pour résoudre ce problème, nous pouvons nous rendre dans le fichier de configuration et en modifiant les adresses permises dans la recursion par une adresse correcte. 

<img width="630" height="135" alt="image" src="https://github.com/user-attachments/assets/c21917b5-c058-4337-aa5e-714e24df6f07" />


Dorénavant, lorsqu'on ping www.google.com depuis le pc de direction nous accedons bel et bien l'adresse.

<img width="884" height="248" alt="image" src="https://github.com/user-attachments/assets/feb885b0-271f-4751-82fe-034790b91b4c" />


Validez votre résolution :
donnez les commandes à utiliser pour prouver que le bug est résolu.
montrer une preuve (screenshot) que c'est bien le cas