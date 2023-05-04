# SSL

SSL (Secure Sockets Layer) é um protocolo de segurança usado para proteger a comunicação entre um navegador da web e um servidor. Ele criptografa as informações transmitidas e ajuda a garantir a integridade dos dados durante a transmissão. 

## Instalando

Para instalar basta rodar o comando `apt-get install openssl` no terminal.

## Configurando

Primeiramente é necessário habilitar o ssl no apache com o comando `a2enmod ssl`.
> Reinicie o serviço do apache `/etc/init.d/apache2 restart`

![image](https://user-images.githubusercontent.com/37309421/236076636-b296c157-2d32-4de9-abc9-82aabe37d4ed.png)

Vamos agora para a segunda parte, criar a pasta ssl no apache `mkdir /etc/apache2/ssl`.

Por fim, vamos rodar o comando abaixo no terminal para criar nosso certificado.
`openssl req -x509 -nodes -days 365 -newkey rsa:4096 -keyout /etc/apache2/ssl/jonatas.key -out /etc/apache2/ssl/jonatas.crt`
> substitua jonatas por um nome qualquer que você deseja.

> Não esqueça de ler a documentação oficial para mais detalhes sobre os comandos [OpenSsl](https://www.openssl.org/docs/).

Responda as perguntas sobre o servidor.

![image](https://user-images.githubusercontent.com/37309421/236077386-4ecf9f91-8629-4b6d-978c-e353acf3baa8.png)

![image](https://user-images.githubusercontent.com/37309421/236077865-91f51285-3eb8-4976-bb37-00f96237c125.png)

Seu certificado fica em `/etc/apache2/ssl`.
![image](https://user-images.githubusercontent.com/37309421/236078204-a9800103-2eb3-4a4c-8b10-f68051eda59f.png)

Com o certificado pronto vamos configurar o apache mais uma vez com o comando `nano /etc/apache2/sites-available/default-ssl.conf`.

Substitua respectivamente o arquivo em **SSLCertificateFile** e **SSLCertificateKeyFile** pelo certificado e pela chave criados anteriormente.

```
SSLCertificateFile     /etc/apache2/ssl/jonatas.crt
SSLCertificateKeyFile  /etc/apache2/ssl/jonatas.key
```

![image](https://user-images.githubusercontent.com/37309421/236079007-49b100fb-990a-47cf-a07b-d109df41247d.png)

> Salve o arquivo e reinicie o serviço `/etc/init.d/apache2 restart`.

Caso não funcione verifique as seguintes configurações no apache.

no arquivo `/etc/apache2/sites-enabled/seunome.com`

![image](https://user-images.githubusercontent.com/37309421/236085778-a041703b-e84c-418c-a02d-79542bac5446.png)

agora rode o comando `sudo a2ensite default-ssl.conf`

> reinicie o serviço

![image](https://user-images.githubusercontent.com/37309421/236085452-783f6f26-0ece-4659-a456-22fe3a05385d.png)

Pronto, agora está funcionando.

![image](https://user-images.githubusercontent.com/37309421/236086690-9738a14a-85e1-4735-b945-920a9d5e5cec.png)






