Прога не смогла связаться с яговским сайтом. проверьте пункты

0. **У вас вообще сервис есть? [смотрите как устанавливать на вашу систему](https://yggdrasil.hz13.net/connect/)**

## Для линукса

1. **У вас запущен сервис yggdrasil?**

`systemctl start yggdrasil - запуск`

`systemctl enable yggdrasil - автозапуск`

`systemctl status yggdrasil - статус`

2. **В конфиге указаны узлы? (/etc/yggdrasil.conf)**

`sudo nano /etc/yggdrasil.conf`

кусок конфига должен выглядеть примерно так, но пиры свои ставьте лучше:

`  Peers: `
`[`
`tcp://itcom.multed.com:7991`
`tcp://yggno.de:18226`
`]`

[Пиры отсюда](https://publicpeers.neilalexander.dev)

3. **Доступен сайт?** 

http://[21e:a51c:885b:7db0:166e:927:98cd:d186]

попробуйте из браузера