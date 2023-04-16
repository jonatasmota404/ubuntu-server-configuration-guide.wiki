Para instalar o DNS basta instalar o bind9:
- sudo apt-get install bind9 bind9utils bind9utils 
Depois de instalado modificar o arquivo /etc/bind/named.conf.local
- nano /etc/bind/named.conf.local 
você vai encontrar algo parecido com isso:





deixe com essas configurações:
zone "seunome.com" {
type master;
file "/etc/bind/db.seunome.com";
};

zone "0.168.192.in-addr.arpa" {
type master;
file "/etc/bind/db.0.168.192.in-addr.arpa";
};
![image](https://user-images.githubusercontent.com/37309421/232323830-f86c7ca5-7849-4aa0-bac6-bb4ee51e68e9.png)


Agora modifique esse arquivo /etc/bind/named.conf.options:
- sudo nano /etc/bind/named.conf.options

descomente esse trecho:
forwarders {
1.1.1.1;
};

![image](https://user-images.githubusercontent.com/37309421/231898898-f11e483d-17b3-4a75-9d04-f05f4aaee67f.png)

Então crie um arquivo db.seunome.com em /etc/bind/
- sudo nano /etc/bind/db.seunome.com

vai abrir um arquivo vazio e então preencha com as informações a seguir
$TTL 86400 ;
@ IN SOA servidor.seunome.com. root.seunome.com.(

1 ; Serial, deve ser mudado toda vez que alterar o arquivo
10800 ; Atualiza depois de 3h
3600 ; Confirma apos 1h
640800 ; expira apos uma semana
86400 ; default_ttl tempo de vida minimo de 1 dia
)
NS servidor.seunome.com.
servidor A 192.168.0.106
www A 192.168.0.106

Em servidor e www coloque o ip da sua máquina e substitua seunome.com pelo nome do arquivo que você criou.

Vamos configurar o DNS reverso.
- sudo nano /etc/bind/db.0.168.192.in-addr.arpa

então, edite e escreva o texto a seguir.
$TTL 86400 ;
@ IN SOA servidor.dominio.com. root.dominio.com. (
  1 ; Serial, deve ser mudado toda vez que alterar o arquivo
  10800 ; Atualiza depois de 3h
  3600 ; Confirma apos 1h
  640800 ; expira apos uma semana
  86400 ; default_ttl tempo de vida minimo de 1 dia
  )
    NS servidor.dominio.com.
106 PTR servidor.dominio.com.
106 PTR www

substitua 106 pelo final do ip da sua máquina e dominio.com pelo nome do seu arquivo que criou.

Finalizando...
Editar o arquivo /etc/resolv.conf:
- sudo nano /etc/resolv.conf
Em name server colocar o ip da sua máquina.
Adicione:
- 192.168.0.106 www.seunome.com

substiua 192.168.0.106 pelo ip da sua máquina e www.seunome.com pelo nome do seu arquivo.

![image](https://user-images.githubusercontent.com/37309421/232323178-d6d3f8f6-00df-4e5c-acfa-b7078211136c.png)

o arquivo deve ficar assim.

Reinicie o serviço:
sudo /etc/init.d/named restart

Verifique o status:
![image](https://user-images.githubusercontent.com/37309421/232324059-f8400120-13ea-4344-ae39-436c6784d1a1.png)




