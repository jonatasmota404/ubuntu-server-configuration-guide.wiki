# Bem vindo ao guia de configuração do Ubuntu server!

Este guia foi proposto pelo doscente [Paulo Henrique Sousa Barbosa](https://github.com/agenteph) como projeto da disciplina de Redes de computadores 2 do curso de ciência da computação do [IFMA](https://imperatriz.ifma.edu.br/) campus Imperatriz-MA.
O primeiro passo é a instalação da ISO do [Ubuntu Server](https://ubuntu.com/download/server).

Este guia será feito utilizando uma máquina virtual no [VirtualBox](https://www.virtualbox.org/wiki/Downloads).
Após a instalação do VirtualBox, configure uma máquina virtual com a ISO baixada anteriormente e vamos começar a instalação.

> ⚠️  **OBS: Ao final de cada modificação/instalação de serviço reinicie o serviço**

## Comece escolhendo o idioma.
![Captura de tela de 2023-03-26 13-28-47](https://user-images.githubusercontent.com/37309421/234690712-f2dd4d7c-2383-4c30-a101-f1cf8fc6d033.png)


Este guia utilizará o português.

## Escolha a versão minificada.
![Captura de tela de 2023-03-26 13-34-11](https://user-images.githubusercontent.com/37309421/234691756-339b3b10-d0de-4bd4-8102-d5f307c84596.png)

Será utilizado a versão minificada neste guia, pois instalaremos a maior parte dos serviços manualmente para fins didáticos.

## Escreva as definições de perfil
![Captura de tela de 2023-03-26 13-39-52](https://user-images.githubusercontent.com/37309421/234692198-c14b59b5-d256-4489-9993-bdc812a357cb.png)


Essa parte é com você.

## Instale o SSH
![Captura de tela de 2023-03-26 13-40-27](https://user-images.githubusercontent.com/37309421/234692706-c1092c59-9d69-43a9-84a4-975d52607a14.png)


Utilizaremos bastante o SSH, então é preferível instalá-lo agora.

## Aguarde a finalização
![Captura de tela de 2023-03-26 13-41-25](https://user-images.githubusercontent.com/37309421/234692951-55abd207-101c-4a87-8921-8e4dda86a437.png)

Após finalizado, faça o login.
![image](https://user-images.githubusercontent.com/37309421/234694107-1f407532-5844-4870-bddf-ed577c8a5a31.png)

Rode o comando `sudo su` digite sua senha então utilize o comando `apt update && apt upgrade`.
![image](https://user-images.githubusercontent.com/37309421/234694351-61b23d77-13ad-4a02-a151-c4090d5b9d81.png)

instale alguns pacotes que serão uteis mais tarde
`apt install nano inetutils-ping net-tools`\
- **inetutils-ping**: Ferramenta para teste de conectividade.
- **net-tools**: Conjunto de ferramentas que permitem vizualisação de informações da rede.

caso não tenha instalado o open-ssh rode o comando adicionando openssh-server ao final.

Agora por motivos de segurança, altere a porta padrão do ssh
`nano /etc/ssh/sshd_config`
descomente `#Port 22` apagando o '#'.
vou colocar Port 222 depois salve com ctrl o
![image](https://user-images.githubusercontent.com/37309421/234695107-b08ddc80-bda3-4cce-b3e9-9c3107d4e77f.png)

Não esqueça de reiniciar o serviço com o comando.
`/etc/init.d/ssh restart`

Caso esteja usando Linux rode o comando 
`ssh nomedousuario@ip -p PORTA`
-ip é o ip da sua máquina, você obtém isso utilizando o comando `ifconfig`.
-PORTA é a porta que você configurou no arquivo sshd_config, no nosso caso é 222.

*Caso esteja utilizando Windows, baixe o [putty](https://www.putty.org/) e faça a conexão.*










