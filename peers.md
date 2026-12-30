# AtomOne Peers

Last updated: 2026-12-30 12:00 UTC | Height: 11,951,185 | Verified: 15/43

## How we collect peers

Every 6 hours, peer addresses are gathered from our node and public RPCs.
Each peer is then TCP-probed to confirm it is actually reachable.
Only peers that pass this check are included in the list below.

## Adding peers to your node

```bash
PEERS="f19d9e0f8d48119aa4cafde65de923ae2c29181a@65.109.35.107:61656,c40179b03eb9bba3d7316d4056b3ada6203f28b9@65.108.226.232:30656,752bb5f1c914c5294e0844ddc908548115c1052c@65.108.236.5:14556,e1b45d91cd21b7e7aa4c9bb2ca3a981def216140@152.53.0.56:26656,ad83e79bfc8cc23f8ebfb2dab72e2b5cc55d410d@144.76.74.73:14556,bd82019ed603608f9b9c729eef899989c3a87383@65.108.198.182:36656,11c331c2c1c95b9f1bf33814d5f8871913b79492@207.244.249.192:26656,e726816f42831689eab9378d5d577f1d06d25716@169.155.46.27:26656,043d4f2626baa9d4711626229e6d55e7f967d0c6@95.217.78.121:26356,ff06353437266b8f3c6b28b88c3cd8d04c5a1fd1@103.66.181.55:12656,e1b058e5cfa2b836ddaa496b10911da62dcf182e@164.152.161.227:26656,ee1fd53eb73a20d07e82d6626a935e5ad104cde4@135.125.222.121:29956,57e11247cd5c12420c37e68fe3157bc51ca84ca3@78.46.79.242:26756,883d672fad793dd87764cd578aa07f390ab500e3@169.155.46.203:26656,6746aa45eeedea6c639f4dd3ad2dc02c092677bd@136.243.95.31:30656"

# Edit config.toml
sed -i.bak -e "s/^persistent_peers = .*/persistent_peers = \"$PEERS\"/" $HOME/.atomone/config/config.toml

# Restart node
sudo systemctl restart atomoned
```
