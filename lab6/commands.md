S C:\Users\andri\in-progress\virtual_container\lab6> docker build -t lab6-python-check ./starter/python_app
[+] Building 13.7s (11/11) FINISHED                                                                                                                                                                docker:desktop-linux
 => [internal] load build definition from Dockerfile                                                                                                                                                               0.0s
 => => transferring dockerfile: 220B                                                                                                                                                                               0.0s
 => [internal] load metadata for docker.io/library/python:3.13-slim                                                                                                                                                1.8s
 => [auth] library/python:pull token for registry-1.docker.io                                                                                                                                                      0.0s
 => [internal] load .dockerignore                                                                                                                                                                                  0.0s
 => => transferring context: 2B                                                                                                                                                                                    0.0s
 => [1/5] FROM docker.io/library/python:3.13-slim@sha256:168d3a5d10f2152f8e8d77b6843ac82c22a846cfefeef7afdf9aa630404e82a7                                                                                          7.3s
 => => resolve docker.io/library/python:3.13-slim@sha256:168d3a5d10f2152f8e8d77b6843ac82c22a846cfefeef7afdf9aa630404e82a7                                                                                          0.0s
 => => sha256:c088b11f575c53e71a48f8de0cfa600db1494dca79ea344a688fef8f5db5adde 248B / 248B                                                                                                                         0.2s
 => => sha256:3b257888febeb496f2539820ae69d5eb2e09f90322d9aba63200a05876f73593 11.92MB / 11.92MB                                                                                                                   2.3s
 => => sha256:0a69011ed158588d2bf9488e89d3d989cc15d52fd68278803ba5dc62d6497a9a 1.29MB / 1.29MB                                                                                                                     1.7s
 => => sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861 29.84MB / 29.84MB                                                                                                                   6.1s
 => => extracting sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861                                                                                                                          0.6s
 => => extracting sha256:0a69011ed158588d2bf9488e89d3d989cc15d52fd68278803ba5dc62d6497a9a                                                                                                                          0.1s
 => => extracting sha256:3b257888febeb496f2539820ae69d5eb2e09f90322d9aba63200a05876f73593                                                                                                                          0.3s
 => => extracting sha256:c088b11f575c53e71a48f8de0cfa600db1494dca79ea344a688fef8f5db5adde                                                                                                                          0.0s
 => [internal] load build context                                                                                                                                                                                  0.1s
 => => transferring context: 1.17kB                                                                                                                                                                                0.0s
 => [2/5] WORKDIR /app                                                                                                                                                                                             0.2s
 => [3/5] COPY requirements.txt .                                                                                                                                                                                  0.0s
 => [4/5] RUN pip install -r requirements.txt                                                                                                                                                                      3.3s
 => [5/5] COPY . .                                                                                                                                                                                                 0.0s
 => exporting to image                                                                                                                                                                                             0.9s
 => => exporting layers                                                                                                                                                                                            0.6s
 => => exporting manifest sha256:a68ef06435bb7cd5576289da5a293dc4df3138fdde93290ebdf5fa867ec77a27                                                                                                                  0.0s
 => => exporting config sha256:4fb4b9f5a228aa93e4a160c51fbf8523ca93f1a1e494aadb95c31f6ff34862f5                                                                                                                    0.0s
 => => exporting attestation manifest sha256:ad4a22d210e8603405b0a05626639312937947ee6fd1917cee926defbbc24c3a                                                                                                      0.0s
 => => exporting manifest list sha256:4ef585fd97a745d789829dcf07db6eaa0e63a5b258d11d66cd76d2213222fc6d                                                                                                             0.0s
 => => naming to docker.io/library/lab6-python-check:latest                                                                                                                                                        0.0s
 => => unpacking to docker.io/library/lab6-python-check:latest                                                                                                                                                     0.2s

View build details: docker-desktop://dashboard/build/desktop-linux/desktop-linux/jgj07i8tmr0rn6uxxpcs6efzf

PS C:\Users\andri\in-progress\virtual_container\lab6> docker run -d --rm --name lab6-python-check -p 127.0.0.1:5050:5000 lab6-python-check
c68f1f500c5863c56a2a3615176ac0a7378aaac46d3918fdebcf3acef74d8232
PS C:\Users\andri\in-progress\virtual_container\lab6> curl.exe http://127.0.0.1:5050/articles
[{"description":"This is a short description of the first article.","image":"https://picsum.photos/id/1/300/200","title":"First Article"},{"description":"This is a short description of the second article.","image":"https://picsum.photos/id/11/300/200","title":"Second Article"},{"description":"This is a short description of the third article.","image":"https://picsum.photos/id/20/300/200","title":"Third Article"}]
PS C:\Users\andri\in-progress\virtual_container\lab6> docker stop lab6-python-check
lab6-python-check
PS C:\Users\andri\in-progress\virtual_container\lab6> docker image rm lab6-python-check
Untagged: lab6-python-check:latest
Deleted: sha256:4ef585fd97a745d789829dcf07db6eaa0e63a5b258d11d66cd76d2213222fc6d



PS C:\Users\andri\in-progress\virtual_container\lab6> docker compose config
name: lab6
services:
  certboot:
    command:
      - $$CERT_GEN_COMMAND
    entrypoint:
      - /bin/sh
      - -c
    environment:
      CERT_GEN_COMMAND: openssl req -x509 -nodes -newkey rsa:2048 -days 365 -subj
        /CN=docker-compose.loc -addext subjectAltName=DNS:docker-compose.loc -keyout
        /certs/server.key -out /certs/server.crt
    image: alpine/openssl:3.5.9
    networks:
      default: null
    volumes:
      - type: volume
        source: certs
        target: /certs
        volume: {}
  frontend-build:
    command:
      - npm
      - run
      - build:all
    environment:
      VITE_ARTICLES_URL: https://docker-compose.loc/api/articles
      VITE_USERS_URL: https://docker-compose.loc/api/users
    image: node:24-alpine
    networks:
      default: null
    volumes:
      - type: bind
        source: C:\Users\andri\in-progress\virtual_container\lab6\starter\frontend
        target: /app
        bind: {}
      - type: volume
        source: frontend-dist
        target: /app/dist
        volume: {}
      - type: volume
        source: node-modules
        target: /app/node_modules
        volume: {}
    working_dir: /app
