# FTP

O FTP ou (File Transfer Protocol) é um protocolo de transferência de arquivos.

Para este guia utilizaremos o pacote `proftpd`.

## Instalação

Para instalar basta rodar o comando abaixo no terminal.
`sudo apt install proftpd`

## Configurando

Primeiramente vamos abrir o arquivo `nano /etc/proftpd/proftpd.conf` que contém as configurações que iremos fazer.

![image](https://user-images.githubusercontent.com/37309421/235926924-2f9fe43c-581d-4b3b-9f63-c509f5e17ae0.png)

Agora troque o nome em ServerName "Debian" para seu nome.

Faremos mais configurações:
- Coloque **ShowSymLinks** para off, pois não queremos os links do sistema aparecendo para os usuários.

![image](https://user-images.githubusercontent.com/37309421/235927802-88e4270f-915d-4a49-9407-2c0658b81ad2.png)

-  Vamos descomentar agora o ** DefaultRoot~ ** e alterar o diretório padrão que o usuário iniciará. Então vamos colocá-lo na pasta de seu usuário.

- Vamos descomentar também o **RequireValidShell off** pois nesse caso queremos permitir que qualquer usuário faça login.

![image](https://user-images.githubusercontent.com/37309421/235929123-faa75b28-b8e7-4049-8b4b-ef69dbe38209.png)

- Por fim, no fim do arquivo vamos colocar o seguinte comando, com isso limitaremos a taxa de transferência entre 30 e 100 kbps e por segurança, desabilitaremos o login dos usuários como root.
```
TransferRate RETR 30:100
RootLogin Off 
```

> Salve o arquivo e reinicie o serviço /etc/init.d/proftpd restart. Verifique o status também /etc/init.d/proftpd status.

## Configurações para testar o serviço

- Vamos criar o usuário que configuramos no arquivo proftpd.conf com o comando ` adduser usuarioftp` isso exigirá a configuração de uma senha.
> Não esqueça da senha 

- Vamos modificar o arquivo `nano /etc/passwd`
- Vamos modificar a pasta do usuario para `/home/usuarioftp/ftp` e a pasta do shell para `/usr/sbin/nologin`. Por isso descomentamos o **RequireValidShell off**
> Muito cuidado na edição desse arquivo.

![image](https://user-images.githubusercontent.com/37309421/235938933-8c6ed16a-af22-4544-88a4-a42a59293b56.png)

- Não esqueça de criar a pasta ftp para o usuário `mkdir /home/usuarioftp/ftp`

> Salve o arquivo e reinicie o serviço /etc/init.d/proftpd restart. Verifique o status também /etc/init.d/proftpd status.

- Por fim, vamos mudar as permissões de usuário.
> Importante que esteja na pasta do usuário
```
chown usuarioftp:usuarioftp ftp
chmod 770 ftp
```
> Salve o arquivo e reinicie o serviço /etc/init.d/proftpd restart. Verifique o status também /etc/init.d/proftpd status.

# Vamos testar.

Você pode utilizar algum software como o [FileZilla](https://filezilla-project.org/) 

Para este guia eu utilizarei o gerenciador de arquivos do Ubuntu 22.04 

Digite `ftp://ip_do_servidor`.
![image](https://user-images.githubusercontent.com/37309421/235941158-5bb0ac02-90de-434b-8e7e-23732fa0b8aa.png)

Será solicitado usuário e senha.
![image](https://user-images.githubusercontent.com/37309421/235941330-4c5da39f-c69f-4c14-982c-992ba9a333fb.png)

Pronto, agora você tem acesso a pasta do seu usuário.

![image](https://user-images.githubusercontent.com/37309421/235941973-64333f5c-d869-4566-a8ec-5dd3bc447790.png)

Vamos ver se esse arquivo está no nosso servidor.

![image](https://user-images.githubusercontent.com/37309421/235942141-8873e597-86da-4d5c-b4e1-a59d5bdf9485.png)

Como podemos ver, deu tudo certo. O arquivo enviado via ftp está presente na pasta configurada.



 





