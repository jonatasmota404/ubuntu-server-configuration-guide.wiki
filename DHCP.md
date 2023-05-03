# DHCP
O DHCP ou Dynamic Host Configuration Protocol é um protocolo de rede responsável por atribuir dinâmicamente os endereços de IP aos dispositivos conectados na rede.

## Instalando

Para instalar basta rodar o comando `apt install isc-dhcp-server` no terminal.

## Configurando
Primeiramente vamos abrir o arquivo `nano /etc/default/isc-dhcp-server` e descomentar `DHCPDv4_CONF=/etc/dhcp/dhcpd.conf`, para apontar onde está nosso arquivo de configuração.

![image](https://user-images.githubusercontent.com/37309421/235997796-b9ce83bd-052f-45a5-9c32-9a941e3a8256.png)
> *salve o arquivo*

Agora vamos definir nossa interface de rede. Para isso utilize o comando `ifconfig` no terminal.

![image](https://user-images.githubusercontent.com/37309421/235998599-5e36bcbf-7434-4248-bd55-8e5a62d4aa08.png)

neste exemplo minha interface é **enp0s3**

abra novamente o arquivo `nano /etc/default/isc-dhcp-server`

![image](https://user-images.githubusercontent.com/37309421/235999209-d9a0e49b-d14b-4ad2-894c-f62fa8520aa4.png)

e defina a interface.
> *salve o arquivo novamente*

Agora vamos para o arquivo de configuração que foi definido anteriormente.
`nano /etc/dhcp/dhcpd.conf`

Vamos começar algumas configurações:
- Primeiramente subistitua **domain-name** pelo nome de domínio que você configurou anteriormente (ex. jonatas.com).
- Segundo, em **domain-name-servers** coloque o servidor que você configurou na etapa de DNS e o forward (ex. 1.1.1.1).
- Terceiro, vamos modificar o tempo que o dispositivo fica com um ip antes de ser renovado. Substitua o valor em **default lease time** por 86400 pra permanecer 24 horas.
- Substitua o valor em **max lease time** por 172800 para o cliente poder manter o ip por no máximo 48 horas.
- Por fim adicione `ignore client-updates;` para ignorar os pedidos de atualização de ip do cliente.
> salve o arquivo.

![image](https://user-images.githubusercontent.com/37309421/236003067-f22f2317-cf00-40ae-8a5a-fba8d5620c29.png)

> *Sua configuração deve ficar assim*

Defina um IP fixo caso queira.
```
host meupcfixo {
  hardware ethernet 08:00:27:54:3d:fd;
  fixed-address 192.168.2.83;
}
```

Agora coloque as seguintes configurações:
```
subnet 192.168.2.0 netmask 255.255.255.0 {
  range 192.168.2.2 192.168.2.254;
  option domain-name-servers 192.168.2.83;
  option domain-name "jonatas.com";
  option routers 192.168.2.1;
  option broadcast-address 192.168.2.255;
  default-lease-time 600;
  max-lease-time 7200;
}
```

![image](https://user-images.githubusercontent.com/37309421/236011058-28b8dec1-6e4f-46d5-9c38-71e848d7f22e.png)

> essas configurações vão depender da sua rede, então verifique o servidor de DNS o nome do domínio e também verifique as informações com `ifconfig`.

![image](https://user-images.githubusercontent.com/37309421/236011333-21622f03-1a3e-4369-b68f-28d7f5935e29.png)

>Tabela com os resumo das configurações

Agora reinicie o serviço e verifique o status com os comandos `/etc/init.d/isc-dhcp-server restart` e `/etc/init.d/isc-dhcp-server status`.

> Caso dê algum erro olhe o log em journalctl -u isc-dhcp-server .

![image](https://user-images.githubusercontent.com/37309421/236013487-5ad5d42d-d999-42c2-b87e-5690028022a3.png)

