networks:
  default:
    name: lab6_default
volumes:
  certs:
    name: lab6_certs
  frontend-dist:
    name: lab6_frontend-dist
  node-modules:
    name: lab6_node-modules

PS C:\Users\andri\in-progress\virtual_container\lab6> docker compose up certboot frontend-build
[+] up 6/6
 ✔ Network lab6_default            Created                                                                                                                                                                      0.0s
 ✔ Volume lab6_certs               Created                                                                                                                                                                      0.0s
 ✔ Volume lab6_node-modules        Created                                                                                                                                                                      0.0s
 ✔ Volume lab6_frontend-dist       Created                                                                                                                                                                      0.0s
 ✔ Container lab6-frontend-build-1 Created                                                                                                                                                                      0.1s
 ✔ Container lab6-certboot-1       Created                                                                                                                                                                      0.1s
Attaching to certboot-1, frontend-build-1
certboot-1  | ..........+++++++++++++++++++++++++++++++++++++++*..+.+.....+.+++++++++++++++++++++++++++++++++++++++*...+...+.....+.+........+......+......+.+..+.......+.....+.+..............+.+...+..+.............+..+...+.+........+......+......+.+..+.......+...........+.......+...+..+.......+......+...+.....+.......+.....+.............+.........+.....+.+.....+.+.....+.+........+.........+.+...........+......+...+......+......+..........+.....+.......+..+...++++++
certboot-1  | ......+............+...+.....+.+.....+....+..+...+.+++++++++++++++++++++++++++++++++++++++*.....+...........+++++++++++++++++++++++++++++++++++++++*.+.+..+...+...+.+...+...........+...............+.......+.........+...+.....++++++
certboot-1  | -----
certboot-1 exited with code 0
frontend-build-1  | 
frontend-build-1  | > lab6-frontend@1.0.0 build:all
frontend-build-1  | > npm ci && npm run build
frontend-build-1  | 
frontend-build-1  | 
frontend-build-1  | added 35 packages, and audited 36 packages in 3s
frontend-build-1  | 
frontend-build-1  | 9 packages are looking for funding
frontend-build-1  |   run `npm fund` for details
frontend-build-1  | 
frontend-build-1  | found 0 vulnerabilities
frontend-build-1  | 
frontend-build-1  | > lab6-frontend@1.0.0 build
frontend-build-1  | > vite build
frontend-build-1  | 
frontend-build-1  | vite v8.3.8 building client environment for production...
frontend-build-1  | transforming...
frontend-build-1  | ✓ 13 modules transformed.
frontend-build-1  | rendering chunks...
frontend-build-1  | computing gzip size...
frontend-build-1  | dist/index.html                  0.53 kB │ gzip:  0.36 kB
frontend-build-1  | dist/assets/index-yXBVXoOo.css   0.03 kB │ gzip:  0.05 kB
frontend-build-1  | dist/assets/index-DSm0XB2f.js   65.95 kB │ gzip: 25.92 kB
frontend-build-1  | 
frontend-build-1  | ✓ built in 197ms
frontend-build-1  | npm notice
frontend-build-1  | npm notice New major version of npm available! 11.21.3 -> 12.2.3
frontend-build-1  | npm notice Changelog: https://github.com/npm/cli/releases/tag/v12.2.3
frontend-build-1  | npm notice To update run: npm install -g npm@12.2.3
frontend-build-1  | npm notice
frontend-build-1 exited with code 0
PS C:\Users\andri\in-progress\virtual_container\lab6> docker compose ps --all
NAME                    IMAGE                  COMMAND                  SERVICE          CREATED          STATUS                      PORTS
lab6-certboot-1         alpine/openssl:3.5.9   "/bin/sh -c $CERT_GE…"   certboot         18 seconds ago   Exited (0) 17 seconds ago   
lab6-frontend-build-1   node:24-alpine         "docker-entrypoint.s…"   frontend-build   18 seconds ago   Exited (0) 13 seconds ago  
PS C:\Users\andri\in-progress\virtual_container\lab6> docker run --rm -v lab6_certs:/data alpine:3.22 ls -l /data
total 8
-rw-r--r--    1 root     root          1180 Dec 12 18:04 server.crt
-rw-------    1 root     root          1704 Dec 12 18:04 server.key
PS C:\Users\andri\in-progress\virtual_container\lab6> docker run --rm -v lab6_frontend-dist:/data alpine:3.22 ls -l /data 
total 16
drwxr-xr-x    2 root     root          4096 Dec 12 18:04 assets
-rwxrwxrwx    1 root     root          4286 Dec 12 18:04 favicon.ico
-rw-r--r--    1 root     root           533 Dec 12 18:04 index.html



