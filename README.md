# IGLOS Extension

Extension layer for the IGLOS tutorial on the Raspberry Pi.

It is the part of the image which you can adapt to your needs, and it is built with
`iglos-builder finalize`.

## Software update trust

The device only installs software updates which are signed by a key it
trusts. `finalize` takes care of that: it installs the certificate authority
(CA) of the key which signs your update into the image. If your key is assigned
in a signer profile, as in the opensighub step of the tutorial, select it:

    ./iglos-builder finalize --opensighub-profile myos ...

Never commit private keys or the `opensighub/` directory.

## Contents

- `plain.xml`: the tutorial image without extensions
- `webapp.xml`: the tutorial image with a web application
- `webapp-archive/`: files of the web application, only used by `webapp.xml`
