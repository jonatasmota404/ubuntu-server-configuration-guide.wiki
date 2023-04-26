# Bem vindo ao guia de configuração do Ubuntu server!

Este guia foi proposto pelo doscente [Paulo Henrique Sousa Barbosa](https://github.com/agenteph) como projeto da disciplina de Redes de computadores 2 do curso de ciência da computação do [IFMA](https://imperatriz.ifma.edu.br/) campus Imperatriz-MA.
O primeiro passo é a instalação da ISO do [Ubuntu Server](https://ubuntu.com/download/server).

Este guia será feito utilizando uma máquina virtual no [VirtualBox](https://www.virtualbox.org/wiki/Downloads).
Após a instalação do VirtualBox, configure uma máquina virtual com a ISO baixada anteriormente e vamos começar a instalação.

**OBS: Ao final de cada modificação/instalação de serviço reinicie o serviço**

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

------------------------------
Instalação do apache2

Primeiro rode o comando abaixo:
- sudo apt install apache2 apache2-doc
[foto]

Agora com o apache instalado, vamos configurá-lo para multiplos sites.
Primeiro crie um diretório com seu nome:
- mkdir -p /var/www/seunome.com/public_html
![image](https://user-images.githubusercontent.com/37309421/229899048-dd316e4d-8f4b-4c7a-9872-de3500a83cea.png)

crie um site secundário
- mkdir -p /var/www/seunome2.com/public_html

agora defina as permissões da pasta:
- chmod -R 755 /var/www
![image](https://user-images.githubusercontent.com/37309421/229899506-2878ab4d-b5ff-4731-9a67-7ef0a029af73.png)

vamos colocar alguma coisa nessas pastas criadas
- nano /var/www/seunome.com/public_html/index.html
não esqueça de salvar o arquivo.
![image](https://user-images.githubusercontent.com/37309421/229901022-8e23a315-bf67-431e-b31c-47e05e3412c1.png)
você pode escrever qualquer coisa.

- repita este processo para o segundo site.

Terminando essa parte, faça uma cópia dos arquivos de configuração padrão.
- cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/seunome.com.conf
- cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/seunome2.com.conf

![image](https://user-images.githubusercontent.com/37309421/229909847-4f31ac6c-db15-4c32-bd16-17e78bf96e02.png)

Vamos editar esses arquivos
- nano /etc/apache2/sites-available/seunome.com.conf
Obs: Repita para o outro site
coloque essas configurações:

<VirtualHost *:80>
ServerAdmin admin@example.com
ServerName seunome.com
ServerAlias www.seunome.com
DocumentRoot /var/www/seunome.com/public_html
ErrorLog ${APACHE_LOG_DIR}/error.log
CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

![image](https://user-images.githubusercontent.com/37309421/229911207-a8b7c78a-64d0-4e2b-89d1-2dadb091790e.png)

Por fim, vamos ativar nosso arquivo de configurações:

desabilite o arquivo padrão:
- a2dissite 000-default.conf
habilite os arquivos criados:
- a2ensite seunome.com.conf
- a2ensite seunome2.com.conf

Agora pra finalizar reinicie o apache:
- systemctl restart apache2

OBS: depois de cada comando para habilitar ou desabilitar rode systemctl reload apache2

![image](https://user-images.githubusercontent.com/37309421/229913475-3a6d4e7e-03dc-4951-925e-3e788999eb33.png)


Você pode intalar o PHP e o MySql:

use o comando:
- sudo apt-get install php

![image](https://user-images.githubusercontent.com/37309421/231581654-a821c1d6-2b7d-4dde-9c08-cc7a779a9094.png)

Reinicie o serviço apache2:
- /etc/init.d/apache2 restart

Teste criando uma página com phpinfo.
você pode criar um arquivo verifica.php
- nano /var/www/seunome.com/public_html/verifica.php
<?php
phpinfo();

instalando o mysql:
![image](https://user-images.githubusercontent.com/37309421/231592394-b1c5e2c7-ec9f-45c0-9c0a-86e33f5e1f5a.png)

use o comando mysql_secure_installation para verificar a
segurança da instalação (opcional).

baixe o phpmyadmin para gerenciar o banco de dados que foi instalado.
- # sudo apt install phpmyadmin
![image](https://user-images.githubusercontent.com/37309421/231597884-864fbc96-94b1-4534-952e-f2f15a8dc22c.png)










