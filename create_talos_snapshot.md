# Create talos snapshot for hetzner

Commands to generate a talos snapshot that can be used at Hetzner
Surf to  <https://factory.talos.dev/>
and review other options that can be enabled

Run the commands from the root of this repo. The Talos version is not written here: it is read from the default
in `create_cluster.sh` (the line Renovate updates), so the snapshot is always built for the version the cluster
will ask for (`caph-image-name=talos-<version>`). Override it with `TALOS_VERSION=v1.x.y` before the first command.

```bash
HCLOUD_LOCATION="hel1"
TALOS_VERSION="${TALOS_VERSION:-$(sed -n 's/^TALOS_VERSION="${TALOS_VERSION:-\(.*\)}"$/\1/p' create_cluster.sh)}"
[ -n "${TALOS_VERSION}" ] || { echo "no Talos version found in create_cluster.sh" >&2; false; }
echo "Building the snapshot for Talos ${TALOS_VERSION}"
SCHEMATIC_ID=$(curl -sX POST \
  https://factory.talos.dev/schematics \
  -H "Content-Type: application/yaml" \
  --data-binary '
customization:
  systemExtensions:
    officialExtensions:
      - siderolabs/qemu-guest-agent
      - siderolabs/gvisor
      - siderolabs/kata-containers
      - siderolabs/wasmedge
' | jq -r '.id')
```

```bash
hcloud server create \
  --name talos-image-builder \
  --type cx23 \
  --image ubuntu-24.04 \
  --location $HCLOUD_LOCATION
```

Remember passwd after this next command

```bash
hcloud server enable-rescue talos-image-builder --type linux64
```

```bash
hcloud server reboot talos-image-builder
```

You will need the root passwd from previous step.
Check that both variables are set (they are expanded here, on your machine, before ssh sends the
commands; an empty one gives a wrong URL):

```bash
echo "SCHEMATIC_ID=${SCHEMATIC_ID:?} TALOS_VERSION=${TALOS_VERSION:?}"
```

The heredoc below is unquoted on purpose, so the variables above are filled in locally. Escape
anything that must run on the server (`\$(...)`).

```bash
BUILDER_IP=$(hcloud server ip talos-image-builder)
ssh -o StrictHostKeyChecking=no root@${BUILDER_IP} bash -s <<EOF
set -euo pipefail
curl -fLO "https://factory.talos.dev/image/${SCHEMATIC_ID}/${TALOS_VERSION}/hcloud-amd64.raw.xz"
xz -d -c hcloud-amd64.raw.xz | dd of=/dev/sda bs=4M status=progress
sync
EOF
```

```bash
hcloud server shutdown talos-image-builder
```

```bash
hcloud server create-image talos-image-builder \
  --type snapshot \
  --description "Talos ${TALOS_VERSION}" \
  --label "caph-image-name=talos-${TALOS_VERSION}"
```

```bash
hcloud server delete talos-image-builder
```

```bash
hcloud image list --type snapshot
```

If you have multiple snapshots.

```bash
IMAGE_IDS="$(hcloud image list --type snapshot | grep -i talos | awk '{print $1}')"
for imageId in "${IMAGE_IDS}" ; do
  hcloud image describe "${imageId}" -o json | \
    jq ".id , .description , .labels"
done

```
