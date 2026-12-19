## Étudiantes

- Yaye Fatou Niang Dioum
- Fatoumata Bintou Capho Diouf

## Encadrant

Dr Keba Gueye

**Module : Technologie Internet — DUT 2 TR**

**Année académique : 2026–2027**

## TP – ACHEMINEMENT D'UN PAQUET : LA RÈGLE DU PLUS LONG PRÉFIXE: ***réponses aux questions***

## Q1. Pourquoi R1 répond-il « unreachable » au lieu de transmettre le paquet ?
<img width="368" height="53" alt="image" src="https://github.com/user-attachments/assets/624b3f73-02e6-4f1a-8bad-bfa235585e8b" />

Un routeur ne devine jamais un chemin : pour chaque paquet, il consulte sa table de routage et cherche une route qui correspond à l'adresse de destination. Ici, 172.16.8.10 n'appartient à aucun des réseaux connectés de R1 (192.168.10.0/24, 10.0.12.0/30, 10.0.13.0/30 et 10.0.14.0/30), et R1 n'a ni route statique ni route par défaut qui le couvre. Faute de correspondance, R1 ne sait pas à qui confier le paquet : il le détruit et prévient la source par un message ICMP de type 3 (« Destination unreachable »), ce que PC1 affiche avec le code 1 (« host unreachable »).

## Q2.1 Quelle adresse IP est demandée dans l'ARP Request ? Pourquoi celle-ci ?
<img width="399" height="61" alt="image" src="https://github.com/user-attachments/assets/91e55e15-fcb0-46ec-9991-572148d56b8c" />
<img width="389" height="31" alt="image" src="https://github.com/user-attachments/assets/04f83993-4425-467c-bb60-0c387190bfb9" />

L'ARP Request demande « Who has 192.168.10.12 ? », c'est-à-dire l'adresse de la destination elle-même. PC1 a constaté que PC2 est sur son réseau : il peut donc la joindre directement et il lui faut simplement sa MAC pour construire la trame Ethernet.

## Q2.2 La MAC de R1 apparaît-elle dans l'échange ? Conclure.
<img width="399" height="61" alt="image" src="https://github.com/user-attachments/assets/91e55e15-fcb0-46ec-9991-572148d56b8c" />

Non. Aucune trame ne porte la MAC de R1 (ca:01:28:20:00:08, relevée en 3.2) : seules les MAC de PC1 et PC2 apparaissent. On en conclut que, en remise directe, le routeur n'intervient pas ; la trame passe de PC1 à PC2 par le switch SW1, qui travaille uniquement au niveau de la couche 2.

## Q2.3 Écrire le calcul (ET logique avec le masque /24) qui permet à PC1 de décider que PC2 est « local ».

PC1 applique son masque /24 à sa propre adresse et à celle de la destination, puis compare les deux réseaux obtenus.

- 192.168.10.11 : 11000000.10101000.00001010.00001011
- Masque /24 : 11111111.11111111.11111111.00000000
- ET logique : 11000000.10101000.00001010.00000000 = 192.168.10.0

- 192.168.10.12 : 11000000.10101000.00001010.00001100
- Masque /24 : 11111111.11111111.11111111.00000000
- ET logique : 11000000.10101000.00001010.00000000 = 192.168.10.0

Les deux résultats sont identiques (192.168.10.0) : PC2 est sur le même réseau que PC1, donc la remise est directe. Quand PC1 veut joindre PC3 (172.16.8.10), le calcul du ET logique donne un réseau différent du sien : la destination n'est pas locale. PC1 envoie alors la trame à sa passerelle par défaut, R1, et c'est l'adresse IP de la passerelle (192.168.10.1) qu'il résout avec ARP, et non celle de PC3. Ensuite, chaque routeur répète la même logique. Les adresses MAC changent donc à chaque saut, alors que l'adresse IP de destination (172.16.8.10) reste identique du début à la fin.

## Q3.1 Sur le segment 1, quelle IP est cherchée par l'ARP ? Pourquoi PC1 ne cherche-t-il pas la MAC de 172.16.8.10 ?
<img width="383" height="81" alt="image" src="https://github.com/user-attachments/assets/346d347f-a60a-48b7-a543-09a391dc1263" />


L'ARP cherche **192.168.10.1**, l'adresse de la passerelle R1. PC1 ne cherche pas la MAC de 172.16.8.10 car cette adresse n'est pas sur son réseau : une requête ARP est un broadcast qui ne dépasse pas le réseau local, et PC3 ne l'entendrait jamais. PC1 doit donc remettre la trame à R1, la seule machine de son réseau capable de faire suivre le paquet.

## Q3.2 Comparer les colonnes IP et MAC entre les trois segments. Qu'est-ce qui change, qu'est-ce qui ne change pas ?
<img width="383" height="81" alt="image" src="https://github.com/user-attachments/assets/cf086521-4009-4588-a2ca-71272a60bafb" />


<img width="387" height="78" alt="image" src="https://github.com/user-attachments/assets/e48ad366-2094-4d03-ba12-5dbbfffe7db3" />


