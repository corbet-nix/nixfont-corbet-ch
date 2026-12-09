# nixfont

`nixfont` declares fonts as a shared concern: which font families a machine installs, and what
fontconfig's generic names (`sans-serif`, `serif`, `monospace`) resolve to. It is
platform-neutral: one policy module holds the selection and renders the fontconfig fragment, and
two thin backends install or publish it — NixOS via `fonts.packages`, Arch / system-manager by
publishing pacman and AUR package lists for a host reconciler.

Fonts are a dependency of several unrelated concerns (terminal, desktop, documents, printing) and
belong to none of them, so this repository is one of the family of about 65 `nix*` repositories
that each own a single concern of a NixOS fleet. Its flake takes no family repository as an
input.

## What it does

- **Selects families by group** from the catalogue in `lib/fonts.nix`: `ui`, `mono`, `document`
  and `coverage`.
- **Maps each catalogue key to a platform package name.** Every entry carries an Arch package
  name (`arch`), a nixpkgs attribute path (`nixpkgs`, possibly `null`), an `aur` flag where the
  Arch package lives in the AUR, and optionally the fontconfig family names it provides
  (`families`).
- **Generates fontconfig XML.** For each non-null `defaults.*` value it emits a `<prefer>` alias;
  a non-null `defaults.emoji` is added as an `<accept>` fallback to the sans-serif, serif and
  monospace aliases.
- **Detects defaults nothing selected provides.** `defaults.*` values that do not match a known
  family name of any selected entry are reported through `nixfont.unmatchedDefaults`, which both
  backends add to their `warnings`.
- **Suppresses Arch package conflicts.** `nixfont.archProvidedElsewhere` (plus the catalogue's own
  `providesInstead` data) removes package names from the published lists while the family stays
  selected.

## Options

