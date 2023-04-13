Para instalar o DNS basta instalar o bind9:
- sudo apt-get install bind9 bind9utils bind9utils 
Depois de instalado modificar o arquivo /etc/bind/named.conf.local
- nano /etc/bind/named.conf.local 
você vai encontrar algo parecido com isso:
![image](https://user-images.githubusercontent.com/37309421/231898021-d0e78c1a-203d-4e2c-9acc-16f14d8834dc.png)
deixe com essas configurações:
zone "seunome.com" {
type master;
file "/etc/bind/db.seunome.com";
};

zone "0.168.192.in-addr.arpa" {
type master;
file "/etc/bind/db.0.168.192.in-addr.arpa";
};
![image](https://user-images.githubusercontent.com/37309421/231898316-df6b7520-68e0-4d16-a161-e15312be13ba.png)

Agora modifique esse arquivo /etc/bind/named.conf.options:
- sudo nano /etc/bind/named.conf.options

descomente esse trecho:
forwarders {
1.1.1.1;
};

![image](https://user-images.githubusercontent.com/37309421/231898898-f11e483d-17b3-4a75-9d04-f05f4aaee67f.png)


