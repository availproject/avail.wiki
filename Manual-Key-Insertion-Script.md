## New Way (2026)
```
srseed="0x9a97a54175e8fdb81f411e19be9c267b2bdc80ab3af0bf2b3e0762eb55ab9e66"  # SR Secret seed
edseed="0x9a97a54175e8fdb81f411e19be9c267b2bdc80ab3af0bf2b3e0762eb55ab9e66"  # ED Secret seed
edkey="0x9a97a54175e8fdb81f411e19be9c267b2bdc80ab3af0bf2b3e0762eb55ab9e66" # ED Public key (hex)
srkey="0x9a97a54175e8fdb81f411e19be9c267b2bdc80ab3af0bf2b3e0762eb55ab9e66" # SR Public key (hex)

curl --trace-ascii here.txt http://localhost:9944/ -H "Content-Type:application/json;charset=utf-8" -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"author_insertKey\",\"params\": [\"gran\",\"$edseed\",\"$edkey\"]}"
curl --trace-ascii here.txt http://localhost:9944/ -H "Content-Type:application/json;charset=utf-8" -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"author_insertKey\",\"params\": [\"babe\",\"$srseed\",\"$srkey\"]}"
curl --trace-ascii here.txt http://localhost:9944/ -H "Content-Type:application/json;charset=utf-8" -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"author_insertKey\",\"params\": [\"imon\",\"$srseed\",\"$srkey\"]}"
curl --trace-ascii here.txt http://localhost:9944/ -H "Content-Type:application/json;charset=utf-8" -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"author_insertKey\",\"params\": [\"audi\",\"$srseed\",\"$srkey\"]}"
```

## Old Way (2024)
```
seed="0x9a97a54175e8fdb81f411e19be9c267b2bdc80ab3af0bf2b3e0762eb55ab9e66"  // SR Controller Secret seed
edkey="0x9a97a54175e8fdb81f411e19be9c267b2bdc80ab3af0bf2b3e0762eb55ab9e66" // ED Controller Public key (hex)
srkey="0x9a97a54175e8fdb81f411e19be9c267b2bdc80ab3af0bf2b3e0762eb55ab9e66" // SR Controller Public key (hex)

curl --trace-ascii here.txt http://localhost:9933 -H "Content-Type:application/json;charset=utf-8" -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"author_insertKey\",\"params\": [\"gran\",\"$seed\",\"$edkey\"]}"
curl --trace-ascii here.txt http://localhost:9933 -H "Content-Type:application/json;charset=utf-8" -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"author_insertKey\",\"params\": [\"babe\",\"$seed\",\"$srkey\"]}"
curl --trace-ascii here.txt http://localhost:9933 -H "Content-Type:application/json;charset=utf-8" -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"author_insertKey\",\"params\": [\"imon\",\"$seed\",\"$srkey\"]}"
curl --trace-ascii here.txt http://localhost:9933 -H "Content-Type:application/json;charset=utf-8" -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"author_insertKey\",\"params\": [\"audi\",\"$seed\",\"$srkey\"]}"
```