PS C:\Users\andri\in-progress\virtual_container\lab6> docker compose config                                
name: lab6
services:
  certboot:
    command:
      - $$CERT_GEN_COMMAND
    entrypoint:
      - /bin/sh
      - -c
    environment:
      CERT_GEN_COMMAND: openssl req -x509 -nodes -newkey rsa:2048 -days 365 -subj
        /CN=docker-compose.loc -addext subjectAltName=DNS:docker-compose.loc -keyout
        /certs/server.key -out /certs/server.crt
    image: alpine/openssl:3.5.9
    networks:
      default: null
    volumes:
      - type: volume
        source: certs
        target: /certs
        volume: {}
  frontend-build:
    command:
      - npm
      - run
      - build:all
    environment:
      VITE_ARTICLES_URL: https://docker-compose.loc/api/articles
      VITE_USERS_URL: https://docker-compose.loc/api/users
    image: node:24-alpine
    networks:
      default: null
    volumes:
      - type: bind
        source: C:\Users\andri\in-progress\virtual_container\lab6\starter\frontend
        target: /app
        bind: {}
      - type: volume
        source: frontend-dist
        target: /app/dist
        volume: {}
      - type: volume
        source: node-modules
        target: /app/node_modules
        volume: {}
    working_dir: /app
  mysql:
    environment:
      MYSQL_DATABASE: mydb
      MYSQL_PASSWORD: lab6
      MYSQL_ROOT_PASSWORD: lab6
      MYSQL_USER: app
    healthcheck:
      test:
        - CMD
        - mysqladmin
        - ping
        - -h
        - 127.0.0.1
        - -u$$MYSQL_USER
        - -p$$MYSQL_PASSWORD
        - --silent
      start_period: 10s
    image: mysql:8.4
    networks:
      back: null
    volumes:
      - type: volume
        source: db-data
        target: /var/lib/mysql
        volume: {}
      - type: bind
        source: C:\Users\andri\in-progress\virtual_container\lab6\starter\php_app\init
        target: /docker-entrypoint-initdb.d
        read_only: true
        bind: {}
  php-app:
    depends_on:
      mysql:
        condition: service_healthy
        required: true
    environment:
      DB_HOST: mysql
      DB_NAME: mydb
      DB_PASSWORD: lab6
      DB_USER: app
      WEB_DOCUMENT_ROOT: /app
    image: webdevops/php-apache:8.4
    networks:
      back: null
      front: null
    volumes:
      - type: bind
        source: C:\Users\andri\in-progress\virtual_container\lab6\php_app
        target: /app
        read_only: true
        bind: {}
  python-app:
    build:
      context: C:\Users\andri\in-progress\virtual_container\lab6\starter\python_app
      dockerfile: Dockerfile
    networks:
      front: null
networks:
  back:
    name: lab6_back
  default:
    name: lab6_default
  front:
    name: lab6_front
volumes:
  certs:
    name: lab6_certs
  db-data:
    name: lab6_db-data
  frontend-dist:
    name: lab6_frontend-dist
  node-modules:
    name: lab6_node-modules
PS C:\Users\andri\in-progress\virtual_container\lab6> docker compose up -d --build python-app php-app mysql
[+] up 22/22
 ✔ Image webdevops/php-apache:8.4 Pulled                                                                                                                                                                       46.2s
[+] Building 2.0s (13/13) FINISHED                                                                                                                                                                                  
 => [internal] load local bake definitions                                                                                                                                                                     0.0s
 => => reading from stdin 613B                                                                                                                                                                                 0.0s
 => [internal] load build definition from Dockerfile                                                                                                                                                           0.0s
 => => transferring dockerfile: 220B                                                                                                                                                                           0.0s
 => [internal] load metadata for docker.io/library/python:3.13-slim                                                                                                                                            1.0s
 => [auth] library/python:pull token for registry-1.docker.io                                                                                                                                                  0.0s
 => [internal] load .dockerignore                                                                                                                                                                              0.0s
 => => transferring context: 2B                                                                                                                                                                                0.0s
 => [1/5] FROM docker.io/library/python:3.13-slim@sha256:168d3a5d10f2152f8e8d77b6843ac82c22a846cfefeef7afdf9aa630404e82a7                                                                                      0.0s
 => => resolve docker.io/library/python:3.13-slim@sha256:168d3a5d10f2152f8e8d77b6843ac82c22a846cfefeef7afdf9aa630404e82a7                                                                                      0.0s
 => [internal] load build context                                                                                                                                                                              0.0s
 => => transferring context: 122B                                                                                                                                                                              0.0s
 => CACHED [2/5] WORKDIR /app                                                                                                                                                                                  0.0s
 => CACHED [3/5] COPY requirements.txt .                                                                                                                                                                       0.0s
 => CACHED [4/5] RUN pip install -r requirements.txt                                                                                                                                                           0.0s
 => CACHED [5/5] COPY . .                                                                                                                                                                                      0.0s
 => exporting to image                                                                                                                                                                                         0.4s
 => => exporting layers                                                                                                                                                                                        0.0s
 => => exporting manifest sha256:a22c05a2afaa47b5ba3fd33cc39028b6ee810738d4f31ef2f49f6c9bf98a82f4                                                                                                              0.0s
 => => exporting config sha256:e189988e2786753a4ad6bb4df79966c0ab05f6a90930f7f5ba1be3e422c0de69                                                                                                                0.0s
 => => exporting attestation manifest sha256:a9caf041e2521216a35a3cc938056c9ea241cca6be2132349bb590984187259c                                                                                                  0.0s
 => => exporting manifest list sha256:a02372981dfce2c1eae79c7d40d53c2528cd201cf86eac6a58fb01fd47f2e4ff                                                                                                         0.0s
 => => naming to docker.io/library/lab6-python-app:latest                                                                                                                                                      0.0s
[+] up 29/29king to docker.io/library/lab6-python-app:latest                                                                                                                                                   0.3s
 ✔ Image webdevops/php-apache:8.4 Pulled                                                                                                                                                                       46.2s
 ✔ Image lab6-python-app          Built                                                                                                                                                                         2.2s
 ✔ Network lab6_front             Created                                                                                                                                                                       0.0s
 ✔ Volume lab6_db-data            Created                                                                                                                                                                       0.0s
 ✔ Network lab6_back              Created                                                                                                                                                                       0.1s
 ✔ Container lab6-python-app-1    Started                                                                                                                                                                       0.5s
 ✔ Container lab6-mysql-1         Healthy                                                                                                                                                                      10.6s
 ✔ Container lab6-php-app-1       Started                                                                                                                                                                      10.6s
