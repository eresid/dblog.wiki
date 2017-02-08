Welcome to the dblog wiki!

masscan
https://github.com/robertdavidgraham/masscan

но есть еще уязвимости в ПО, которые позволяют без напряга получить доступ к шелу на сервере
[08тут закрытие портов не поможет
от таких частично спасает WAF - web application firewall


fail2ban

и не юзай ущербную криптографию
хорошо - это протокол TLS 1.2, минимум TLS 1.0. В алгоритмах шифрования - никаких 3DES, только AES256 и выше
в OpenSSL много нюансов по настройке