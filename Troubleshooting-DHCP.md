# Troubleshooting DHCP

- Auteur(s) :  N. Gosiau
- Date : 11 novembre 2026
- Usage des IAG : Aucun. 


## 1. Bug Report

- Retour utilisateurs : Depuis peu, les employés et la direction de WoodyToys se plaignent de ne plus pouvoir consulter Internet.  Vous savez qu'un consultant extérieur est venu travailler sur le serveur DHCP récemment, et soupçonnez donc que le problème vient de là.  Pourrez-vous trouver l'erreur sans consulter la config DHCP ?  

- Le bug est reproductible en utilisant la simulation GNS3 fournie.  Pour cela : 
    - Démarrer le logiciel GNS3 la VM fournie, en s'assurant que cette dernière dispose d'une connectivité Internet. 
    - Démarrer les deux postes clients et les deux serveurs.  
    - Sur le serveur DHCP : lancer la commande "dhcpd -d" dans le répertoire /etc/dhcp/. 
    - Sur le résolveur DNS : lancer la commande "named -g" dans le répertoire /etc/bind/.  

- Pour mettre en évidence le bug, ouvrir une console sur le poste "direction" et simuler une navigation Web via un "ping www.google.com" : Le ping échoue.   

## 2. Collecte des symptômes

Pour trouver d'ou vient le problème, je refait l'action qui pose probleme et suivre la requete jusque a trouver l'erreur.

### test de connectivité avec un site

Pour coùùencer je fais un ping vers comme dans l'exemple www.google.com . voici le resultat optenu :

```BASH
root@direction:/# ping www.google.com
ping: www.google.com: Temporary failure in name resolution
```

on constate ici que le message indique un probleme dans la resolution du nom de domaine. Pour voir si c'est reelement le probleme j'essaye de ping une ip plutot qu'un nom de domaine.

```BASH
root@direction:/# ping 1.1.1.1
PING 1.1.1.1 (1.1.1.1) 56(84) bytes of data.
64 bytes from 1.1.1.1: icmp_seq=1 ttl=127 time=111 ms
64 bytes from 1.1.1.1: icmp_seq=2 ttl=127 time=45.8 ms
64 bytes from 1.1.1.1: icmp_seq=3 ttl=127 time=43.5 ms
64 bytes from 1.1.1.1: icmp_seq=4 ttl=127 time=40.3 ms
64 bytes from 1.1.1.1: icmp_seq=5 ttl=127 time=39.9 ms
64 bytes from 1.1.1.1: icmp_seq=6 ttl=127 time=45.0 ms
64 bytes from 1.1.1.1: icmp_seq=7 ttl=127 time=49.7 ms
64 bytes from 1.1.1.1: icmp_seq=8 ttl=127 time=42.3 ms
64 bytes from 1.1.1.1: icmp_seq=9 ttl=127 time=42.7 ms
64 bytes from 1.1.1.1: icmp_seq=11 ttl=127 time=46.3 ms
64 bytes from 1.1.1.1: icmp_seq=12 ttl=127 time=37.1 ms
64 bytes from 1.1.1.1: icmp_seq=13 ttl=127 time=47.6 ms
64 bytes from 1.1.1.1: icmp_seq=14 ttl=127 time=42.9 ms
^C
1.1.1.1 ping statistics
14 packets transmitted, 13 received, 7.14286% packet loss, time 13077ms
rtt min/avg/max/mdev = 37.128/48.774/110.999/18.253 ms
```
on constate ici que le ping marche donc le probleme ne vient pas de la connectivité reseau mais plutot de la resolution de nom de domaine.

### test de resolution de nom de domaine
Pour confirmer que le probleme vient de la resolution de nom de domaine je fais un test avec la commande dig pour voir si le nom de domaine est resolu correctement.

```BASH
root@direction:/# dig www.google.com
;; communications error to 192.168.0.1#53: timed out
;; communications error to 192.168.0.1#53: timed out
;; communications error to 192.168.0.1#53: timed out

;; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> www.google.com
;; global options: +cmd
;; no servers could be reached
```

le serveur DNS ne repond pas, donc le probleme vient de la resolution de nom de domaine. Pour voir si le probleme vient du serveur DNS je vais faire avant quel adress ip est le serveur dns.

```BASH
root@direction:/# cat /etc/resolv.conf
search woodytoys.lab
nameserver 192.168.0.1
```

### test de resolution de nom de domaine

```BASH
root@resolver:/# ip a
...
inet 192.168.0.2/24 scope global eth0
...
```

sur la machine du reslover l'ip est 192.168.0.2, donc le probleme vient du serveur DHCP qui a donné une mauvaise adresse ip pour le serveur DNS.

### verification config dhcp 

pour verifier la configuration du serveur DHCP je vais regarder le fichier de configuration du serveur DHCP.

```BASH
root@dhcp:/# cat /etc/dhcp/dhcpd.conf
...
option domain-name-servers 192.168.0.1
...

```

le probleme vient de la configuration du serveur DHCP qui a donné une mauvaise adresse ip pour le serveur DNS. Il faut donc corriger cette configuration pour que le serveur DHCP donne la bonne adresse ip pour le serveur DNS.



## 3. synthèse de l'analyse 

les ping des machines sur le reseau montre que le probleme vient de la resolution de nom de domaine. après verification de la configuration du serveur DHCP on constate que l'adresse ip du serveur DNS est incorrecte. Il faut donc corriger cette configuration pour que le serveur DHCP donne la bonne adresse ip pour le serveur DNS.


## 4. Proposition de solution 


Pour faire disparaitre le probleme il sufit de modifier l'ip du server dns dans le fichier de configuration du serveur DHCP. Pour cela il faut modifier le fichier /etc/dhcp/dhcpd.conf et remplacer l'adresse ip du serveur DNS par la bonne adresse ip. 

Après avoir modifié le fichier de configuration du serveur DHCP, il faut redémarrer le serveur DHCP pour que les modifications soient prises en compte. 

Et après quand on fait un ping sur les machines du reseau on constate que le probleme est resolu et que la resolution de nom de domaine fonctionne correctement.
```
root@direction:/# ping www.google.com
PING www.google.com (142.251.39.132) 56(84) bytes of data.
64 bytes from 142.251.39.132: icmp_seq=1 ttl=127 time=18.3 ms
64 bytes from 142.251.39.132: icmp_seq=2 ttl=127 time=28.4 ms
^C
--- www.google.com ping statistics ---
3 packets transmitted, 2 received, 33.3333% packet loss, time 2001ms
rtt min/avg/max/mdev = 18.287/23.332/28.377/5.045 ms

``` 
ici on peut voir que les ping fonctionnent correctement.