PS C:\Users\andri\in-progress\virtual_container\lab6> docker compose ps
NAME                IMAGE                      COMMAND                  SERVICE      CREATED         STATUS                   PORTS
lab6-mysql-1        mysql:8.4                  "docker-entrypoint.s…"   mysql        2 minutes ago   Up 2 minutes (healthy)   3306/tcp, 33060/tcp
lab6-php-app-1      webdevops/php-apache:8.4   "/entrypoint supervi…"   php-app      2 minutes ago   Up 2 minutes             80/tcp, 443/tcp, 9000/tcp
lab6-python-app-1   lab6-python-app            "flask run --host 0.…"   python-app   2 minutes ago   Up 2 minutes             5000/tcp
PS C:\Users\andri\in-progress\virtual_container\lab6> docker compose logs mysql
mysql-1  | 2026-12-12 20:04:22+00:00 [Note] [Entrypoint]: Entrypoint script for MySQL Server 8.4.13-1.el9 started.
mysql-1  | 2026-12-12 20:04:22+00:00 [Note] [Entrypoint]: Switching to dedicated user 'mysql'
mysql-1  | 2026-12-12 20:04:22+00:00 [Note] [Entrypoint]: Entrypoint script for MySQL Server 8.4.13-1.el9 started.
mysql-1  | 2026-12-12 20:04:22+00:00 [Note] [Entrypoint]: Initializing database files
mysql-1  | 2026-12-12T20:04:22.629316Z 0 [System] [MY-015017] [Server] MySQL Server Initialization - start.
mysql-1  | 2026-12-12T20:04:22.630256Z 0 [System] [MY-013169] [Server] /usr/sbin/mysqld (mysqld 8.4.13) initializing of server in progress as process 80
mysql-1  | 2026-12-12T20:04:22.630257Z 0 [System] [MY-015150] [Server] Server version with update: '8.4.13.0'
mysql-1  | 2026-12-12T20:04:22.635115Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
mysql-1  | 2026-12-12T20:04:22.899845Z 1 [System] [MY-013577] [InnoDB] InnoDB initialization has ended.
mysql-1  | 2026-12-12T20:04:24.102929Z 6 [Warning] [MY-010453] [Server] root@localhost is created with an empty password ! Please consider switching off the --initialize-insecure option.
mysql-1  | 2026-12-12T20:04:25.764101Z 0 [System] [MY-015018] [Server] MySQL Server Initialization - end.
mysql-1  | 2026-12-12 20:04:25+00:00 [Note] [Entrypoint]: Database files initialized
mysql-1  | 2026-12-12 20:04:25+00:00 [Note] [Entrypoint]: Starting temporary server
mysql-1  | 2026-12-12T20:04:25.844147Z 0 [System] [MY-015015] [Server] MySQL Server - start.
mysql-1  | 2026-12-12T20:04:26.079287Z 0 [System] [MY-010116] [Server] /usr/sbin/mysqld (mysqld 8.4.13) starting as process 123
mysql-1  | 2026-12-12T20:04:26.079290Z 0 [System] [MY-015150] [Server] Server version with update: '8.4.13.0'
mysql-1  | 2026-12-12T20:04:26.097830Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
mysql-1  | 2026-12-12T20:04:26.404409Z 1 [System] [MY-013577] [InnoDB] InnoDB initialization has ended.
mysql-1  | 2026-12-12T20:04:26.702876Z 0 [Warning] [MY-010068] [Server] CA certificate ca.pem is self signed.
mysql-1  | 2026-12-12T20:04:26.702918Z 0 [System] [MY-013602] [Server] Channel mysql_main configured to support TLS. Encrypted connections are now supported for this channel.
mysql-1  | 2026-12-12T20:04:26.705620Z 0 [Warning] [MY-011810] [Server] Insecure configuration for --pid-file: Location '/var/run/mysqld' in the path is accessible to all OS users. Consider choosing a different directory.
mysql-1  | 2026-12-12T20:04:26.727209Z 0 [System] [MY-011323] [Server] X Plugin ready for connections. Socket: /var/run/mysqld/mysqlx.sock
mysql-1  | 2026-12-12T20:04:26.727277Z 0 [System] [MY-010931] [Server] /usr/sbin/mysqld: ready for connections. Version: '8.4.13'  socket: '/var/run/mysqld/mysqld.sock'  port: 0  MySQL Community Server - GPL.
mysql-1  | 2026-12-12 20:04:26+00:00 [Note] [Entrypoint]: Temporary server started.
mysql-1  | '/var/lib/mysql/mysql.sock' -> '/var/run/mysqld/mysqld.sock'
mysql-1  | 2026-12-12 20:04:28+00:00 [Note] [Entrypoint]: Creating database mydb
mysql-1  | 2026-12-12 20:04:28+00:00 [Note] [Entrypoint]: Creating user app
mysql-1  | 2026-12-12 20:04:28+00:00 [Note] [Entrypoint]: Giving user app access to schema mydb
mysql-1  | 
mysql-1  | 2026-12-12 20:04:28+00:00 [Note] [Entrypoint]: /usr/local/bin/docker-entrypoint.sh: running /docker-entrypoint-initdb.d/db.sql
mysql-1  | 
mysql-1  | 
mysql-1  | 2026-12-12 20:04:28+00:00 [Note] [Entrypoint]: Stopping temporary server
mysql-1  | 2026-12-12T20:04:28.511889Z 14 [System] [MY-013172] [Server] Received SHUTDOWN from user root. Shutting down mysqld (Version: 8.4.13).
mysql-1  | 2026-12-12T20:04:30.064417Z 0 [System] [MY-010910] [Server] /usr/sbin/mysqld: Shutdown complete (mysqld 8.4.13)  MySQL Community Server - GPL.
mysql-1  | 2026-12-12T20:04:30.064449Z 0 [System] [MY-015016] [Server] MySQL Server - end.
mysql-1  | 2026-12-12 20:04:30+00:00 [Note] [Entrypoint]: Temporary server stopped
mysql-1  | 
mysql-1  | 2026-12-12 20:04:30+00:00 [Note] [Entrypoint]: MySQL init process done. Ready for start up.
mysql-1  | 
mysql-1  | 2026-12-12T20:04:30.528881Z 0 [System] [MY-015015] [Server] MySQL Server - start.
mysql-1  | 2026-12-12T20:04:30.803457Z 0 [System] [MY-010116] [Server] /usr/sbin/mysqld (mysqld 8.4.13) starting as process 1
mysql-1  | 2026-12-12T20:04:30.803463Z 0 [System] [MY-015150] [Server] Server version with update: '8.4.13.0'
mysql-1  | 2026-12-12T20:04:30.810130Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
mysql-1  | 2026-12-12T20:04:31.101113Z 1 [System] [MY-013577] [InnoDB] InnoDB initialization has ended.
mysql-1  | 2026-12-12T20:04:31.336182Z 0 [Warning] [MY-010068] [Server] CA certificate ca.pem is self signed.
mysql-1  | 2026-12-12T20:04:31.336227Z 0 [System] [MY-013602] [Server] Channel mysql_main configured to support TLS. Encrypted connections are now supported for this channel.
mysql-1  | 2026-12-12T20:04:31.339863Z 0 [Warning] [MY-011810] [Server] Insecure configuration for --pid-file: Location '/var/run/mysqld' in the path is accessible to all OS users. Consider choosing a different directory.
mysql-1  | 2026-12-12T20:04:31.361626Z 0 [System] [MY-011323] [Server] X Plugin ready for connections. Bind-address: '::' port: 33060, socket: /var/run/mysqld/mysqlx.sock
mysql-1  | 2026-12-12T20:04:31.361761Z 0 [System] [MY-010931] [Server] /usr/sbin/mysqld: ready for connections. Version: '8.4.13'  socket: '/var/run/mysqld/mysqld.sock'  port: 3306  MySQL Community Server - GPL.
mysql-1  | 2026-12-12T20:04:32.052717Z 8 [Warning] [MY-013360] [Server] Plugin sha256_password reported: ''sha256_password' is deprecated and will be removed in a future release. Please use caching_sha2_password instead'
mysql-1  | 2026-12-12T20:05:02.097629Z 9 [Warning] [MY-013360] [Server] Plugin sha256_password reported: ''sha256_password' is deprecated and will be removed in a future release. Please use caching_sha2_password instead'
mysql-1  | 2026-12-12T20:05:32.141157Z 10 [Warning] [MY-013360] [Server] Plugin sha256_password reported: ''sha256_password' is deprecated and will be removed in a future release. Please use caching_sha2_password instead'
mysql-1  | 2026-12-12T20:06:02.181471Z 11 [Warning] [MY-013360] [Server] Plugin sha256_password reported: ''sha256_password' is deprecated and will be removed in a future release. Please use caching_sha2_password instead'
mysql-1  | 2026-12-12T20:06:32.227728Z 12 [Warning] [MY-013360] [Server] Plugin sha256_password reported: ''sha256_password' is deprecated and will be removed in a future release. Please use caching_sha2_password instead'
mysql-1  | 2026-12-12T20:07:02.270068Z 13 [Warning] [MY-013360] [Server] Plugin sha256_password reported: ''sha256_password' is deprecated and will be removed in a future release. Please use caching_sha2_password instead'
mysql-1  | 2026-12-12T20:07:32.310792Z 14 [Warning] [MY-013360] [Server] Plugin sha256_password reported: ''sha256_password' is deprecated and will be removed in a future release. Please use caching_sha2_password instead'



