# ewm-xim

> The home of this package is <https://codeberg.org/frenzieddoll/ewm-xim>.
> <https://github.com/frenzieddoll/ewm-xim> is a read-only mirror: please
> send issues and pull requests to Codeberg.

An XIM server in Emacs for [EWM](https://codeberg.org/ezemtsov/ewm), so that
Emacs input methods (quail, DDSKK through ewm-skk) reach X clients running
under Xwayland: xterm, GTK 3 apps with `GTK_IM_MODULE=xim`, Steam, Wine and
Proton games.  Ported from EXWM's `exwm-xim.el`.

Wayland clients get Emacs input methods from EWM itself over text-input-v3.
X clients never see that protocol, so this package answers them over XIM and
feeds their keys through the same relay (`ewm-im`).

## Requirements

- EWM with the `ewm-im` relay (EWM PR #269, branch `text-input-seam`, until
  it is merged).
- [XELB](https://github.com/emacs-exwm/xelb) 0.23 or later.

EWM is not in `Package-Requires`: it is in no package archive, and many
install it outside package.el (Nix, a distribution package).  package.el
would then refuse to activate this package.

## Setup

```elisp
(leaf ewm-xim
  :vc (:url "https://codeberg.org/frenzieddoll/ewm-xim")
  :after ewm
  :require t
  :config (ewm-xim-mode 1))
```

Start X clients with `XMODIFIERS=@im=ewm-xim` (for example, export it in the
script that starts EWM).  GTK 3 picks XIM by itself in the ja, ko, zh and th
locales; elsewhere it also needs `GTK_IM_MODULE=xim`.  Do not set
`GTK_IM_MODULE=xim` globally: Wayland GTK apps would break.

## Known issues

- `korean-hangul` loses the syllables it finishes: only the key that ends
  them (a space, say) reaches the client.  That method inserts what it
  finishes into the buffer instead of returning it, and the `ewm-im` relay
  commits only what an input method returns.  Wayland clients are hit the
  same way; it is not specific to XIM.  Seen with EWM `text-input-seam`
  f08d907.

## Tests

The tests start a private Xvfb, and load the module stubs from an EWM source
tree named by `EWM_DIR`:

```sh
EWM_DIR=~/src/ewm emacs -Q -batch -L . -L /path/to/xelb \
  -l tests/ewm-xim-tests.el -f ert-run-tests-batch-and-exit
```

## License

GPL-3.0-or-later.  Parts come from EXWM, Copyright (C) 2019-2025 Free
Software Foundation, Inc.
