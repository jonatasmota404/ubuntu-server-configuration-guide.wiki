# SQUID

O squid é principalmente um servidor de proxy com cache. Mas também pode ser usado para bloquear conteúdo da web.

# Instalando

Para instalar o SQUID basta rodar o comando `apt install squid` no terminal.

# Configurando

Primeiramente vamos vazer um backup do arquivo de configurações do squid.
`cp /etc/squid/squid.conf /etc/squid/squid.conf.bkp`

> **Aqui vale observar que a documentação do SQUID é bastante rica, tire um tempo para ler o arquivo e caso tenha alguma dúvida do que algum parâmetro de configuração significa, volte a documentação. Para este guia me atentarei a instalação do serviço**

Agora vamos dar uma olhada no arquivo de configuração.
`nano /etc/squid/squid.conf`

![image](https://user-images.githubusercontent.com/37309421/236025805-693c8a91-10c8-44df-a143-bd76a238a386.png)

Como fizemos backup, podemos limpar tranquilamente com o comando abaixo que escreverá 0 no arquivo substituindo seu conteúdo.
`echo "0" > /etc/squid/squid.conf`

Agora vamos colocar as configurações:

```
http_port 3128 
error_directory /usr/share/squid/errors/Portuguese
cache_mem 1024 MB
cache_dir ufs /var/spool/squid 1000 16 256
maximum_object_size_in_memory 64 KB
maximum_object_size 50 MB
cache_swap_low 70
cache_swap_high 95

access_log daemon:/var/log/squid/access.log squid
cache_log /var/log/squid/cache.log

acl localnet src 192.168.2.0/24
acl Safe_ports port 80 # http
acl Safe_ports port 21 # ftp
acl Safe_ports port 443 # https
http_access deny !Safe_ports

acl sitesproibidos url_regex -i "/etc/squid/sitesproibidos"
http_access deny localnet sitesproibidos
http_access allow localnet
http_access allow all
```

![image](https://user-images.githubusercontent.com/37309421/236030636-3324d49f-2a19-41e1-a362-8f7fd8834d79.png)

> Não esqueça de olhar oque cada parâmetro significa na documentação oficial [Squid Docs](http://www.squid-cache.org/Doc/config/).
> OBS: A ordem das configurações são muito importantes se atente a isso.

Alguns parâmetros importantes de destacar:
- **http_port 3128** Define a porta http que o squid irá observar.
- **http_access deny !Safe_ports** Bloqueia todo o acesso a portas não definidas na configuração em acl Safe_ports.
- **acl sitesproibidos url_regex -i "/etc/squid/sitesproibidos"** define o arquivo sitesproibidos como uma lista para sites proibidos, utilizando expressões regulares (regex).

> Salve o arquivo.

Agora crie o arquivo de sites proibidos `touch /etc/squid/sitesproibidos`.
Vamos adicionar alguma coisa para bloquear.
`nano /etc/squid/sitesproibidos`

![image](https://user-images.githubusercontent.com/37309421/236032088-4413813e-8541-48ae-a582-e350757fa150.png)

> Salve o arquivo

Por fim vamos mudar o valor do arquivo `/proc/sys/net/ipv4/ip_forward` de 0 para 1.
`echo 1 > /proc/sys/net/ipv4/ip_forward`

Então vamos rodar o comando `iptables -t nat -A POSTROUTING -o enp0s3 -s 192.168.2.0/24 -j MASQUERADE` no terminal para poder mascar os endereços da rede. 
> Rode o comando `apt install iptables` caso não tenha instalado.

> Agora reinicie o serviço e verifique o status com os comandos `/etc/init.d/squid restart` e `/etc/init.d/squid status`

![image](https://user-images.githubusercontent.com/37309421/236035087-e2890fd7-aacd-4870-89f2-8f8cf7c5918d.png)


## Testando

Com tudo configurado, vamos testar.

Configure o proxy no seu computador de acordo com o seu sitema operacional.
![image](https://user-images.githubusercontent.com/37309421/236036212-f0976b72-4019-4714-885f-e5f96915f803.png)

coloque o ip do servidor e a porta.
![image](https://user-images.githubusercontent.com/37309421/236036662-82e494cc-ce31-4323-9a63-5f6a567da8aa.png)

O site foi bloqueado corretamente.

![image](https://user-images.githubusercontent.com/37309421/236036794-9e725f7d-d969-4a0d-b612-b3bafcec4f0d.png)

> caso não funcione do jeito esperado verifique o log `tail -f /var/log/squid/access.log`
> os arquivos de cache se encontram em `/var/spool/squid` você verá várias pastas, os arquivos salvos em cache vão estar espalhados entre essas pastas.







