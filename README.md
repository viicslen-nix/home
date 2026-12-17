<div align="center">

# home

**Portable home-manager shell modules: one terminal setup for every machine, the phone included.**

[![Nix flake](https://img.shields.io/badge/Nix-flake-5277C3?style=flat-square&logo=nixos&logoColor=white)](https://nixos.wiki/wiki/Flakes)
[![Home Manager](https://img.shields.io/badge/Home_Manager-modules-41439A?style=flat-square)](https://github.com/nix-community/home-manager)
[![nixpkgs unstable](https://img.shields.io/badge/nixpkgs-unstable-5277C3?style=flat-square&logo=nixos&logoColor=white)](https://github.com/NixOS/nixpkgs/tree/nixos-unstable)
[![treefmt](https://img.shields.io/badge/lint-deadnix_·_statix_·_alejandra-41439A?style=flat-square)](https://github.com/numtide/treefmt-nix)

</div>

The shell, prompt, multiplexer and VCS config, written once and imported by
both [viicslen-nix/nixos](https://github.com/viicslen-nix/nixos) and the
nix-on-droid phone config
([viicslen-nix/android](https://github.com/viicslen-nix/android)).

## Use it

```nix
{
  inputs.home = {
    url = "github:viicslen-nix/home";
    inputs.nixpkgs.follows = "nixpkgs";
  };
  # home-manager:
  imports = [inputs.home.homeManagerModules.default];
}
```

`default` imports every module, or take one as `homeManagerModules.<name>`.
Each is on once imported; turn one off with `modules.programs.<name>.enable = false`.
Plugins (fzf-tab, nu_scripts, the tmux themes, jj-starship, hunk) come from
this flake's inputs, so you declare none of them.

## What's in it

| Module | Provides |
| --- | --- |
| `zsh` | oh-my-zsh, autosuggestions, highlighting, [fzf-tab](https://github.com/Aloxaf/fzf-tab) |
| `bash` | History settings |
| `nushell` | Config, nix completions, `docker`/`podman` table wrappers |
| `tmux` | `C-Space` prefix, vi keys, Tokyo Night, 1Password picker, tmuxinator |
| `starship` | Prompt with jj-starship; repo name at a worktree's root |
| `atuin` | History with workspaces, vim keymap |
| `git`, `gh` | Identity, ssh signing, aliases; gh as credential helper, gh-stack |
| `jujutsu` | jj with lazyjj, mergiraf, meld |
| `hunk` | [hunk](https://github.com/modem-dev/hunk) as git's diff viewer |
| `ssh`, `btop` | Control sockets; vim keys |
| `profile` | Shared aliases, fzf/zoxide/direnv, `EDITOR=nvim`, XDG dirs, commit identity |

## Options

Under `modules.programs`:

| Option | Default | |
| --- | --- | --- |
| `shellProfile.{name,email}` | the author | Commit identity for git and jj |
| `shellProfile.signingKey` | bundled public key | `null` without the private key |
| `shellProfile.githubUser` | `"viicslen"` | gh's `hosts.yml`; `null` leaves it to `gh auth login` |
| `jujutsu.meld` | `true` | Off without a display |
| `nushell.enableContainerIntegration` | `true` | The `docker`/`podman` wrappers |
| `nushell.extraConfig` | `""` | Appended to the bundled config |
| `git.jetbrainIntegration.enable` | `false` | A JetBrains IDE as git's diff/merge tool |

## Working on it

```sh
nix fmt            # deadnix, statix, alejandra
nix flake check    # formatting + statix
```

A new module goes in `modules/<name>/` and the `programs` list in
`flake.nix`. A pushed change reaches the phone with `just update-input home`
in viicslen-nix/android. [`AGENTS.md`](AGENTS.md) holds the rules, and
[`docs/context/`](docs/context/README.md) explains why it is built this way.
