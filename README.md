# Cloud Foundry stack: cflinuxfs5

This stack is derived from Ubuntu 24.04 LTS (Noble Numbat)

## Dependencies

* GNU make
* Docker >= 20.10.9

## Creating a rootfs tarball

To create a rootfs for the cflinuxfs5 stack:

```shell
make
```

This will create the `cflinuxfs5.tar.gz` file, which is the artifact used as the rootfs in Cloud Foundry deployments.

## Building the FIPS variant

The FIPS rootfs includes `openssl-fips-module-3`, Ubuntu 24.04's
[OpenSSL provider for FIPS 140-3](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5115).
Installing the provider does not force applications to use it.

The build also installs the `fips-updates` versions of `openssh-client`,
`openssh-server`, `libgnutls30t64`, and `libgcrypt20`. In `sshd_config`, it
limits message authentication codes (MACs) to HMAC-SHA-256 and HMAC-SHA-512
and removes explicit Ed25519 `HostKey` entries. OpenSSH can still offer its
default Ed25519 host key.

**Option 1: Generate a single-use guest token**

Use an Ubuntu host attached to Ubuntu Pro. This option requires `jq` on the host.
From the repository root, run the following to obtain a single-use guest token
and pass it to BuildKit as a secret:

```bash
(
  set +x
  set -eo pipefail
  UA_TOKEN=$(sudo pro api u.pro.attach.guest.get_guest_token.v1 |
    jq -er '.data.attributes.guest_token | strings | select(length > 0)')
  export UA_TOKEN
  DOCKER_BUILDKIT=1 make fips
)
```

**Option 2: Use a token from the Ubuntu Pro dashboard**

Sign in to the [Ubuntu Pro dashboard](https://ubuntu.com/pro/dashboard) and
copy your subscription token.
Unlike a guest token, this token is reusable. Paste it at the hidden prompt
below rather than typing it directly into a command:

```bash
(
  set +x
  IFS= read -rsp 'Ubuntu Pro token: ' UA_TOKEN || exit 1
  printf '\n'
  : "${UA_TOKEN:?No token entered}"
  export UA_TOKEN
  DOCKER_BUILDKIT=1 make fips
)
```

The build produces `cflinuxfs5-fips.x86_64.tar.gz` and records its checksum
and package list in `receipt.cflinuxfs5-fips.x86_64`. The local Docker image
ID is saved in `cflinuxfs5-fips.x86_64.iid`.

# Creating a BOSH release from the rootfs tarball

To start, clone the [repository](https://github.com/cloudfoundry/cflinuxfs5-release) containing the cflinuxfs5-rootfs BOSH release:

```shell
git clone git@github.com:cloudfoundry/cflinuxfs5-release.git
cd cflinuxfs5-release
```

Replace the old cflinuxfs5 tarball with the new tarball created above:

```shell
rm -f config/blobs.yml
mkdir -p blobs/rootfs
cp <path-to-new-tarball>/cflinuxfs5.tar.gz blobs/rootfs/cflinuxfs5-new.tar.gz
```

Create a dev release and upload it to your BOSH deployment:

```shell
bosh create release --force --with-tarball --name cflinuxfs5-rootfs
bosh upload release <generated-dev-release-tar-file>
```

If your Diego deployment manifest has `version: latest` indicated for the `cflinuxfs5` release, then redeploying Diego will enable this new rootfs.

# Release pipeline

The generation and release of a new rootfs happens on the [cflinuxfs5](https://buildpacks.ci.cf-app.com/pipelines/cflinuxfs5) CI pipeline.
