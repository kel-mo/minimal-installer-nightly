# minimal-installer-nightly

> [!WARNING]
> **No warranty, no support.** This installer can erase your disks, so back up
> first. If it breaks, you get to keep the pieces!

An installer image for aptosid, built every night for amd64 and arm64 with
[pyfll](https://github.com/fullstory/pyfll). It boots straight into the
Calamares installer, which downloads the newest packages and installs the
desktop you choose, or a minimal system without one.

It needs an internet connection, and a machine that starts with UEFI and has
Secure Boot switched off.

Download it from the release
[nightly](https://github.com/kel-mo/minimal-installer-nightly/releases/tag/nightly).
Only the latest image is kept.

This is a development image, not an aptosid release:

- It is not tested. You may be the first to boot it.
- Its packages come from Debian sid, aptosid and
  [kel-mo/apt](https://github.com/kel-mo/apt). An installed system keeps all
  three as package sources, so read what kel-mo/apt says about trust first.
- Use it on machines you test on, not on ones you depend on.

`sha256sum -c` checks a download, and this shows that it was built here:

    gh attestation verify minimal-installer-amd64.iso \
        --repo kel-mo/minimal-installer-nightly

The build uses only pyfll commits signed with a key from `allowed_signers` or
`allowed_signers.asc`, and checks the aptosid archive against
`aptosid-archive-keyring.asc`.

`minimal-installer-*.packages.txt` lists the packages on the image, and
`minimal-installer-*.sources.txt` their source packages. Those of both images
are in one tar, which the release has in parts:

    cat minimal-installer-sources.tar.* | tar -x