<img width="385" height="41" alt="image" src="https://github.com/user-attachments/assets/03a6b2db-9d66-438c-a18f-f5df5ed030c5" />


<img width="383" height="85" alt="image" src="https://github.com/user-attachments/assets/921a4331-9735-4f2c-bb06-6428e149cb57" />


Les adresses **IP ne changent pas** : la source reste 192.168.10.11 et la destination 172.16.8.10 sur les trois segments. Les adresses **MAC changent à chaque saut** : PC1 → R1 sur le segment 1, R1 Gi1/0 → R2 Gi0/0 sur le segment 2 et R2 Gi1/0 → PC3 sur le segment 3. Chaque routeur retire l'ancien en-tête Ethernet et en reconstruit un nouveau, avec ses propres MAC et celle du saut suivant. L'adresse IP identifie donc les extrémités de la communication, alors que l'adresse MAC ne vaut que pour un lien.

## Q3.3 Sur quel segment a lieu une remise directe ? Quel équipement la réalise ?
<img width="383" height="85" alt="image" src="https://github.com/user-attachments/assets/256d2eb1-edff-4127-bc3c-57a21ec09d87" />


La remise directe a lieu sur le **segment 3**. R2 a une interface (Gi1/0) directement connectée au réseau 172.16.8.0/24 qui contient PC3 : il fait un ARP sur l'adresse de PC3 elle-même (« Who has 172.16.8.10 ? ») et lui envoie la trame directement. Les segments 1 et 2 sont des remises indirectes, car chaque fois la trame est adressée à un routeur (R1 puis R2) et non à la destination finale.

## Q3.4 Expliquer l'évolution du TTL.
<img width="383" height="81" alt="image" src="https://github.com/user-attachments/assets/cf086521-4009-4588-a2ca-71272a60bafb" />


<img width="387" height="78" alt="image" src="https://github.com/user-attachments/assets/e48ad366-2094-4d03-ba12-5dbbfffe7db3" />


<img width="383" height="85" alt="image" src="https://github.com/user-attachments/assets/921a4331-9735-4f2c-bb06-6428e149cb57" />

Le TTL de l'Echo Request vaut 64 à la sortie de PC1, 63 après R1 et 62 après R2 : **chaque routeur traversé retire 1** au TTL, ce qui évite qu'un paquet circule indéfiniment en cas de boucle. Dans le sens du retour, l'Echo Reply part de PC3 avec 64 et l'on mesure 64, 63 puis 62 de l'autre côté (segment 3, puis 2, puis 1), ce qui est cohérent avec la traversée de R2 et de R1.

## Q4.1 Écrire 172.16.5.10 et 172.16.8.10 en binaire et montrer, bit par bit, pourquoi seule la première correspond à 172.16.5.0/24.

- 172.16.5.0/24 : 10101100.00010000.00000101.xxxxxxxx (24 bits à comparer)
- 172.16.5.10 : 10101100.00010000.00000101.00001010 → 24 bits identiques : CORRESPOND
- 172.16.8.10 : 10101100.00010000.00001000.00001010 → différent au 21e bit : NE CORRESPOND PAS

Les deux premiers octets (172 et 16) sont identiques. Au troisième octet, 5 s'écrit 00000101 et 8 s'écrit 00001000 : les quatre premiers bits sont égaux mais le cinquième diffère (0 contre 1), soit le 21e bit de l'adresse. Or la route /24 impose que les 24 premiers bits soient identiques : 172.16.8.10 n'y correspond pas, alors qu'il correspond bien à la /16, dont seuls les 16 premiers bits sont comparés.

## Q4.2 Pourquoi la route /16 n'est-elle pas supprimée ni ignorée après l'ajout de la /24 ?
<img width="329" height="164" alt="image" src="https://github.com/user-attachments/assets/8053300a-07d7-47c2-bd48-3ed5a91f4f0e" />


Les deux routes décrivent des ensembles d'adresses différents : la /24 est un morceau de la /16. La /16 reste nécessaire pour toutes les autres adresses de 172.16.0.0/16 qui ne sont pas dans 172.16.5.0/24, par exemple 172.16.8.10 (PC3). La table de routage conserve donc toutes les routes, et c'est au moment de traiter chaque paquet que le routeur choisit la plus longue qui correspond : la /24 pour 172.16.5.x et la /16 pour les autres adresses.

## Q4.3 Si l'on ajoute ip route 172.16.5.0 255.255.255.0 10.0.12.2 250 (distance administrative 250), quelle route vers 172.16.5.0/24 est installée ? Et pour 172.16.0.0/16, quelque chose change-t-il ?

Cette nouvelle route a le même préfixe (172.16.5.0/24) que la route existante via R3, mais une distance administrative de 250 contre 1 pour l'ancienne. Entre deux routes de même longueur de préfixe, c'est la distance administrative la plus faible qui l'emporte : la route installée reste 172.16.5.0/24 via 10.0.13.2 (R3). La route à 250 n'apparaît pas dans la table ; elle reste en réserve et ne sera installée que si la première disparaît (route statique « flottante »). Pour 172.16.0.0/16, **rien ne change** : il s'agit d'un autre préfixe, que cet ajout ne concerne pas.

