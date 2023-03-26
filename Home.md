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








