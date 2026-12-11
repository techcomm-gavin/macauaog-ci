# CI only

This public repository contains **GitHub Actions workflow definitions only**.

- No application source code is stored here.
- No certificates, private keys, provisioning profiles, keystores or API credentials are stored here.
- Source is checked out at run time from a private repository using a **read-only deploy key** held in Actions secrets.
- Workflows in this repository are read-only: they build and capture screenshots. They cannot sign, publish or release any app.
