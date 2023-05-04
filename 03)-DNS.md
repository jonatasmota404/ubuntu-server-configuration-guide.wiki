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
                IN      A       192.168.2.82
servidor        IN      A       192.168.2.82
www             IN      A       192.168.2.82

```
mude o 192.168.2.82 para seu ip.

Reinicie o serviço:
`sudo /etc/init.d/named restart`

Verifique o status:
`sudo /etc/init.d/named status`

![image](https://user-images.githubusercontent.com/37309421/235905396-8d7a30de-9876-44ff-b65f-d4ceda48821c.png)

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
`cp db.127 db.2.168.192.in-addr.arpa`

Vamos editar esse arquivo agora.
`nano /etc/bind/db.2.168.162.in-addr.arpa`

Coloque essas configurações.

```
@       IN      NS      servidor.jonatas.com.
                PTR     servidor.jonatas.com.
82      IN      PTR     servidor.jonatas.com.
82      IN      PTR     www.

```
> Obs: Substitua jonatas pelo seu nome.
> obs2: Substitua 82 pelo final do seu ip.

![image](https://user-images.githubusercontent.com/37309421/235902807-d585c80e-18e2-46bb-a24a-88bab56c076e.png)

Agora basta configurar a zona reversa no arquivo named.conf.local.
Adicione:
```
zone "2.168.192.in-addr.arpa" {
        type master;
        file "/etc/bind/db.2.168.192.in-addr.arpa";
};
```

![image](https://user-images.githubusercontent.com/37309421/235904391-511fdbef-b6b5-49a2-b43e-60bb910a59a9.png)

Reinicie o serviço:
`sudo /etc/init.d/named restart`

Verifique o status:
`sudo /etc/init.d/named status`

Agora modifique esse arquivo /etc/bind/named.conf.options:
`sudo nano /etc/bind/named.conf.options`

> **named.conf.options**: É um arquivo de configurações gerais para o servidor BIND9.

descomente esse trecho:
```
forwarders {
  1.1.1.1;
};
```
![image](https://user-images.githubusercontent.com/37309421/231898898-f11e483d-17b3-4a75-9d04-f05f4aaee67f.png)


## Finalizando...

Editar o arquivo /etc/resolv.conf no seu computador:
`sudo nano /etc/resolv.conf`

Em nameserver colocar o ip do seu servidor.
Adicione:
`nameserver 192.168.2.82`

![image](https://user-images.githubusercontent.com/37309421/235907077-6c9af9e4-a912-4efa-a33d-4cc5728b9f6f.png)

> substiua 192.168.2.82 pelo ip da sua máquina.

Reinicie o serviço:
`sudo /etc/init.d/named restart`

Verifique o status:
`sudo /etc/init.d/named status`

![image](https://user-images.githubusercontent.com/37309421/232324059-f8400120-13ea-4344-ae39-436c6784d1a1.png)

## Vamos testar.

Vamos utilizar primeiro o `nslookup ip_do_servidor_ou_dominio`

![image](https://user-images.githubusercontent.com/37309421/235908227-b1170bf4-d26d-4f77-ae68-b02308a5d396.png)

Vamos olhar no navegador.

![image](https://user-images.githubusercontent.com/37309421/235908474-c0799395-0865-492b-8880-dce2d01d9d47.png)

> Se tudo der certo você verá algo parecido com a imagem acima.








