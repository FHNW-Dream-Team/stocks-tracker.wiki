The server uses `Docker` to run the application. By creating the file the template below and running `docker-compose up` (or `docker-compose up -d` for running in the background), the server can be started. It might need to be restarted once, as the application starts quickly, even before the database is fully ready.

`docker-compose.yml`
```yaml
    version: "3.2"

    services:
      db:
        image: mariadb
        command:
          - --character-set-server=utf8mb4
          - --collation-server=utf8mb4_unicode_ci
        healthcheck:
          test: ["CMD", "mysqladmin", "ping"]
          interval: 10s
          timeout: 5s
          retries: 3
        networks:
          - internal
        volumes:
          - ./database:/var/lib/mysql
        environment:
          MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
          MYSQL_USER: ${DB_USERNAME}
          MYSQL_PASSWORD: ${DB_PASSWORD}
          MYSQL_DATABASE: ${DB_DATABASE}

      phpmyadmin:
        image: phpmyadmin/phpmyadmin
        depends_on:
          - db
        networks:
          - internal
          - traefik_proxy
        dns:
          - 1.1.1.1
          - 1.0.0.1
        environment:
          UPLOAD_LIMIT: 100M
        labels:
          - traefik.enable=true

          - traefik.http.routers.stocksTrackerPhpmyadmin0.entrypoints=http
          - traefik.http.routers.stocksTrackerPhpmyadmin0.rule=Host(`${PHPMYADMIN_URL}`)
          - traefik.http.routers.stocksTrackerPhpmyadmin0.middlewares=to_https

          - traefik.http.routers.stocksTrackerPhpmyadmin.entrypoints=https
          - traefik.http.routers.stocksTrackerPhpmyadmin.rule=Host(`${PHPMYADMIN_URL}`)
          - traefik.http.routers.stocksTrackerPhpmyadmin.tls=true
          - traefik.http.routers.stocksTrackerPhpmyadmin.tls.certresolver=le

      api:
        image: d3strukt0r/fhnw-stocks-tracker-api
        depends_on:
          - db
        networks:
          - internal
          - traefik_proxy
        dns:
          - 1.1.1.1
          - 1.0.0.1
        environment:
          # https://stackoverflow.com/questions/46057625/externalising-spring-boot-properties-when-deploying-to-docker
          # https://howtodoinjava.com/spring-boot2/datasource-configuration/
          SPRING_APPLICATION_JSON: '{
            "spring.datasource.url": "jdbc:mysql://db:3306/${DB_DATABASE}",
            "spring.datasource.username": "${DB_USERNAME}",
            "spring.datasource.password": "${DB_PASSWORD}",
            "spring.datasource.driver-class-name": "com.mysql.cj.jdbc.Driver",
            "spring.jpa.database-platform": "org.hibernate.dialect.MySQL5InnoDBDialect",
            "spring.jpa.hibernate.ddl-auto": "update",
            "security.token.secret": "${API_TOKEN_SECRET}",
            "server.forward-headers-strategy": "NATIVE",
            "server.port": 8080
          }'
        labels:
          - traefik.enable=true

          - traefik.http.services.stocks-tracker.loadbalancer.server.port=8080

          - traefik.http.routers.stocksTrackerApi0.entrypoints=http
          - traefik.http.routers.stocksTrackerApi0.rule=Host(`${API_URL}`)
          - traefik.http.routers.stocksTrackerApi0.middlewares=to_https

          - traefik.http.routers.stocksTrackerApi.entrypoints=https
          - traefik.http.routers.stocksTrackerApi.rule=Host(`${API_URL}`)
          - traefik.http.routers.stocksTrackerApi.tls=true
          - traefik.http.routers.stocksTrackerApi.tls.certresolver=le

      client:
        image: d3strukt0r/fhnw-stocks-tracker-client
        depends_on:
          - api
        networks:
          - internal
          - traefik_proxy
        labels:
          - traefik.enable=true

          - traefik.http.routers.stocksTracker0.entrypoints=http
          - traefik.http.routers.stocksTracker0.rule=Host(`${CLIENT_URL}`)
          - traefik.http.routers.stocksTracker0.middlewares=to_https

          - traefik.http.routers.stocksTracker.entrypoints=https
          - traefik.http.routers.stocksTracker.rule=Host(`${CLIENT_URL}`)
          - traefik.http.routers.stocksTracker.tls=true
          - traefik.http.routers.stocksTracker.tls.certresolver=le

    networks:
      internal:
        external: false
      traefik_proxy:
        external: true
```

`.env`
```ini
DB_ROOT_PASSWORD=
DB_USERNAME=
DB_PASSWORD=
DB_DATABASE=

PHPMYADMIN_URL=
API_URL=
CLIENT_URL=

API_TOKEN_SECRET=
```