PARTIE 1 — CONFIGURATION DE BASE

🔶 Question 1 
Pourquoi R1 répond-il « unreachable » au lieu de transmettre le paquet ?

Au début du TP, R1 ne possède que les routes correspondant à ses réseaux directement connectés et locaux. Il ne possède aucune route vers le réseau 172.16.8.0/24.
Il ne connaît donc aucun chemin pour atteindre PC3 (172.16.8.10). Il détruit le paquet et renvoie à PC1 un message ICMP Destination unreachable.

PARTIE 2 — REMISE DIRECTE

🔶 Q2.1 — Quelle adresse IP est demandée dans l’ARP Request ? Pourquoi celle-ci ?

PC1 demande l'adresse MAC correspondant à 192.168.10.12, qui est l'adresse IP de PC2. Les deux machines appartiennent au même réseau 192.168.10.0/24. PC1 peut donc communiquer directement avec PC2.

🔶 Q2.2 — La MAC de R1 apparaît-elle dans l’échange ? Conclure.


Non, la MAC de R1 n'apparaît pas dans l'échange ARP entre PC1 et PC2. Cela montre que la communication se fait directement entre les deux PC, sans passer par le routeur.

🔶 Q2.3 — Écrire le calcul (ET logique avec le masque /24) qui permet à PC1 de décider que PC2 est local.

Adresse IP de PC1 : 192.168.10.11
Masque /24 : 255.255.255.0

PARTIE 3 — LA REMISE INDIRECTE

🔶 Q3.1 — Sur le segment 1, quelle IP est cherchée par l’ARP ? Pourquoi PC1 ne cherche-t-il pas la MAC de 172.16.8.10 ?


PC1 cherche l’adresse MAC de sa passerelle par défaut, 192.168.10.1 (R1). En effet, PC1 et PC3 ne sont pas dans le même réseau. PC1 ne peut donc pas communiquer directement avec PC3 : il transmet le paquet à son routeur, qui se chargera de l’acheminer vers la destination.

🔶 Q3.2 — Comparer les colonnes IP et MAC entre les trois segments. Qu’est-ce qui change, qu’est-ce qui ne change pas ?


Les adresses IP source et destination restent identiques pendant tout le trajet : l’IP source reste celle de PC1 et l’IP destination reste 172.16.8.10.
En revanche, les adresses MAC source et destination changent à chaque segment, car chaque routeur crée une nouvelle trame Ethernet pour transmettre le paquet au prochain équipement.

🔶 Q3.3 — Sur quel segment a lieu une remise directe ? Quel équipement la réalise ?


La remise directe a lieu sur le segment 3, entre R2 et PC3. R2 réalise cette remise, car PC3 appartient au réseau directement connecté 172.16.8.0/24.
🔶 Q3.4 — Expliquer l’évolution du TTL.


Le TTL diminue de 1 à chaque passage par un routeur afin d’éviter qu’un paquet circule indéfiniment sur le réseau. Dans notre cas, le paquet traverse R1 puis R2 : le TTL diminue donc de 2 entre PC1 et PC3.

PARTIE 4

 4.5 – EXERCICE SUR PAPIER
1. Destination : 192.168.10.12
Route retenue : 192.168.10.0/24
Saut suivant ou interface : LAN A
Résultat attendu : Livraison directe à PC2.
1. Destination : 10.0.13.2
Route retenue : 10.0.13.0/30
Saut suivant ou interface : GigabitEthernet2/0
Résultat attendu : Livraison directe à R3.
1. Destination : 172.16.5.10
Route retenue : 172.16.5.0/24
Saut suivant ou interface : R3 (10.0.13.2)
Résultat attendu : PC4 joignable.
1. Destination : 172.16.5.200
Route retenue : 172.16.5.200/32
Saut suivant ou interface : Null0
Résultat attendu : Paquet détruit par R1.
1. Destination : 172.16.5.201
Route retenue : 172.16.5.0/24
Saut suivant ou interface : R3 (10.0.13.2)
Résultat attendu : Paquet transmis vers R3.
1. Destination : 172.16.8.10
Route retenue : 172.16.0.0/16
Saut suivant ou interface : R2 (10.0.12.2)
Résultat attendu : PC3 atteint.
1. Destination : 172.16.200.1
Route retenue : 172.16.0.0/16
Saut suivant ou interface : R2 (10.0.12.2)
Résultat attendu : Destination inconnue de R2, paquet rejeté.
1. Destination : 172.17.0.1
Route retenue : Aucune route
Saut suivant ou interface : Aucun
Résultat attendu : Paquet détruit par R1.

PARTIE 5 — LA ROUTE PAR DÉFAUT

🔶  Q5.1 — 172.16.200.1 n’existe nulle part. Pourquoi R1 ne l’envoie-t-il pas vers R4 par la route par défaut ?


Parce que l’adresse 172.16.200.1 appartient au réseau 172.16.0.0/16. R1 possède déjà une route vers ce réseau qui passe par R2 (10.0.12.2).
La route /16 est plus spécifique que la route par défaut /0. R1 envoie donc le paquet vers R2 au lieu de l’envoyer vers R4.

🔶  Q5.2 — 172.17.0.1 ressemble à 172.16.0.0/16. Pourquoi ne correspond-il pas ?


Justifier en binaire sur le 2e octet.
Le deuxième octet de 172.16.0.0/16 est 16, alors que celui de 172.17.0.1 est 17.
En binaire :
16 = 00010000
17 = 00010001
La route /16 compare les 16 premiers bits. Or, les deux premiers octets ne sont pas identiques. L’adresse 172.17.0.1 ne correspond donc pas à la route 172.16.0.0/16.
R1 utilise alors la route par défaut vers R4.

🔶  Q5.3 — Combien de bits la route 0.0.0.0/0 compare-t-elle ? 


En déduire pourquoi elle perd toujours contre une autre route qui correspond.
La route 0.0.0.0/0 compare 0 bit. Elle peut donc correspondre à toutes les adresses IP.
Cependant, si une autre route correspond à la destination, elle est toujours préférée lorsqu'elle possède un préfixe plus long : /16, /24 ou /32.
La route par défaut est donc utilisée uniquement lorsqu'aucune autre route ne correspond.


🔶 Q5.4 — On ajoute sur R2 une route par défaut vers R1. Que va-t-il arriver au paquet destiné à 172.16.200.1 ?


R1 envoie le paquet à R2 grâce à sa route 172.16.0.0/16. R2 ne connaissant pas directement cette destination, il utilise sa nouvelle route par défaut pour renvoyer le paquet vers R1.
R1 renvoie alors le paquet vers R2. Il se produit donc une boucle de routage entre R1 et R2.
Le TTL diminue à chaque passage par un routeur jusqu'à atteindre zéro. Le paquet est finalement détruit et un message ICMP Time exceeded est renvoyé.
La commande trace 172.16.200.1 permet d'observer cette répétition du chemin entre R1 et R2.
