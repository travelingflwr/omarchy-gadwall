# Gadwall in Omarchy's bar

A quiet duck in [Omarchy](https://omarchy.org)'s bar. When a coding agent needs
you, it turns to the bar's urgent color and says how many do. Hover to see how
many are working or done, and click to open Gadwall.

## Install

First install [Gadwall for Linux](https://github.com/travelingflwr/gadwall/blob/main/linux/README.md),
which does the counting. Then:

    omarchy plugin add https://github.com/travelingflwr/omarchy-gadwall.git --enable

It goes on the right of the bar; `--section` puts it somewhere else. Later:

    omarchy plugin update travelingflwr.gadwall
    omarchy plugin remove travelingflwr.gadwall

## What it does

It runs `gadwall --watch` and shows what that prints, so it polls nothing and
sends nothing anywhere. If the duck is dim, Gadwall isn't following any agents:
check that it's installed and that agentpad's bridge is running. After Gadwall
is installed or updated, the duck can take a minute to notice.

It speaks English and Danish. Another language is one file in `i18n/`.

MIT license.
