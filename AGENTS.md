- macOS stays on Zsh. Keep its Zsh startup files and login shell intact during
  the Bash migration. Deploy Bash only on CachyOS.
- For managed Bash changes, run `./scripts/check.sh` with Bash 5 or newer.
- Before deploying with GNU Stow, run the deployment command with `--simulate`
  first. Stop on conflicts and report them; do not use `--adopt` or overwrite
  unmanaged files automatically.
