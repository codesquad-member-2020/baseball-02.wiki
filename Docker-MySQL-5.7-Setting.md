## 참 쉬운 docker mysql

```sh=
docker run --name <ContainerName> -p 3306:3306 -e MYSQL_ROOT_PASSWORD="password" -d mysql:5.7.29 --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci
```

없으면 자동으로 다운받습니다.

기본적으로 환경은 ubuntu 환경이나 매우 경량화 된 환경이어서 몇 가지 설치가 필요합니다.

```shell=
docker exec -it <ContainerName> env TERM=xterm-256color script -q -c "/bin/bash" /dev/null
```

으로 접속합니다.

도커는 `Crtl + p, q` 조합으로 나갈 수 있습니다.

```shell=
apt-get install apt
apt update
apt install vim -y
```

을 통해서 apt와 vim을 설치합니다. 

```sh=
# ~/.bashrc
if [ -x /usr/bin/dircolors ]; then
test -r ~/.dircolors && eval "$(dircolors -b ~/.dircolors)" || eval "$(dircolors -b)"
alias ls='ls --color=auto'
alias grep='grep --color=auto'
alias fgrep='fgrep --color=auto'
alias egrep='egrep --color=auto'
fi
```

vim으로 해당 파일을 수정하고 source 명령어로 갱신합니다. ls 할 때, 컬러링을 해줍니다.. 필수아니에요.

```shell=
vi /etc/mysql/mysql.conf.d/mysqld.cnf
```

로 설정파일을 수정해줍니다.

```shell=
[client]
default-character-set = utf8mb4

[mysqld]
init-connect = 'SET collation_connection = utf8mb4_unicode_ci'
init-connect = 'SET NAMES utf8mb4'
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci
default_time_zone='+09:00'

[mysql]
default-character-set = utf8mb4

[mysqldump]
default-character-set = utf8mb4
```

```shell=
service mysql restart
```

하면 docker 쉘이 종료될 것 입니다. 정상적인 현상입니다.

다시 `docker restart <ContainerName>`, `docker exec`을 해주면 됩니다.

```mysql=
SHOW VARIABLES LIKE 'char%';

+--------------------------+----------------------------+
| Variable_name            | Value                      |
+--------------------------+----------------------------+
| character_set_client     | utf8mb4                    |
| character_set_connection | utf8mb4                    |
| character_set_database   | utf8mb4                    |
| character_set_filesystem | binary                     |
| character_set_results    | utf8mb4                    |
| character_set_server     | utf8mb4                    |
| character_set_system     | utf8                       |
| character_sets_dir       | /usr/share/mysql/charsets/ |
+--------------------------+----------------------------+

SHOW VARIABLES LIKE '%collation%';

+----------------------+--------------------+
| Variable_name        | Value              |
+----------------------+--------------------+
| collation_connection | utf8mb4_general_ci |
| collation_database   | utf8mb4_unicode_ci |
| collation_server     | utf8mb4_unicode_ci |
+----------------------+--------------------+

```

이제 환경설정이 되었으니, DB 설정을 하면 됩니다.

```mysql
CREATE DATABASE db_name;

CREATE USER 'user'@'ip' IDENTIFIED BY 'password';

GRANT ALL PRIVILEGES ON db_name.* TO 'user'@'ip';

FLUSH PRIVILEGES;
```
