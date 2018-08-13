Le JWT est déjà installé, cependant il demande à chacun d'avoir une clé public / privé afin de fonctionner et de renvoyer un token 

https://github.com/lexik/LexikJWTAuthenticationBundle/blob/master/Resources/doc/index.md#installation

Generate the SSH keys :

$ mkdir -p config/jwt # For Symfony3+, no need of the -p option  
$ openssl genrsa -out config/jwt/private.pem -aes256 4096  
$ openssl rsa -pubout -in config/jwt/private.pem -out config/jwt/public.pem  