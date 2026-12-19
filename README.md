# Synaptra releases

Release files for the **Synaptra runner**: the program that runs Synaptra agent sessions on your own Linux machine for
the clients paired with it (Koda on your Mac). The source isn't here; this repository only holds what's published.

Each release, tagged `synaptra-agent-vVERSION`, carries:
- `synaptra-runner_VERSION_amd64.deb` and `_arm64.deb`, for Debian and Ubuntu;
- `synaptra-runner-VERSION-1.x86_64.rpm` and `.aarch64.rpm`, for RHEL, Fedora, Rocky and Alma;
- `synaptra-runner-VERSION-linux-ARCH.tar.gz`, to unpack and install with `sudo ./install.sh`;
- `runner-manifest.json` and `runner-manifest.json.sig`, which installed runners check before they update;
- `SHA256SUMS-runner`.

## Install

```bash
sudo apt install ./synaptra-runner_VERSION_amd64.deb
sudo -u synaptra-runner synaptra-runner status
```

You need systemd with cgroup v2: Debian 11, Ubuntu 21.10, RHEL 9, Fedora 31 or later.

## Signatures
`runner-manifest.json` lists every file's sha256 and size. It's signed with Synaptra's release key (Ed25519), whose
public half is built into the runner:

```
bab84b5d2986efb02756796e8a158e531c456492e7e4a7865364752c5bcf3d4d
```

A runner installs an update only if that key signed the manifest and the download matches it, and it never installs
an older version.
