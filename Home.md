Bem vindo ao guia de configuração do Ubuntu server!

OBS: Ao final de cada modificação/instalação de serviço reinicie o serviço

O primeiro passo é a instalação da ISO:
- https://ubuntu.com/download/server

Comece escolhendo a linguagem
[foto]

Escolha a versão minificada
[foto]

Escreva as definições de perfil
[foto]

Instale o SSH
[foto]

Aguarde a finalização
[foto]

Rode os comandos
- sudo su
e depois dê update no sistema
- apt update

instale alguns pacotes que serão uteis mais tarde
- apt install nano inetutils-ping net-tools
caso não tenha instalado o open-ssh rode o comando adicionando openssh-server ao final

Agora por motivos de segurança, altere a porta padrão do ssh
- nano /etc/ssh/sshd_config
descomente #Port 22 apagando o #
vou colocar Port 222 depois salve com ctrl o
Não esqueça de reiniciar o serviço
- /etc/init.d/ssh restart

Acesse de forma remota utilizando o putty no Windows
Caso esteja usando Linux rode o comando 
- ssh nomedousuario@ip -p PORTA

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










