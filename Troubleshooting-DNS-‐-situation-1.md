# Troubleshooting DNS

- Auteur(s) :  N. Gosiau
- Date : 27 novembre 2026
- Usage des IAG : Correction de l'orthographe et aide niveau grammaire


## 1. Bug Report

Situation : le directeur se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise

Ce bug peut être reproduit en suivant ces étapes :
1. Démarrer la simulation et les services (`named` sur les serveurs DNS, `dhcpd` sur le serveur DHCP et `named` sur le serveur SOA).
2. Sur le poste « direction », ouvrir une console et simuler une navigation Web en exécutant `ping www.google.com`.
3. Le problème apparaît : le ping échoue.

Voici une capture d'écran de l'infrastructure réseau de l'entreprise :

![image](./img/dns/infra.png)
 
## 2. Collecte des symptômes

Je vais commencer par envoyer un ping vers un site Web afin de déterminer si le problème vient de la résolution de noms de domaine ou de la connectivité réseau. Voici le résultat obtenu :

```BASH
root@direction:/# ping google.com
ping: google.com: Temporary failure in name resolution
```

La connectivité réseau semble fonctionner, mais le problème vient de la résolution de noms de domaine. Pour le confirmer, je vais envoyer un ping vers une adresse IP publique.

```BASH
root@direction:/# ping 1.1.1.1
PING 1.1.1.1 (1.1.1.1) 56(84) bytes of data.
64 bytes from 1.1.1.1: icmp_seq=1 ttl=127 time=17.3 ms
64 bytes from 1.1.1.1: icmp_seq=2 ttl=127 time=14.6 ms
^C
--- 1.1.1.1 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 14.638/15.977/17.316/1.339 ms
```

Le ping vers l'adresse IP publique fonctionne. Le problème semble donc lié à la résolution de noms de domaine. Pour le confirmer, je vais tester la résolution avec la commande `dig`.

```BASH
root@direction:/# dig google.com

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> google.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: REFUSED, id: 60064
;; flags: qr rd; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: ce3c0665dfb2159b010000006b071f4872807c1343e1ba46 (good)
; EDE: 18 (Prohibited)
;; QUESTION SECTION:
;google.com.			IN	A

;; Query time: 0 msec
;; SERVER: 192.168.0.2#53(192.168.0.2) (UDP)
;; WHEN: Wed Nov 25 17:47:52 UTC 2026
;; MSG SIZE  rcvd: 73
```
On voit que la requête a été refusée par le serveur DNS. Avant d'inspecter les fichiers de configuration, je vais vérifier si le serveur DNS écoute bien sur le port 53 à l'aide de la commande `netstat`.

```BASH
root@resolver:/# netstat -nltpu 
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      566/named           
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      566/named           
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      566/named           
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      566/named           
tcp        0      0 192.168.0.2:53          0.0.0.0:*               LISTEN      566/named           
tcp        0      0 192.168.0.2:53          0.0.0.0:*               LISTEN      566/named           
tcp6       0      0 ::1:953                 :::*                    LISTEN      566/named           
tcp6       0      0 ::1:953                 :::*                    LISTEN      566/named           
udp        0      0 192.168.0.2:53          0.0.0.0:*                           566/named           
udp        0      0 192.168.0.2:53          0.0.0.0:*                           566/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           566/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           566/named 
```

On constate que le serveur DNS écoute bien sur le port 53. Je vais maintenant observer le trafic avec Wireshark pendant un ping vers `google.com`. Voici la capture :

![image](./img/dns/tracewireshark.png)

On voit que le serveur DNS répond avec le code `REFUSED` : il refuse donc la requête. Cela indique un problème dans le traitement des requêtes DNS.

À partir de ces indices, je vais examiner les fichiers de configuration du serveur DNS. Je commence par le fichier `/etc/bind/named.conf`.


## 3. Identification et description du problème 

Voici la configuration du serveur DNS dans le fichier `/etc/bind/named.conf` :

```BASH
root@resolver:/# cat /etc/bind/named.conf
options {
	directory "/var/cache/bind";
	allow-recursion {
			192.168.1.0/24;
			127.0.0.1/32;
	};
	// Configure the IPs to listen on here.
	listen-on { any; };
	listen-on-v6 { none; };
	pid-file "/var/run/named/named.pid";
	allow-transfer { none; };
	dnssec-validation no;
};

zone "." IN {
    type hint;
    file "/usr/share/dns/root.hints";
};

zone "woodytoys.lab" IN {
	type forward;
	forwarders{192.168.0.3;};
};

zone "0.168.192.in-addr.arpa" IN {
        type forward;
        forwarders{192.168.0.3;};
};
```

Avec toutes les informations recueillies, on peut constater que le problème vient de la configuration du serveur DNS. Dans les options, `allow-recursion` n'inclut pas le réseau du poste « direction » : la plage `192.168.1.0/24` ne correspond pas au réseau de l'entreprise.

Cela explique le message `REFUSED` obtenu lors de la requête DNS : l'adresse IP du client ne fait pas partie des réseaux autorisés à effectuer des requêtes récursives.

Il faut donc modifier cette configuration pour que le serveur DNS autorise les requêtes récursives provenant du réseau de l'entreprise.



## 4. Proposition de solution 

Il faut modifier le fichier `/etc/bind/named.conf` pour que l'option `allow-recursion` autorise le réseau de l'entreprise. Il faut donc remplacer :

```BASH
allow-recursion {
			192.168.1.0/24;
			127.0.0.1/32;
	};
```
par :

```BASH
allow-recursion {
         192.168.0.0/24;
         127.0.0.1/32;
   };
```

Après avoir modifié le fichier et redémarré le service `named`, voici le résultat d'un ping vers `google.com` :

```BASH
root@direction:/# ping google.com
PING google.com (142.251.39.142) 56(84) bytes of data.
64 bytes from 142.251.39.142: icmp_seq=1 ttl=127 time=23.3 ms
64 bytes from 142.251.39.142: icmp_seq=2 ttl=127 time=23.3 ms
64 bytes from 142.251.39.142: icmp_seq=3 ttl=127 time=22.1 ms
64 bytes from 142.251.39.142: icmp_seq=4 ttl=127 time=22.1 ms
^C
--- google.com ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3003ms
rtt min/avg/max/mdev = 22.142/22.725/23.323/0.582 ms
```

