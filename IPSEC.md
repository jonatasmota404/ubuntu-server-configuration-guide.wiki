# IPSEC

IPSec ou Internet Protocol Security é um protocolo de segurança utilizado para garantir a integridade, autenticidade e confidencialidade dos dados transmitidos pela internet. 

## Instalando

Para instalar basta rodar o comando `apt-get install strongswan` no terminal.

## Configurando

Primeiramente vamos editar o arquivo `nano /etc/ipsec.conf`

![image](https://user-images.githubusercontent.com/37309421/236043273-aae9dc5b-45de-488c-a734-756968cff6e6.png)

Continuando as configuarções:
- descomente os parâmetros de configurações do setup. 

![image](https://user-images.githubusercontent.com/37309421/236043633-9282f9d8-c053-44b3-b077-d91165f734f8.png)

- adicione as configurações de vpn.
```
conn vpnteste
        authby=secret
        auto=start
        keyexchange=ikev2
        left=192.168.2.83
        right=192.168.2.82
        type=transport
        esp=aes256-sha2_256!
```

![image](https://user-images.githubusercontent.com/37309421/236046145-2dc66375-e92e-4aab-b83f-7a7e39c25f22.png)

> Não esqueça de olhar a documentação oficial pois há várias maneiras de configurar [IPSec docs](https://wiki.strongswan.org/projects/strongswan/wiki/UserDocumentation).

Alguns parâmtros importantes:

- **left=** recebe o Ip de origem
- **right=** recebe o Ip de destino

Vamos configurar o arquivo `nano /etc/ipsec.secrets` escreva `192.168.2.83 192.168.2.82 : PSK "teste"` no arquivo.
Esse comando envia uma chave pré-compartilha como forma de autenticação, então substitua "teste" por sua senha.

![image](https://user-images.githubusercontent.com/37309421/236047708-0abf1687-c2aa-4c3b-a482-9386ed22d7f7.png)

> Salve e reinicie o serviço `/etc/init.d/ipsec restart`
> Verifique o status `/etc/init.d/ipsec status`

![image](https://user-images.githubusercontent.com/37309421/236049135-2a993ae5-62e0-43ef-80ff-8ad12b1c9a60.png)

> Outro comando para verificar o status `watch ipsec statusall`

![image](https://user-images.githubusercontent.com/37309421/236049402-87e8411d-a6f0-45d3-8afc-e443658d6073.png)

Agora refaça a configuração com sua máquina para testar.
> Lembrando que a senha tem que ser a mesma no arquivo `/etc/ipsec.secrets`

# Testando

Vou utilizar o [Wireshark](https://www.wireshark.org/download.html) para testar.

Primeiro vamos dar um ping para testar nosso destino.

![image](https://user-images.githubusercontent.com/37309421/236051223-b423f630-8a1b-4796-943b-0d81b3b4958f.png)

Procure os pacotes no Wireshark

![image](https://user-images.githubusercontent.com/37309421/236051772-a7a9432c-6944-45d3-b81a-b23cccb7a2c3.png)

O pacote está encapsulado e protegido.










