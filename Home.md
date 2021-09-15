This is just to remind me of all the commands on what to do in nix


Clear cache

```bash
sudo nix-collect-garbage -d
```

Update flake packages

```bash
nix flake lock --update-input nixpkgs
```

Run package without permanent installing

```bash
nix run nixpkgs#<pkg>
```