PS C:\Users\andri\in-progress\virtual_container\lab6> docker compose config
name: lab6
services:
  certboot:
    command:
      - $$CERT_GEN_COMMAND
    entrypoint:
      - /bin/sh
      - -c
    environment:
      CERT_GEN_COMMAND: openssl req -x509 -nodes -newkey rsa:2048 -days 365 -subj
        /CN=docker-compose.loc -addext subjectAltName=DNS:docker-compose.loc -keyout
        /certs/server.key -out /certs/server.crt
    image: alpine/openssl:3.5.9
    networks:
      default: null
    volumes:
      - type: volume
        source: certs
        target: /certs
        volume: {}
  frontend-build:
    command:
      - npm
      - run
      - build:all
    environment:
      VITE_ARTICLES_URL: https://docker-compose.loc/api/articles
      VITE_USERS_URL: https://docker-compose.loc/api/users
    image: node:24-alpine
    networks:
      default: null
    volumes:
      - type: bind
        source: C:\Users\andri\in-progress\virtual_container\lab6\starter\frontend
        target: /app
        bind: {}
      - type: volume
        source: frontend-dist
        target: /app/dist
        volume: {}
      - type: volume
        source: node-modules
        target: /app/node_modules
        volume: {}
    working_dir: /app
  mysql:
    environment:
      MYSQL_DATABASE: mydb
      MYSQL_PASSWORD: lab6
      MYSQL_ROOT_PASSWORD: lab6
      MYSQL_USER: app
    healthcheck:
      test:
        - CMD
        - mysqladmin
        - ping
        - -h
        - 127.0.0.1
        - -u$$MYSQL_USER
        - -p$$MYSQL_PASSWORD
        - --silent
      start_period: 10s
    image: mysql:8.4
    networks:
      back: null
    volumes:
      - type: volume
        source: db-data
        target: /var/lib/mysql
        volume: {}
      - type: bind
        source: C:\Users\andri\in-progress\virtual_container\lab6\starter\php_app\init
        target: /docker-entrypoint-initdb.d
        read_only: true
        bind: {}
  php-app:
    depends_on:
      mysql:
        condition: service_healthy
        required: true
    environment:
      DB_HOST: mysql
      DB_NAME: mydb
      DB_PASSWORD: lab6
      DB_USER: app
      WEB_DOCUMENT_ROOT: /app
    image: webdevops/php-apache:8.4
    networks:
      back: null
      front: null
    volumes:
      - type: bind
        source: C:\Users\andri\in-progress\virtual_container\lab6\php_app
        target: /app
        read_only: true
        bind: {}
  python-app:
    build:
      context: C:\Users\andri\in-progress\virtual_container\lab6\starter\python_app
      dockerfile: Dockerfile
    networks:
      front: null
  web:
    depends_on:
      certboot:
        condition: service_completed_successfully
        required: true
      frontend-build:
        condition: service_completed_successfully
        required: true
      php-app:
        condition: service_started
        required: true
      python-app:
        condition: service_started
        required: true
    image: nginx:1.28-alpine
    networks:
      front: null
    ports:
      - mode: ingress
        target: 80
        published: "80"
        protocol: tcp
      - mode: ingress
        target: 443
        published: "443"
        protocol: tcp
    volumes:
      - type: bind
        source: C:\Users\andri\in-progress\virtual_container\lab6\starter\nginx.conf
        target: /etс/nginx/conf.d/default.conf
        bind: {}
      - type: volume
        source: certs
        target: /etx/nginx/certs
        read_only: true
        volume: {}
      - type: volume
        source: frontend-dist
        target: /usr/share/nginx/html
        read_only: true
        volume: {}
