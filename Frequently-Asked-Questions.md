**Q: Why am I getting only 1-2H/s?**

A: This is normal. Due to the design of the algorithm, all miners get around the same hash rate.

**Q: Will there be a GUI wallet?**

A: It's planned, but only after fixing issues with the core code.

**Q: What is this message?**

```
No incoming connections - check firewalls/routers allow port 21149
```

A: It's a warning that says nobody can connect to your node. It is normal.

**Q: What is this message?**

```
WARNING: no two valid UnprllPulse DNS checkpoint records were received
```

A: That shows up because DNS checkpoints haven't been enabled as of now. It is normal.

**Q: I've found a block, but my wallet doesn't show it**

A: This is a known issue, try to restore the wallet from your mnemonic seed using `--restore-deterministic-wallet`. That should fix it.

**Q: What is this message when I start my miner?**

```
WARNING: Mining exposes your public spend key, leading to linkability of transactions if not careful.
1) Never use your Mining account address for receiving coins.
2) Run sweep_mined to make mined outputs usable.
3) Sweeping your coins to the Primary account (after running sweep_mined) is recommended.
```

A: Due to the structure of the PoW, a part of your address is attached to each block you mine. Thus, anybody with access to your Mining address can determine how many blocks you have mined.

`sweep_mined` is a command in the CLI wallet that sends your mined money back to you to make them spendable.