All options live under `nixfont` in `modules/nixfont.nix`.

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixfont.ui` | list of enum values from the catalogue's `ui` group | `[]` | Interface fonts to install. |
| `nixfont.mono` | list of enum values from the catalogue's `mono` group | `[]` | Monospace / terminal fonts to install. |
| `nixfont.document` | list of enum values from the catalogue's `document` group | `[]` | Document and print-compatibility fonts to install. |
| `nixfont.coverage` | list of enum values from the catalogue's `coverage` group | `[]` | Unicode-coverage fonts to install. |
| `nixfont.defaults.sans` | `null` or string | `null` | Family name that `sans-serif` resolves to. |
| `nixfont.defaults.serif` | `null` or string | `null` | Family name that `serif` resolves to. |
| `nixfont.defaults.monospace` | `null` or string | `null` | Family name that `monospace` resolves to. |
| `nixfont.defaults.emoji` | `null` or string | `null` | Family added as an `<accept>` fallback to every generic alias. |
| `nixfont.fontconfig` | `lines` | computed, read-only | The generated fontconfig XML fragment. |
| `nixfont.selected` | list of attribute sets | computed, read-only | Resolved catalogue entries for every selected key. |
| `nixfont.selectedFamilies` | list of strings | computed, read-only | Deduplicated `families` names of the selected entries. |
| `nixfont.unmatchedDefaults` | list of strings | computed, read-only | One warning string per `defaults.*` value that no selected entry provides. |
| `nixfont.archPackages` | list of strings | computed, read-only | Selected, non-AUR pacman package names. |
| `nixfont.aurPackages` | list of strings | computed, read-only | Selected AUR package names, kept separate from `archPackages`. |
| `nixfont.archProvidedElsewhere` | attribute set of strings | `{}` | Pacman package names provided by another package, each mapped to the reason; removed from the Arch lists. |
| `nixfont.unavailableOnNixos` | list of strings | computed, read-only | Selected package names whose catalogue entry has no nixpkgs equivalent. |

`archPackages` and `aurPackages` omit any package named in `archProvidedElsewhere` or in a selected
entry's `providesInstead` list; the corresponding entries remain in `selected`.

## Catalogue

`lib/fonts.nix` exports four groups. Selection values are the keys below.

| Group | Keys |
|---|---|
| `ui` | `inter`, `cantarell`, `geist`, `source-sans`, `typewolf` |
| `mono` | `geist-mono`, `meslo-nerd`, `geist-mono-nerd`, `awesome-terminal`, `source-code-pro`, `jetbrains-mono-nerd`, `font-awesome` |
| `document` | `liberation`, `ms-core`, `gsfonts`, `dejavu`, `archivo`, `source-serif`, `bitstream-vera` |
| `coverage` | `noto`, `noto-cjk`, `noto-emoji`, `noto-extra` |

## Usage

### NixOS

```nix
# flake.nix (consumer side)
{
  inputs.nixfont.url = "git+https://git.corbet.ch/corbet-nix/nixfont-corbet-ch?allRefs=1";

  outputs = { self, nixpkgs, nixfont, ... }: {
    nixosConfigurations.host-a = nixpkgs.lib.nixosSystem {
      modules = [ nixfont.nixosModules.default ./configuration.nix ];
    };
  };
}
```

```nix
# configuration.nix (NixOS)
nixfont.ui = [ "inter" ];
nixfont.mono = [ "geist-mono" ];
nixfont.defaults.sans = "Inter";
nixfont.defaults.monospace = "Geist Mono";
```

The NixOS backend installs the selected packages through `fonts.packages` and contributes the
generated fragment through `fonts.fontconfig.confPackages` as
`etc/fonts/conf.d/50-nixfont.conf`. It adds warnings for unavailable nixpkgs attributes, for
catalogue entries whose nixpkgs attribute no longer evaluates (a stale mapping), and for
`nixfont.unmatchedDefaults`.

### Arch / system-manager

```nix
{
  imports = [ nixfont.systemManagerModules.default ];

  nixfont.ui = [ "inter" ];
  nixfont.document = [ "liberation" ];
  nixfont.defaults.sans = "Inter";

  nixarch.packages.pacman = config.nixfont.archPackages;
  nixarch.packages.aur = config.nixfont.aurPackages;
}
```

The Arch backend installs nothing itself. It writes the fragment to
`environment.etc."fonts/conf.d/50-nixfont.conf"` and publishes the package lists through the
read-only options; the host's own reconciler consumes them. It also adds
`nixfont.unmatchedDefaults` to `warnings`.

## Flake outputs

| Output | Provides |
|---|---|
| `nixosModules.nixfont` | Policy module: selection, resolution and fontconfig emission (`modules/nixfont.nix`). |
| `nixosModules.default`, `nixosModules.install` | NixOS backend (`modules/nixos.nix`). |
| `systemManagerModules.nixfont`, `systemManagerModules.default` | Arch / system-manager backend (`modules/arch.nix`). |
| `lib.catalogue` | The catalogue from `lib/fonts.nix` (`ui`, `mono`, `document`, `coverage`). |
| `checks.<system>` | Eval-time checks from `checks/default.nix` for `x86_64-linux` and `aarch64-linux`. |
| `formatter.<system>` | `nixfmt-rfc-style`. |

The flake's only input is `nixpkgs` (`nixos-unstable`), used to evaluate `checks` and
`formatter`; the modules themselves take `pkgs` from the consumer.

## Checks and tests

`checks.<system>` evaluates `modules/nixfont.nix` with `lib.evalModules` and inspects the rendered
`config.nixfont` values. The checks are assertions in `checks/default.nix`; a failure throws during
evaluation. If all pass, the output `checks.<system>.eval-checks` is a derivation whose
`passedCount` forces every assertion. The checks are:

| Check | Verifies |
|---|---|
| `nixpkgs-names/every-non-null-catalogue-attribute-resolves` | Every non-null `nixpkgs` path in `lib/fonts.nix` exists and can be forced. |
| `typewolf-selected/adobe-source-sans-suppressed` | `adobe-source-sans-fonts` is absent from `archPackages` when `typewolf` is selected. |
| `typewolf-selected/adobe-source-serif-suppressed` | `adobe-source-serif-fonts` is absent from `archPackages` when `typewolf` is selected. |
| `typewolf-selected/bundle-itself-lands-in-aur-packages` | `ttf-google-fonts-typewolf` appears in `aurPackages`. |
| `typewolf-selected/families-stay-selected-despite-package-suppression` | The Adobe entries remain in `selected`. |
| `typewolf-not-selected/adobe-source-sans-present` | `adobe-source-sans-fonts` is present when `typewolf` is not selected. |
| `typewolf-not-selected/adobe-source-serif-present` | `adobe-source-serif-fonts` is present when `typewolf` is not selected. |
| `archProvidedElsewhere/manual-escape-hatch-still-suppresses` | A name listed in `archProvidedElsewhere` is removed from `archPackages`. |
| `archProvidedElsewhere/baseline-without-override-keeps-it` | The same name is present without that override. |

The name-resolution check imports `experiments/validate-nixpkgs-names.nix`, which loads the
catalogue, filters entries with a non-null `nixpkgs` path, and reports the paths that do not
resolve. That file can also be evaluated on its own with
`nix-instantiate --eval --strict experiments/validate-nixpkgs-names.nix -A missing`.

Run the suite with `nix flake check`. The checks are evaluation-only and build no VM; the
`eval-checks` derivation is a trivial `runCommand` that records the number of passed assertions.

CI selects checks through `.ci/ccid.toml`. The `verify` job runs `native` and `list` on push to
`main`, on pull requests and on manual dispatch, using `.ci/run-cached.sh`. The `heavy` job runs
`all-systems` on manual dispatch only.

## Family integration

`flake.nix` has exactly one input, `nixpkgs`, and it is used only to evaluate `checks` and
`formatter`. This repository declares no `nix*` family repository as an input, and no sibling
`nix*` repository lists this one as an input. A consumer wires the two backends into its own
configuration, as shown above; the Arch example feeds `nixarch.packages.pacman` and
`nixarch.packages.aur` from this module's read-only options.

## Repository layout

| Path | Purpose |
|---|---|
| `flake.nix` | Outputs: the policy and backend modules, `lib.catalogue`, `checks` and `formatter`. |
| `modules/nixfont.nix` | Policy module: options, selection resolution, warnings and fontconfig emission. |
| `modules/nixos.nix` | NixOS backend. |
| `modules/arch.nix` | Arch / system-manager backend. |
| `lib/fonts.nix` | Font catalogue: one entry per selectable family with platform package names and optional family names. |
| `checks/default.nix` | Eval-time checks. |
| `experiments/validate-nixpkgs-names.nix` | Validator for the catalogue's nixpkgs attribute paths. |
| `.ci/` | CI job and check selection. |

## Licence

Outbound licence is `MIT OR Apache-2.0`. See `LICENSE-MIT` and `LICENSE-APACHE`; every source file carries `SPDX-License-Identifier: MIT OR Apache-2.0`.