networks:
  back:
    name: lab6_back
  default:
    name: lab6_default
  front:
    name: lab6_front
volumes:
  certs:
    name: lab6_certs
  db-data:
    name: lab6_db-data
  frontend-dist:
    name: lab6_frontend-dist
  node-modules:
    name: lab6_node-modules
PS C:\Users\andri\in-progress\virtual_container\lab6> docker compose ps --all
NAME                    IMAGE                      COMMAND                  SERVICE          CREATED              STATUS                          PORTS
lab6-certboot-1         alpine/openssl:3.5.9       "/bin/sh -c $CERT_GE…"   certboot         About a minute ago   Exited (0) About a minute ago   
lab6-frontend-build-1   node:24-alpine             "docker-entrypoint.s…"   frontend-build   About a minute ago   Exited (0) About a minute ago   
lab6-mysql-1            mysql:8.4                  "docker-entrypoint.s…"   mysql            About a minute ago   Up About a minute (healthy)     3306/tcp, 33060/tcp
lab6-php-app-1          webdevops/php-apache:8.4   "/entrypoint supervi…"   php-app          About a minute ago   Up About a minute               80/tcp, 443/tcp, 9000/tcp
lab6-python-app-1       lab6-python-app            "flask run --host 0.…"   python-app       About a minute ago   Up About a minute               5000/tcp
lab6-web-1              nginx:1.28-alpine          "/docker-entrypoint.…"   web              About a minute ago   Up About a minute               0.0.0.0:80->80/tcp, [::]:80->80/tcp, 0.0.0.0:443->443/tcp, [::]:443->443/tcp
PS C:\Users\andri\in-progress\virtual_container\lab6> docker compose down -v                                                               
[+] down 11/11
 ✔ Container lab6-web-1            Removed                                                                                                                                                                        0.5s
 ✔ Container lab6-php-app-1        Removed                                                                                                                                                                        3.3s
 ✔ Container lab6-frontend-build-1 Removed                                                                                                                                                                        0.1s
 ✔ Container lab6-python-app-1     Removed                                                                                                                                                                        3.3s
 ✔ Container lab6-certboot-1       Removed                                                                                                                                                                        0.1s
 ✔ Container lab6-mysql-1          Removed                                                                                                                                                                        1.1s
 PS C:\Users\andri\in-progress\virtual_container\lab6> docker compose up -d --build                                                         
[+] Building 1.4s (13/13) FINISHED                                                                                                                                                                                    
 => [internal] load local bake definitions                                                                                                                                                                       0.0s
 => => reading from stdin 613B                                                                                                                                                                                   0.0s
 => [internal] load build definition from Dockerfile                                                                                                                                                             0.0s
 => => transferring dockerfile: 220B                                                                                                                                                                             0.0s
 => [internal] load metadata for docker.io/library/python:3.13-slim                                                                                                                                              0.8s
 => [auth] library/python:pull token for registry-1.docker.io                                                                                                                                                    0.0s
 => [internal] load .dockerignore                                                                                                                                                                                0.0s
 => => transferring context: 2B                                                                                                                                                                                  0.0s
 => [1/5] FROM docker.io/library/python:3.13-slim@sha256:168d3a5d10f2152f8e8d77b6843ac82c22a846cfefeef7afdf9aa630404e82a7                                                                                        0.0s
 => => resolve docker.io/library/python:3.13-slim@sha256:168d3a5d10f2152f8e8d77b6843ac82c22a846cfefeef7afdf9aa630404e82a7                                                                                        0.0s
 => [internal] load build context                                                                                                                                                                                0.0s
 => => transferring context: 122B                                                                                                                                                                                0.0s
 => CACHED [2/5] WORKDIR /app                                                                                                                                                                                    0.0s
 => CACHED [3/5] COPY requirements.txt .                                                                                                                                                                         0.0s
 => CACHED [4/5] RUN pip install -r requirements.txt                                                                                                                                                             0.0s
 => CACHED [5/5] COPY . .                                                                                                                                                                                        0.0s
 => exporting to image                                                                                                                                                                                           0.1s
 => => exporting layers                                                                                                                                                                                          0.0s
 => => exporting manifest sha256:a22c05a2afaa47b5ba3fd33cc39028b6ee810738d4f31ef2f49f6c9bf98a82f4                                                                                                                0.0s
 => => exporting config sha256:e189988e2786753a4ad6bb4df79966c0ab05f6a90930f7f5ba1be3e422c0de69                                                                                                                  0.0s
 => => exporting attestation manifest sha256:be3de3a394d811088463b6aaecb6db41f921940cd540fbb0856284017e5a4c4b                                                                                                    0.0s
 => => exporting manifest list sha256:83d40b4acf3cc93a74e8e65ccd2189a4975fbf0f7924af54e6fd80480c66642c                                                                                                           0.0s
 => => naming to docker.io/library/lab6-python-app:latest                                                                                                                                                        0.0s
 => => unpacking to docker.io/library/lab6-python-app:latest                                                                                                                                                     0.0s
 => resolving provenance for metadata file                                                                                                                                                                       0.0s
