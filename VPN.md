# VPN 

VPN é a sigla para Virtual Private Network, ou Rede Virtual Privada em português. É uma tecnologia que permite criar uma conexão segura e criptografada entre dispositivos em diferentes localizações geográficas através da internet.

## Instalando 

Para instalar basta rodar o comando `wget https://git.io/vpn -O openvpn-install.sh && bash openvpn-install.sh` no terminal.

A instalação pedirá que você responda algumas perguntas.

![image](https://user-images.githubusercontent.com/37309421/236091225-03517b44-a343-4350-95ab-d176d7eb1027.png)

responda-as.

## Configurando

Após a instalação será criado o cliente na pasta `/root`

![image](https://user-images.githubusercontent.com/37309421/236091559-e76c1cf1-d1c6-40b5-b1cd-1e43df23d775.png)

Mande esse arquivo para seu cliente.

configure a vpn no seu sistema operacional, no meu caso é o Ubuntu 22.04

![image](https://user-images.githubusercontent.com/37309421/236092449-f32ba925-f124-4411-9ac1-ea573c4a0463.png)

Importe o arquivo 

![image](https://user-images.githubusercontent.com/37309421/236092604-3a4ded6f-9a16-4f96-944f-cf3225b6956f.png)

Ative a vpn
![image](https://user-images.githubusercontent.com/37309421/236092815-9e7c70a0-2ab2-4309-b685-b55e449cd68c.png)

## Testando

utilize o `ifconfig` no servidor

![image](https://user-images.githubusercontent.com/37309421/236093319-0e5d9e47-3970-4842-b6e2-7448dca1d287.png)

agora no cliente

![image](https://user-images.githubusercontent.com/37309421/236093975-8e520471-292a-4ec2-a375-caaa5ddb9e33.png)

podemos observar que foi criado o tunel entre cliente e servidor.

#### Finalizando

Com isso está tudo configurado certinho e você possui uma VPN configurada.
> Não esqueça de verificar a documentação oficial no github (https://github.com/Nyr/openvpn-install)

### Agradecimentos
 Muito obrigado ao discente [Paulo Henrique Sousa Barbosa](https://github.com/agenteph) pelo desafio de montar este guia, foi uma experiência muito enriquecedora. 




