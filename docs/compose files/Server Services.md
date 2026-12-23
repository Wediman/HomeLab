## File tree
```
~
├── adguard/
│   └── compose.yml
├── caddy/
│   ├── Caddyfile
│   └── compose.yml
├── crowdsec/
│   └── docker-compose.yml
├── diun/
│   └── docker-compose.yml
├── loki/
│   └── compose.yml
├── monitoring/
│   └── docker-compose.yml
├── open-webui/
│   └── compose.yaml
├── portainer/
│   └── compose.yaml
└── vaultwarden/
    └── compose.yaml

```

## Docker 

*Caddy*
`````yaml
services:
  caddy:
    image: caddy:2
    container_name: caddy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - ./data:/data
      - ./config:/config
    networks:
      - proxy

networks:
  proxy:
    external: true
`````

*CaddyFile*
```
vault.example.com {
    tls internal
    encode zstd gzip
    reverse_proxy vaultwarden:80
}

portainer.example.com {
    tls internal
    reverse_proxy https://portainer:9443 {
        transport http {
            tls_insecure_skip_verify
        }
    }
}

grafana.example.com {
    tls internal
    reverse_proxy grafana:3000
}

adguard.example.com {
    reverse_proxy adguardhome:80
}

ai.example.com {
   tls internal
   encode zstd gzip
   reverse_proxy open-webui:8080
}
```

*Adguard Home*
`````yaml
services:
  adguardhome:
    image: adguard/adguardhome:v0.107.78
    container_name: adguardhome
    restart: unless-stopped
    ports:
      - "53:53/tcp"
      - "53:53/udp"
    volumes:
      - ./work:/opt/adguardhome/work
      - ./conf:/opt/adguardhome/conf
    networks:
      - default
      - proxy

networks:
  proxy:
    external: true
`````

*Crowdsec*
`````yaml
services:
  crowdsec:
    image: crowdsecurity/crowdsec:latest
    container_name: crowdsec
    restart: unless-stopped
    env_file: .env
    environment:
      TZ: America/Chicago
      COLLECTIONS: "crowdsecurity/linux crowdsecurity/sshd"
    ports:
      - "127.0.0.1:8081:8080"
    volumes:
      - ./config:/etc/crowdsec
      - ./data:/var/lib/crowdsec/data
      - ./acquis.yaml:/etc/crowdsec/acquis.yaml:ro
      - /var/log/auth.log:/var/log/auth.log:ro
    mem_limit: 384m
`````

*Diun Compose.yaml*
`````yaml
services:
  diun:
    image: crazymax/diun:latest
    container_name: diun
    command: serve
    restart: unless-stopped
    env_file: .env
    environment:
      - TZ=America/Chicago
      - LOG_LEVEL=info
      - DIUN_WATCH_SCHEDULE=0 8 * * *
      - DIUN_WATCH_JITTER=30s
      - DIUN_PROVIDERS_DOCKER=true
      - DIUN_PROVIDERS_DOCKER_WATCHBYDEFAULT=true
    volumes:
      - ./data:/data
      - /var/run/docker.sock:/var/run/docker.sock:ro
`````

*Loki*
`````yaml
services:
  loki:
    image: grafana/loki:latest
    command: -config.file=/etc/loki/config.yaml
    volumes:
      - ./loki-config.yaml:/etc/loki/config.yaml:ro
      - /mnt/storage/loki:/loki
    networks: [monitoring]
    restart: unless-stopped

  alloy:
    image: grafana/alloy:latest
    command: run /etc/alloy/config.alloy
    volumes:
      - ./alloy/config.alloy:/etc/alloy/config.alloy:ro
      - /var/log/auth.log:/var/log/auth.log:ro
    ports:
      - "192.0.2.22:1514:1514/udp"
    networks: [monitoring]
    restart: unless-stopped

networks:
  monitoring:
    external: true
    name: monitoring_monitoring
`````

*Monitoring compose.yaml*
`````yaml
services:
  prometheus:
    image: prom/prometheus:latest
    restart: unless-stopped
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --storage.tsdb.retention.time=30d
      - --storage.tsdb.retention.size=5GB
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - ./prometheus/alerts.yml:/etc/prometheus/alerts.yml:ro
      - prom-data:/prometheus
    mem_limit: 512m
    networks: [monitoring]
  alertmanager:
    image: prom/alertmanager:latest
    restart: unless-stopped
    volumes:
      - ./alertmanager/alertmanager.yml:/etc/alertmanager/alertmanager.yml:ro
      - am-data:/alertmanager
    mem_limit: 128m
    networks: [monitoring]
  grafana:
    image: grafana/grafana:latest
    restart: unless-stopped
    environment:
      GF_SECURITY_ADMIN_PASSWORD: <REDACTED>
      GF_USERS_ALLOW_SIGN_UP: "false"
    volumes:
      - grafana-data:/var/lib/grafana
    mem_limit: 256m
    networks: [monitoring, proxy]
  node-exporter:
    image: prom/node-exporter:latest
    restart: unless-stopped
    pid: host
    command: ['--path.rootfs=/host']
    volumes:
      - /:/host:ro,rslave
    mem_limit: 64m
    networks: [monitoring]
  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    restart: unless-stopped
    command: ['--housekeeping_interval=30s', '--docker_only=true']
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    mem_limit: 256m
    networks: [monitoring]
volumes:
  prom-data:
  am-data:
  grafana-data:
networks:
  monitoring:
  proxy:
    external: true
`````

*Open WebUI*
`````yaml
services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    restart: unless-stopped
    ports:
      - "127.0.0.1:3001:8080"
    environment:
      - OLLAMA_BASE_URL=<REDACTED>
      - WEBUI_SECRET_KEY=<REDACTED>
    volumes:
      - /mnt/storage/open-webui:/app/backend/data
    networks:
      -  proxy

networks:
  proxy:
    external: true
`````

*Portainer*
`````yaml
services:
  portainer:
    image: portainer/portainer-ce:lts
    container_name: portainer
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./data:/data
    networks:
      - proxy

networks:
  proxy:
    external: true
`````

*Vaultwarden*
`````yaml
services:
  vaultwarden:
    image: vaultwarden/server:latest
    container_name: vaultwarden
    restart: unless-stopped
    environment:
      DOMAIN: "https://vault.example.com"
      SIGNUPS_ALLOWED: "false"
    volumes:
      - ./data:/data
    networks:
      - proxy

networks:
  proxy:
    external: true
`````