[+] up 12/12
 ✔ Image lab6-python-app           Built                                                                                                                                                                          1.6s
 ✔ Volume lab6_db-data             Created                                                                                                                                                                        0.0s
 ✔ Volume lab6_frontend-dist       Created                                                                                                                                                                        0.0s
 ✔ Volume lab6_node-modules        Created                                                                                                                                                                        0.0s
 ✔ Volume lab6_certs               Created                                                                                                                                                                        0.0s
 ✔ Network lab6_default            Created                                                                                                                                                                        0.0s
 ✔ Container lab6-frontend-build-1 Exited                                                                                                                                                                        41.1s
 ✔ Container lab6-mysql-1          Healthy                                                                                                                                                                       40.5s
 ✔ Container lab6-certboot-1       Exited                                                                                                                                                                        41.1s
 ... 3 more                                                                                                                                                                                                           
PS C:\Users\andri\in-progress\virtual_container\lab6> curl.exe -k https://docker-compose.loc/api/articles
[{"description":"This is a short description of the first article.","image":"https://picsum.photos/id/1/300/200","title":"First Article"},{"description":"This is a short description of the second article.","image":"https://picsum.photos/id/11/300/200","title":"Second Article"},{"description":"This is a short description of the third article.","image":"https://picsum.photos/id/20/300/200","title":"Third Article"}]
PS C:\Users\andri\in-progress\virtual_container\lab6> curl.exe -k https://docker-compose.loc/api/users   
[{"id":"1","username":"johndoe","email":"johndoe@example.com","image":"https:\/\/picsum.photos\/id\/64\/300\/300"},{"id":"2","username":"janedoe","email":"janedoe@example.com","image":"https:\/\/picsum.photos\/id\/65\/300\/300"},{"id":"3","username":"bobsmith","email":"bobsmith@example.com","image":"https:\/\/picsum.photos\/id\/342\/300\/300"},{"id":"4","username":"alicesmith","email":"alicesmith@example.com","image":"https:\/\/picsum.photos\/id\/375\/300\/300"},{"id":"5","username":"vlasenko","email":"andriivlasenko@example.com","image":null}]
PS C:\Users\andri\in-progress\virtual_container\lab6> curl.exe -k https://docker-compose.loc          
<!DOCTYPE html>
<html lang="uk">
  <head>
    <meta charset="UTF-8">
    <link rel="icon" href="/favicon.ico">
    <title>Лабораторна робота 6. Docker Compose</title>
     <meta name="viewport" content="width=device-width, initial-scale=1.0">
     <script src="https://cdn.tailwindcss.com"></script>
    <script type="module" crossorigin src="/assets/index-go9y0ZUy.js"></script>
    <link rel="stylesheet" crossorigin href="/assets/index-zdqFylNA.css">
  </head>
  <body>
    <div id="app"></div>
  </body>
</html>



PS C:\Users\andri\in-progress\virtual_container\lab6> docker compose exec web getent hosts mysql; echo "код завершення: $?"    

What's next:
    Debug this Compose error with Gordon → docker ai "help me fix this compose error"
код завершення: False
PS C:\Users\andri\in-progress\virtual_container\lab6> docker compose exec php-app getent hosts mysql; echo "код завершення: $?"
172.20.0.2      mysql
код завершення: True



PS C:\Users\andri\in-progress\virtual_container\lab6> docker compose exec mysql mysql -u app -p mydb
Enter password: 
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 28
Server version: 8.4.13 MySQL Community Server - GPL

Copyright (c) 2000, 2026, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> INSERT INTO users (username, email) VALUES ('lab6-test', 'test@example.com');
Query OK, 1 row affected (0.03 sec)

mysql> exit
Bye
PS C:\Users\andri\in-progress\virtual_container\lab6> docker compose down
[+] down 9/9
 ✔ Container lab6-web-1            Removed                                                                                                                                                                        0.4s
 ✔ Container lab6-python-app-1     Removed                                                                                                                                                                        3.3s
 ✔ Container lab6-php-app-1        Removed                                                                                                                                                                        3.4s
 ✔ Container lab6-frontend-build-1 Removed                                                                                                                                                                        0.1s
 ✔ Container lab6-certboot-1       Removed                                                                                                                                                                        0.1s
 ✔ Container lab6-mysql-1          Removed                                                                                                                                                                        1.7s
 ✔ Network lab6_front              Removed                                                                                                                                                                        0.6s
 ✔ Network lab6_back               Removed                                                                                                                                                                        0.2s
 ✔ Network lab6_default            Removed                                                                                                                                                                        0.4s
