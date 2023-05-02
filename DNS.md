# DNS:
DNS ou Domain Name System é um sistema responsável por converter nomes de domínio em endereços de IP.

# Instalando o DNS.
Para instalar o DNS basta instalar o bind9:
`sudo apt-get install bind9 bind9utils bind9utils`
- **bind9**: responsável por baixar os pacotes responsáveis para rodar o serviço de Dns Bind9.
- **bind9-utils**: responsável por baixar utilitários para o bind9.
- **bind9-docs**: responável pelos arquivos de documentação do bind9.

> *Você pode acessar o arquivo de log com o comando* `journalctl -u named.service`

Copie o arquivo db.local para db.seunome.com
`sudo cp db.local db.seunome.com`

Faça as seguintes modificações no arquivo.

```
@               IN      NS      jonatas.com.
                IN      A       10.0.0.113
servidor        IN      A       10.0.0.113
www             IN      A       10.0.0.113

```
mude o 10.0.0.113 para seu ip.
agora salve e reinicie e verifique o status.

![image](https://user-images.githubusercontent.com/37309421/235776792-7546bc13-4550-4aa5-abfe-438531a6b080.png)

Depois de instalado modificar o arquivo /etc/bind/named.conf.local e criar a zona DNS.
`nano /etc/bind/named.conf.local`
> **named.conf.local**: É um arquivo de configuração sobre as zonas de DNS do BIND9.
deixe com essa configuração:

```
zone "seunome.com" {
  type master;
  file "/etc/bind/db.seunome.com";
};
```

![image](https://user-images.githubusercontent.com/37309421/235780911-b7956c99-b42d-4eca-b5e0-0aead2188620.png)

> Para adicionar a zona reversa, vamos primeiro copiar *db.127* com *db.seu_ip_reverso.in-addr.arpa*
`cp db.127 db.0.0.10.in-addr.arpa`

![image](https://user-images.githubusercontent.com/37309421/232323830-f86c7ca5-7849-4aa0-bac6-bb4ee51e68e9.png)

Agora modifique esse arquivo /etc/bind/named.conf.options:
`sudo nano /etc/bind/named.conf.options`

> **named.conf.options**: É um arquivo de configurações gerais para o servidor BIND9.

descomente esse trecho:
forwarders {
1.1.1.1;
};

![image](https://user-images.githubusercontent.com/37309421/231898898-f11e483d-17b3-4a75-9d04-f05f4aaee67f.png)




```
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
```

Em servidor e www coloque o ip da sua máquina e substitua seunome.com pelo nome do arquivo que você criou.

Vamos configurar o DNS reverso.
`sudo nano /etc/bind/db.0.168.192.in-addr.arpa`

então, edite e escreva o texto a seguir.
```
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
```

substitua 106 pelo final do ip da sua máquina e dominio.com pelo nome do seu arquivo que criou.

### Finalizando...

Editar o arquivo /etc/resolv.conf:
`sudo nano /etc/resolv.conf`

Em name server colocar o ip da sua máquina.
Adicione:
`192.168.0.106 www.seunome.com`

substiua 192.168.0.106 pelo ip da sua máquina e www.seunome.com pelo nome do seu arquivo.

![image](https://user-images.githubusercontent.com/37309421/232323178-d6d3f8f6-00df-4e5c-acfa-b7078211136c.png)

o arquivo deve ficar assim.

Reinicie o serviço:
sudo /etc/init.d/named restart

Verifique o status:
![image](https://user-images.githubusercontent.com/37309421/232324059-f8400120-13ea-4344-ae39-436c6784d1a1.png)




