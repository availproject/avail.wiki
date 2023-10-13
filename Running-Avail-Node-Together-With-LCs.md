# Running Avail Node Together With LCs
This is a complete guide on how to setup a network of one Node, one Boostrap LC Node and two LC nodes.
## Manually

```bash
# All our repos will be stored inside the work directory
mkdir work && cd work
# Cloning and building Node, LC, Bootstrap LC
git clone https://github.com/availproject/avail.git node && cd node && git checkout v1.7.2 && cargo build --release && cd ./.. \
git clone https://github.com/availproject/avail-light.git light && cd light && git checkout v1.7.2 && cargo build --release && cd ./.. \
git clone https://github.com/availproject/avail-light-bootstrap.git boostrap && cd boostrap && git checkout v0.0.1 && cargo build --release && cd ./..
```

Create 4 terminal windows. Make sure that the current directory for these terminals is set to our`work`

### Terminal 1: Node
```bash
cd node && ./target/release/data-avail --dev
```
> Once the Node is running, wait for it to finalize the first block before continuing with this guide

### Terminal 2: Bootstrap LC
```bash
cd boostrap

# This is one single command, make sure you copy everything
cat << EOF >> myconfig.yaml
http_server_host = '127.0.0.1'
http_server_port = 7700
log_level = 'INFO'
log_format_json = false
port = 37000
identify_protocol = '/avail_kad/id/1.0.0'
identify_agent = 'avail-light-client/rust-client'
autonat_only_global_ips = false
kad_connection_idle_timeout = 30
kad_query_timeout = 60
bootstrap_period = 300
ot_collector_endpoint = 'http://otelcollector.avail.tools:4317'
metrics_network_dump_interval = 360
secret_key = { seed="light-bootstrap" }
EOF

./target/release/avail-light --config myconfig.yaml


```


```bash

```