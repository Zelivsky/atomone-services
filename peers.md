# AtomOne Peers

Last updated: 2026-12-10 12:00 UTC | Height: 11,652,321 | Verified: 18/45

## How we collect peers

Every 6 hours, peer addresses are gathered from our node and public RPCs.
Each peer is then TCP-probed to confirm it is actually reachable.
Only peers that pass this check are included in the list below.

## Adding peers to your node

```bash
PEERS="ad83e79bfc8cc23f8ebfb2dab72e2b5cc55d410d@144.76.74.73:14556,752bb5f1c914c5294e0844ddc908548115c1052c@65.108.236.5:14556,c40179b03eb9bba3d7316d4056b3ada6203f28b9@65.108.226.232:30656,e1b45d91cd21b7e7aa4c9bb2ca3a981def216140@152.53.0.56:26656,dc92e7b8ed2aafc34c400405916569aad0d990f3@169.155.44.68:26656,477865a63ed04b5afed717b48a08501da6609a6c@65.108.237.96:27656,043d4f2626baa9d4711626229e6d55e7f967d0c6@95.217.78.121:26356,e726816f42831689eab9378d5d577f1d06d25716@169.155.46.27:26656,e1b058e5cfa2b836ddaa496b10911da62dcf182e@164.152.161.227:26656,883d672fad793dd87764cd578aa07f390ab500e3@169.155.46.203:26656,6746aa45eeedea6c639f4dd3ad2dc02c092677bd@136.243.95.31:30656,c5924524e9d4e51ebe338756117d9472b2739964@157.180.52.245:14656,b4a148414042d784478e0170fe7de4542a42899d@185.16.39.177:26656,d3adcf9eee8665ee2d3108f721b3613cdd18c3a3@23.227.223.49:26656,522826623d65d27ef3f7db8a5259d003be5a93d3@65.108.229.19:26666,8dd6fcb85f8329daa1fdad788aca7d3fc6174bf2@176.9.3.249:24656,0b209dd07b07e4754b8763a2cde80eb02a87bee5@65.109.97.51:26656,f19d9e0f8d48119aa4cafde65de923ae2c29181a@65.109.35.107:61656"

# Edit config.toml
sed -i.bak -e "s/^persistent_peers = .*/persistent_peers = \"$PEERS\"/" $HOME/.atomone/config/config.toml

# Restart node
sudo systemctl restart atomoned
```
