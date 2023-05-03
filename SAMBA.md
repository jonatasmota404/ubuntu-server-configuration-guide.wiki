# SAMBA

O SAMBA também é um serviço de compartilhamento de arquivos em rede entre computadores e impressoras.

## Instalando

Para instalar basta rodar o comando `apt install samba samba-common` no terminal para baixar os binários e os arquivos de configuração respectivamente. 

## Configurando

Primeiramente vamos copiar o arquivo smb.conf e fazer um backup `cp /etc/samba/smb.conf /etc/samba/smb.conf.bkp`

![image](https://user-images.githubusercontent.com/37309421/235947941-38bdfd87-55e5-4d59-b503-06f368e9b483.png)

Substitua o conteúdo do arquivo `smb.conf` para:
`nano smb.conf`

```
[global]
netbios name = usuarioftp
workgroup = usuarioftp
server string = Servidor de testes
security = user

[public]
path = /home/samba
guest ok = yes
browseable = yes
writeable = yes
printable = no
create mask = 0777
force create mode = 0777

[printers]
comment = Compartilhamento de impressoras
print ok = yes
guest ok = yes
path = /var/spool/samba

[jonatas]
Comment = Diretorio para teste
path = /etc/samba/jonatas
valid users = usuarioftp
create mask = 0777
force create mode = 0777
read only = no
```

- global: são as configurações globais do samba.
- homes: configurações que afetam a pasta home dos usuários.
- printers: configurações de impressoras na rede.
- jonatas: substitua pelo seu nome, são configurações personalizadas

![image](https://user-images.githubusercontent.com/37309421/235951152-18831215-2de0-4e55-9617-a81ee046b38b.png)

> Salve o arquivo, reinicie o serviço e verifique o status com os comando `/etc/init.d/smbd restart` e `/etc/init.d/smbd status` respectivamente.

Criaremos agora a pasta jonatas que foi configurada em smb.conf
`mkdir /etc/samba/jonatas`
> não esqueça de substituir jonatas por seu nome ou um nome qualquer que deseja.

Vamos alterar agora as permissões do usuário.
```
chown usuarioftp:usuarioftp jonatas
chmod 777 jonatas
```
> *esteja no diretório /etc/samba*

> Se atente ao usuario criado no passo anterior do FTP e também na configuração do smb.conf. Substitua pelo seu, o mesmo com a pasta criada, no meu caso é jonatas.

Repita o processo para a pasta pública, olhe na configuração do arquivo smb.conf

![image](https://user-images.githubusercontent.com/37309421/235956239-6c885792-6e18-4aee-890c-1fd58a95095b.png)

Finalizando a configuração, vamos adicionar o usuário criado no passo anterior do FTP aos usuários samba `smbpasswd -a usuarioftp` isso exigirá senha, não esqueça.

> Reinicie o serviço e verifique o status com os comando `/etc/init.d/smbd restart` e `/etc/init.d/smbd status` respectivamente.

## Testando

Com tudo configurado, utilizarei o gerenciador de arquivos do Ubuntu 22.04 para testar.

Com o comando `smb://ip_do_servidor` você verá os arquivos disponiveis para você.

![image](https://user-images.githubusercontent.com/37309421/235958993-900c7ffc-ce4b-4b76-9382-0f4d302d1530.png)

Para acessar as pastas será exigido usuario e senha que você criou anteriormente.

![image](https://user-images.githubusercontent.com/37309421/235959661-4d4d8bad-6672-48c9-98e7-41a88dc9bb6a.png)

O arquivo encontra-se no servidor na pasta publica.

![image](https://user-images.githubusercontent.com/37309421/235959777-1908f044-56ba-4863-9fe6-68d249f10690.png)

Deu certo também na pasta jonatas.

![image](https://user-images.githubusercontent.com/37309421/235960054-78181272-ddf1-4f27-91ee-62344725165b.png)

> Se tudo tiver sido configurado corretamente você deve ter tido um resultado parecido.




