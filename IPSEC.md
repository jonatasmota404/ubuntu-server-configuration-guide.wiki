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
conn myvpn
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

![image](https://user-images.githubusercontent.com/37309421/236047708-0abf1687-c2aa-4c3b-a482-9386ed22d7f7.png)