PS C:\Users\andri\in-progress\virtual_container\lab6> docker compose up -d --wait
[+] up 9/9
 ✔ Network lab6_default            Created                                                                                                                                                                        0.1s
 ✔ Network lab6_front              Created                                                                                                                                                                        0.0s
 ✔ Network lab6_back               Created                                                                                                                                                                        0.1s
 ✔ Container lab6-python-app-1     Healthy                                                                                                                                                                        8.1s
 ✔ Container lab6-mysql-1          Healthy                                                                                                                                                                        8.0s
 ✔ Container lab6-certboot-1       Exited                                                                                                                                                                         8.0s
 ✔ Container lab6-frontend-build-1 Exited                                                                                                                                                                         8.0s
 ✔ Container lab6-php-app-1        Healthy                                                                                                                                                                        7.9s
 ✔ Container lab6-web-1            Healthy                                                                                                                                                                        7.9s
PS C:\Users\andri\in-progress\virtual_container\lab6> curl.exe -k https://docker-compose.loc/api/users
[{"id":"1","username":"johndoe","email":"johndoe@example.com","image":"https:\/\/picsum.photos\/id\/64\/300\/300"},{"id":"2","username":"janedoe","email":"janedoe@example.com","image":"https:\/\/picsum.photos\/id\/65\/300\/300"},{"id":"3","username":"bobsmith","email":"bobsmith@example.com","image":"https:\/\/picsum.photos\/id\/342\/300\/300"},{"id":"4","username":"alicesmith","email":"alicesmith@example.com","image":"https:\/\/picsum.photos\/id\/375\/300\/300"},{"id":"5","username":"vlasenko","email":"andriivlasenko@example.com","image":null},{"id":"6","username":"lab6-test","email":"test@example.com","image":null}]
PS C:\Users\andri\in-progress\virtual_container\lab6> docker compose down -v 
[+] down 13/13
 ✔ Container lab6-web-1            Removed                                                                                                                                                                        0.4s
 ✔ Container lab6-php-app-1        Removed                                                                                                                                                                        3.4s
 ✔ Container lab6-python-app-1     Removed                                                                                                                                                                        3.2s
 ✔ Container lab6-frontend-build-1 Removed                                                                                                                                                                        0.1s
 ✔ Container lab6-certboot-1       Removed                                                                                                                                                                        0.1s
 ✔ Container lab6-mysql-1          Removed                                                                                                                                                                        1.7s
 ✔ Volume lab6_db-data             Removed                                                                                                                                                                        0.0s
 ✔ Volume lab6_frontend-dist       Removed                                                                                                                                                                        0.0s
 ✔ Network lab6_default            Removed                                                                                                                                                                        0.5s
 ... 4 more                                                                                                                                                                                                           
PS C:\Users\andri\in-progress\virtual_container\lab6> docker compose up -d --wait
[+] up 13/13
 ✔ Network lab6_default            Created                                                                                                                                                                        0.0s
 ✔ Volume lab6_certs               Created                                                                                                                                                                        0.0s
 ✔ Network lab6_back               Created                                                                                                                                                                        0.1s
 ✔ Network lab6_front              Created                                                                                                                                                                        0.1s
 ✔ Volume lab6_frontend-dist       Created                                                                                                                                                                        0.0s
 ✔ Volume lab6_node-modules        Created                                                                                                                                                                        0.0s
 ✔ Volume lab6_db-data             Created                                                                                                                                                                        0.0s
 ✔ Container lab6-certboot-1       Exited                                                                                                                                                                        12.2s
 ✔ Container lab6-frontend-build-1 Exited                                                                                                                                                                        12.2s
 ... 4 more                                                                                                                                                                                                           
PS C:\Users\andri\in-progress\virtual_container\lab6> curl.exe -k https://docker-compose.loc/api/users
[{"id":"1","username":"johndoe","email":"johndoe@example.com","image":"https:\/\/picsum.photos\/id\/64\/300\/300"},{"id":"2","username":"janedoe","email":"janedoe@example.com","image":"https:\/\/picsum.photos\/id\/65\/300\/300"},{"id":"3","username":"bobsmith","email":"bobsmith@example.com","image":"https:\/\/picsum.photos\/id\/342\/300\/300"},{"id":"4","username":"alicesmith","email":"alicesmith@example.com","image":"https:\/\/picsum.photos\/id\/375\/300\/300"},{"id":"5","username":"vlasenko","email":"andriivlasenko@example.com","image":null}]



PS C:\Users\andri\in-progress\virtual_container\lab6> docker compose down -v 
[+] down 13/13
 ✔ Container lab6-web-1            Removed                                                                                                                                                                        0.5s
 ✔ Container lab6-frontend-build-1 Removed                                                                                                                                                                        0.1s
 ✔ Container lab6-certboot-1       Removed                                                                                                                                                                        0.1s
 ✔ Container lab6-python-app-1     Removed                                                                                                                                                                        3.2s
 ✔ Container lab6-php-app-1        Removed                                                                                                                                                                        3.4s
 ✔ Container lab6-mysql-1          Removed                                                                                                                                                                        0.9s
 ✔ Volume lab6_node-modules        Removed                                                                                                                                                                        0.0s
 ✔ Volume lab6_frontend-dist       Removed                                                                                                                                                                        0.0s
 ✔ Network lab6_back               Removed                                                                                                                                                                        0.2s
 ... 4 more                                                                                                                                                                                                           
PS C:\Users\andri\in-progress\virtual_container\lab6> docker image rm lab6-python-app
Untagged: lab6-python-app:latest
Deleted: sha256:aa20f83d933145f4c939671007eb66aeaee88ac1c85d5862333b87f1b211d509
PS C:\Users\andri\in-progress\virtual_container\lab6> docker compose ps --all
NAME      IMAGE     COMMAND   SERVICE   CREATED   STATUS    PORTS
PS C:\Users\andri\in-progress\virtual_container\lab6> docker volume ls --filter label=com.docker.compose.project=lab6
DRIVER    VOLUME NAME