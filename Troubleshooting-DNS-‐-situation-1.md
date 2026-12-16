# Troubleshooting DNS

- Auteur(s) :  N. Gosiau
- Date : 25 novembre 2026
- Usage des IAG : Correction de l'orthographe et aide niveau grammaire

## Historique des modifications
| Date | Description |
|------|-------------|
| 25/11/2026 | Création du document et creation du rapport|
| 16/12/2026 | Correction du rapport en suivant les recommandations du pair review |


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
On voit que la requête DNS est refusée. Je vais vérifier les journaux, puis l'état du serveur.

Je lance donc `named -g` pour voir les logs en direct, puis je refais le ping depuis « direction » :

```BASH
root@resolver:/# named -g
...
16-Dec-2026 13:30:53.816 running
16-Dec-2026 13:31:12.805 client @0x7c6bf81b07d8 192.168.0.10#51000 (google.com): query (cache) 'google.com/A/IN' denied (allow-query-cache did not match)
16-Dec-2026 13:31:12.806 client @0x7c6bf81b3e38 192.168.0.10#51000 (google.com): query (cache) 'google.com/AAAA/IN' denied (allow-query-cache did not match)
16-Dec-2026 13:31:12.806 client @0x7c6bf81b3e38 192.168.0.10#51000 (google.com): query (cache) 'google.com/A/IN' denied (allow-query-cache did not match)
16-Dec-2026 13:31:12.806 client @0x7c6bf81b07d8 192.168.0.10#51000 (google.com): query (cache) 'google.com/AAAA/IN' denied (allow-query-cache did not match)
16-Dec-2026 13:31:12.807 client @0x7c6bf81b07d8 192.168.0.10#42534 (google.com.woodytoys.lab): query (cache) 'google.com.woodytoys.lab/A/IN' denied (allow-query-cache did not match)
16-Dec-2026 13:31:12.807 client @0x7c6bf81b3e38 192.168.0.10#42534 (google.com.woodytoys.lab): query (cache) 'google.com.woodytoys.lab/AAAA/IN' denied (allow-query-cache did not match)
16-Dec-2026 13:31:12.807 client @0x7c6bf81b3e38 192.168.0.10#42534 (google.com.woodytoys.lab): query (cache) 'google.com.woodytoys.lab/A/IN' denied (allow-query-cache did not match)
16-Dec-2026 13:31:12.808 client @0x7c6bf81b07d8 192.168.0.10#42534 (google.com.woodytoys.lab): query (cache) 'google.com.woodytoys.lab/AAAA/IN' denied (allow-query-cache did not match)
...
```

Le log montre que la requête de `192.168.0.10` est refusée par `allow-query-cache`.

Avant d'inspecter les fichiers de configuration, je vais aussi vérifier si le serveur DNS écoute bien sur le port 53 à l'aide de la commande `netstat`.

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

On voit que le serveur DNS répond avec `REFUSED`, ce qui confirme le refus de la requête DNS.



## 3. Identification et description du problème 

Avant de consulter la configuration, je pense que le réseau du poste « direction » n'est pas autorisé à utiliser le cache DNS. Je vais vérifier cette hypothèse dans le fichier `/etc/bind/named.conf` :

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

Le problème vient de la configuration du serveur DNS. Les logs montrent que le poste `192.168.0.10` est refusé. Dans le fichier, `allow-recursion` autorise `192.168.1.0/24`, mais le poste « direction » est dans le réseau `192.168.0.0/24`.

Le réseau autorisé ne correspond donc pas à celui du poste, ce qui explique le message `REFUSED`.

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

