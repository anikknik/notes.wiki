_Данная статья рассчитана на пользователей MacOS и может пригодиться пользователям *nix._

# Selenoid

Итак, Вы решили поднять локально Selenoid, но не знаете как к нему подступиться? 
Предлагаю ознакомиться с одним из вариантов пошагового решения.

Все действия будут осуществляться командами через терминал, поэтому прежде чем приступить открываем Терминал и переходим в корневой каталог пользователя
> cd

Скачиваем wget
> brew install wget

Переходим в [репо](https://github.com/aerokube/cm/releases/tag/1.8.1) и копируем ссылку, нажав на неё ПКМ (правой кнопкой мыши), на бинарный файл для своей системы (darwin - macos);
![image](https://user-images.githubusercontent.com/63372457/170730449-2dbf22da-b4c6-4fec-b298-d5f5136489e6.png)

Устанавливаем aerokube cm 
> wget https://github.com/aerokube/cm/releases/download/1.8.1/cm_darwin_amd64 // ссылка на бинарник из прошлого шага

Для удобства переименовываем cm_darwin_amd64 в cm (можно не переименовывать и вместо cm писать cm_darwin_amd64)
> mv cm_darwin_amd64 cm

Выдаём права cm 
> chmod +x cm

Скачиваем Selenoid и все последние доступные браузеры
> ./cm selenoid start --vnc
 
Проверяем образы
> docker images

Получаем конфигурацию своего сетевого интерфейса (если нужен список всех сетевых конфигураций - удалите en0 из команды)
> ifconfig en0

В параметре inet первым значением будет указан Ваш локальный ip-address (например, 192.168.100.100)
<img width="775" alt="image" src="https://user-images.githubusercontent.com/63372457/170736331-b069fa9e-83da-4402-8048-9469d5120488.png">

Устанавливаем UI Selenoid
> ./cm selenoid-ui start

Проверяем свои запущенные контейнеры в docker (или через приложение docker desktop)
docker ps

Открываем UI Selenoid в своём браузере
> 1. Открываем браузер;
> 1. Вводим в адресную строку localhost:8080 или ваш локальный ip-address:8080;
> 1. Переходим по адресу.

![image](https://user-images.githubusercontent.com/63372457/170737441-46606bb4-c22f-4da8-8eb2-b62849125844.png)

***

# GGR

Переходим в директорию aerokube
> cd ~/.aerokube/

Создаём в aerokube папку ggr
> mkdir ggr

Переходим в созданную папку
> cd ggr/

Создаём файл с логином и паролем
> htpasswd -bc users.htpasswd test test-password

Проверяем записался ли логин/пароль (пароль будет выведен в зашифрованном виде)
> cat users.htpasswd

В папке ggr создаём папку quota
> mkdir quota

Переходим в созданную папку
> cd quota/

Создаём файл test.xml
> touch test.xml

Открываем на редактирование
> nano test.xml

Подготавливаем и вставляем код


    <qa:browsers xmlns:qa="urn:config.gridrouter.qatools.ru">

      <browser name="chrome" defaultVersion="100.0"> //указываем браузер и версию

       <version number="100.0">  //дублируем номер версии

        <region name="eu-1">

            <host name="192.168.0.103" port="4444" count="1"/>  ваш локальный ip-address

        </region>

       </version>

      </browser>

    </qa:browsers>

Сохраняем файл 
> 1. Нажимаем Control (^) + X; 
> 1. Нажимаем Y;
> 1. Подтверждаем нажатием Enter.

Запускаем docker container (с пробросом портов)
> docker run -d --name ggr -v ~/.aerokube/ggr:/etc/grid-router:ro -p 0.0.0.0:4445:4444 aerokube/ggr:latest-release.

Проверяем запущенные контейнеры (или через приложение docker desktop)
> docker ps

Прописываем настройки selenoid в тесте и запускаем.

### Примечания:
Официальная документация говорит, что лучше выполнять команды без sudo, чтобы избежать нарушений при установке, то есть без прав админа. Но иногда на ресурсах встречается информация, что лучше делать с sudo, чтобы избежать проблем в дальнейшем. 

Например, команда sudo chmod +x ./cm_linux_amd64

Если Вам нужно создать файл в другой директории или командой htpasswd -bc /etc/grid-router/users.htpasswd test test-password  и терминал пишет, что htpasswd: cannot create file /etc/grid-router/users.htpasswd, то:
создайте папки командой mkdir etc/grid-router
перейдите в папку cd etc/grid-router
создайте файл командой touch users.htpasswd и проверьте, что создан файл командой ls -la
запишите логин и пароль в созданный файл командой htpasswd -bc users.htpasswd test test-password. Если проблема повторится, то пропишите sudo htpasswd -bc users.htpasswd test test-password и далее введите пароль Вашего пользователя ПК


cd .. - переход на один каталог вверх
ls -la содержимое папки с расширенной информацией и скрытыми файлами
docker kill -sHUP ggr если мы обновили quota ggr (test.xml) нужно выполнить команду, чтобы перечитался файл и можно проверить, что перечитался командой docker logs ggr
rm -rf ./*путь к папке* позволит удалить вдруг что лишнее создали

Каждое ваше действие предполагает что вы находитесь в нужном каталоге либо из прерыдущего шага либо в требуемых подкаталогах каталога aerokube

Если Вы подключены к роутеру и у Вас стоит динамическое присовение ip, то рекомендую Вашему устройству привязать постоянную аренду одного ip иначе локально селеноид иногда может не запускаться из-за смены ip