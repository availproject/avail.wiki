## New Way (2026)
```
srseed="0xe5be9a5092b81bca64be81d212e7f2f9eba183bb7a90954f7b76361f6edb5c0a"  # SR Secret seed
edseed="0xabf8e5bdbe30c65656c0a3cbd181ff8a56294a69dfedd27982aace4a76909115"  # ED Secret seed
edkey="0x88dc3417d5058ec4b4503e0c12ea1a0a89be200fe98922423d4334014fa6b0ee" # ED Public key (hex)
srkey="0xd43593c715fdd31c61141abd04a99fd6822c8558854ccde39a5684e7a56da27d" # SR Public key (hex)

curl --trace-ascii here.txt http://localhost:9944/ -H "Content-Type:application/json;charset=utf-8" -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"author_insertKey\",\"params\": [\"gran\",\"$edseed\",\"$edkey\"]}"
curl --trace-ascii here.txt http://localhost:9944/ -H "Content-Type:application/json;charset=utf-8" -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"author_insertKey\",\"params\": [\"babe\",\"$srseed\",\"$srkey\"]}"
curl --trace-ascii here.txt http://localhost:9944/ -H "Content-Type:application/json;charset=utf-8" -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"author_insertKey\",\"params\": [\"imon\",\"$srseed\",\"$srkey\"]}"
curl --trace-ascii here.txt http://localhost:9944/ -H "Content-Type:application/json;charset=utf-8" -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"author_insertKey\",\"params\": [\"audi\",\"$srseed\",\"$srkey\"]}"
```

## Old Way (2024)
```
seed="0x4950ed790df3758f7b7d0c8bedd40a1a66965e86c8795d2d4ccb9af03b0a6a81"  // SR Controller Secret seed
edkey="0xaa2b151a5654243384917983c0e6c33a7a6b78214faa1679a1497155d5e838e4" // ED Controller Public key (hex)
srkey="0x2466f10a25d884fade35ee88bc35827464ae0fb4fbfc70b1734b99504a566378" // SR Controller Public key (hex)

curl --trace-ascii here.txt http://localhost:9933 -H "Content-Type:application/json;charset=utf-8" -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"author_insertKey\",\"params\": [\"gran\",\"$seed\",\"$edkey\"]}"
curl --trace-ascii here.txt http://localhost:9933 -H "Content-Type:application/json;charset=utf-8" -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"author_insertKey\",\"params\": [\"babe\",\"$seed\",\"$srkey\"]}"
curl --trace-ascii here.txt http://localhost:9933 -H "Content-Type:application/json;charset=utf-8" -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"author_insertKey\",\"params\": [\"imon\",\"$seed\",\"$srkey\"]}"
curl --trace-ascii here.txt http://localhost:9933 -H "Content-Type:application/json;charset=utf-8" -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"author_insertKey\",\"params\": [\"audi\",\"$seed\",\"$srkey\"]}"
```