## Q5.1 172.16.200.1 n'existe nulle part. Pourquoi R1 ne l'envoie-t-il pas vers R4 par la route par défaut ?
<img width="382" height="98" alt="image" src="https://github.com/user-attachments/assets/91f337bc-cdd4-478d-b310-8a965a6dfa7d" />


Parce que 172.16.200.1 correspond déjà à la route 172.16.0.0/16 : son préfixe de 16 bits est plus long que celui de la route par défaut (0 bit). R1 applique la règle du plus long préfixe, retient la /16 et envoie le paquet à R2 ; la route par défaut n'est consultée que si aucune autre route ne correspond. Le fait que l'adresse n'existe pas dans le réseau est sans importance pour R1, qui ne regarde que sa table de routage.

## Q5.2 172.17.0.1 « ressemble » à 172.16.0.0/16. Pourquoi ne correspond-il pas ? Justifier en binaire sur le 2e octet.

- 172.16.0.0/16 : 2e octet = 16 = 00010000 (16 premiers bits à comparer)
- 172.17.0.1 : 2e octet = 17 = 00010001

Le premier octet (172) est identique mais, au deuxième octet, 16 s'écrit 00010000 et 17 s'écrit 00010001 : ils diffèrent au dernier bit de cet octet, soit le 16e bit de l'adresse. La route /16 exige que les 16 premiers bits soient identiques, donc 172.17.0.1 ne correspond pas à 172.16.0.0/16. Aucune autre route ne correspond ; seule la route par défaut le couvre, d'où l'envoi vers R4.

## Q5.3 Combien de bits la route 0.0.0.0/0 compare-t-elle ? En déduire pourquoi elle perd toujours contre une autre route qui correspond.

Elle compare **0 bit** : avec un masque de longueur nulle, n'importe quelle adresse « correspond ». Comme la règle du plus long préfixe départage les routes selon le nombre de bits comparés, la route par défaut a la longueur la plus courte possible (0) et perd toujours face à une route de longueur supérieure qui correspond. Elle ne sert que de dernier recours lorsque rien d'autre ne correspond.

## Q5.4 On ajoute sur R2 ip route 0.0.0.0 0.0.0.0 10.0.12.1. Prévoir, puis vérifier avec PC1> trace 172.16.200.1, ce qui arrive au paquet. Retirer ensuite cette route.
<img width="359" height="140" alt="image" src="https://github.com/user-attachments/assets/b51915ea-b35a-4788-81c0-31313182f97c" />

<img width="313" height="117" alt="image" src="https://github.com/user-attachments/assets/56517f78-0ddb-400a-91e8-8e2f75790993" />

<img width="250" height="22" alt="image" src="https://github.com/user-attachments/assets/790c430a-f020-4ee9-a54e-74fd7ff27bbf" />


**Prévision.** R1 envoie 172.16.200.1 à R2 (route /16). R2, qui détruisait jusqu'ici le paquet, dispose désormais d'une route par défaut et le renvoie vers R1 (10.0.12.1). R1 applique de nouveau sa route /16 et le renvoie à R2, et ainsi de suite : le paquet fait des allers-retours entre R1 et R2, une boucle de routage. Le TTL diminue de 1 à chaque routeur traversé et finit par atteindre 0 : le routeur qui le reçoit à ce moment détruit le paquet et envoie un ICMP « Time exceeded ». La commande trace 172.16.200.1 doit alors afficher 192.168.10.1 (R1) au premier saut, puis alterner 10.0.12.2 (R2) et 10.0.12.1 (R1) jusqu'au nombre de sauts maximal.

**Vérification.** Après l'ajout de la route sur R2, sa table de routage affiche « Gateway of last resort is 10.0.12.1 » et la ligne S* 0.0.0.0/0 via 10.0.12.1. Le trace vers 172.16.200.1 confirme la prévision : après R1 au premier saut, les sauts 2 à 8 alternent 10.0.12.2 (R2) et 10.0.12.1 (R1). Le paquet circule en boucle entre R1 et R2 et n'atteint jamais la destination, qui n'existe pas. Les temps de réponse augmentent à chaque aller-retour sur le lien R1–R2. Sans la limite de 8 sauts, le paquet continuerait jusqu'à ce que son TTL tombe à 0 : un routeur le détruirait alors avec un ICMP « Time exceeded ». Cette route par défaut ne sert donc à rien ici : elle transforme un paquet simplement détruit par R2 (« unreachable ») en boucle de routage. On la supprime ensuite avec no ip route 0.0.0.0 0.0.0.0 10.0.12.1, ce qui rétablit le comportement initial de R2 : le paquet est de nouveau détruit avec un « unreachable ».
Nous retirons ensuite la route avec la commande no ip route.
