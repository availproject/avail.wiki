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
