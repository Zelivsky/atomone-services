# AtomOne Peers

Last updated: 2026-12-12 06:00 UTC | Height: 11,678,475 | Verified: 17/37

## How we collect peers

Every 6 hours, peer addresses are gathered from our node and public RPCs.
Each peer is then TCP-probed to confirm it is actually reachable.
Only peers that pass this check are included in the list below.

## Adding peers to your node

```bash
PEERS="752bb5f1c914c5294e0844ddc908548115c1052c@65.108.236.5:14556,f19d9e0f8d48119aa4cafde65de923ae2c29181a@65.109.35.107:61656,c40179b03eb9bba3d7316d4056b3ada6203f28b9@65.108.226.232:30656,11c331c2c1c95b9f1bf33814d5f8871913b79492@207.244.249.192:26656,c5924524e9d4e51ebe338756117d9472b2739964@157.180.52.245:14656,6746aa45eeedea6c639f4dd3ad2dc02c092677bd@136.243.95.31:30656,ad83e79bfc8cc23f8ebfb2dab72e2b5cc55d410d@144.76.74.73:14556,d3adcf9eee8665ee2d3108f721b3613cdd18c3a3@23.227.223.49:26656,477865a63ed04b5afed717b48a08501da6609a6c@65.108.237.96:27656,883d672fad793dd87764cd578aa07f390ab500e3@169.155.46.203:26656,e1b058e5cfa2b836ddaa496b10911da62dcf182e@164.152.161.227:26656,e1b45d91cd21b7e7aa4c9bb2ca3a981def216140@152.53.0.56:26656,2633ca24776531e8c6a948a6a0d56a83bda02354@atomone-mainnet-peer.oshvank.xyz:55656,e726816f42831689eab9378d5d577f1d06d25716@169.155.46.27:26656,6ec1488c456256ad56946ccd4c5adb8c5c433f63@5.9.95.101:30656,a823e54691a430d5b000c19b43f468be9841c581@149.86.227.232:12656,7e804bdafb01244cbe82c96e768d88238603e1da@144.76.29.90:61156"

# Edit config.toml
sed -i.bak -e "s/^persistent_peers = .*/persistent_peers = \"$PEERS\"/" $HOME/.atomone/config/config.toml

# Restart node
sudo systemctl restart atomoned
```
