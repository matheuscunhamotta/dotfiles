## Setup Instructions

You can either run the default setup automatically with the bootstrap script, or follow the manual steps below.

### Option 1: Use the bootstrap script (recommended)

```sh
./scripts/bootstrap.sh
```

This will:
- Ensure Ansible is installed
- Run the Ansible playbook to install core CLI tools (`stow`, `git`, `neovim`, `tmux`, `fzf`, `ripgrep`, `fd`, `bat`, `podman`, `jq`, `zoxide`, `delta`, `tree`, `vim`)
- Stow all packages into `$HOME`, resolving conflicts automatically

### Option 2: Manual setup

1. **Run the default Ansible playbook (core packages only):**
	```sh
	ansible-playbook ansible/playbook.yml -K
	```

2. **Optional: Install additional tools using Targeted Tags:**
   The playbook uses Ansible `never` tags to keep optional developer tools modular. You can run targeted installs for specific tools:

   * **GitHub CLI (`gh`)**:
     ```sh
     ansible-playbook ansible/playbook.yml --tags gh -K
     ```
   * **Docker Suite** (`docker-ce`, `docker-compose-plugin`, etc.):
     ```sh
     ansible-playbook ansible/playbook.yml --tags docker -K
     ```
   * **Terraform**:
     ```sh
     ansible-playbook ansible/playbook.yml --tags terraform -K
     ```
   * **Google Cloud CLI**:
     ```sh
     ansible-playbook ansible/playbook.yml --tags gcloud -K
     ```
   * **All Extra Developer Tools** (Terraform, GCloud, GitHub CLI):
     ```sh
     ansible-playbook ansible/playbook.yml --tags extra -K
     ```

3. **Stow packages:**
	```sh
	stow --no-folding -d stow -t ~ <package name>
	```
	- Example: `stow --no-folding -d stow -t ~ vim`

4. **If stow refuses to create symlinks due to conflicts:**
	- `git stash -u` # [Optional] Stash working directory changes, if any.
	- `stow --adopt --no-folding -d stow -t ~ <package name>` # Adopt upstream files.
	- `git restore .` # Restore local files.
	- `stow --no-folding -d stow -t ~ <package name>` # Try to stow again.
	- `git stash pop` # [Optional] Restore stashed changes.

## Shell Features

| Keys / command | Action |
|---|---|
| `Ctrl-R` | Search history (last 5,000 commands) |
| `Ctrl-T` | Insert a file path, with preview |
| `Alt-C` | `cd` into a subdirectory, with tree preview |
| `**<Tab>` | Fuzzy completion, e.g. `vim **<Tab>` |
| `rgf <text>` | Search file contents, open the match in Neovim |
| `gsw` | Switch git branch, with log preview |
| `z <name>` | Jump to a visited directory (zoxide) |
| `bat <file>` | View a file with highlighting (`cat` is unchanged) |
| `lt` | `tree` without gitignored files |

Git shows diffs with `delta` when installed (`n`/`N` jumps between files). tmux renumbers windows when one closes. In AI agent shells, tmux autostart and paging are off.

## License

MIT License.
