uclalib.anubis
=========

Installs and configures Anubis for UCLA Library hosts

Role Variables
--------------

- `anubis_bind_port`: Port Anubis should listen on\
  Default: "9000"
- `anubis_difficulty`: How agressive Anubis should be with challenges\
  Default: "4"
- `anubis_domains:`: List of domains Anubis should repond to\
  Default: Hosts's FQDN
- `anubis_metrics_bind_port`: POrt Anubis metric server should listen on\
  Default: "9001"
- `anubis_target`: URL Anubis should cal back to upon successful challenge\
  Default: "http://localhost:3001"

License
-------

BSD 3-Clause "New" or "Revised" License
