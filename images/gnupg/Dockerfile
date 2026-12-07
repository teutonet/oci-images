FROM alpine:3.25.0@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc AS rootfs

# renovate: datasource=repology depName=alpine_3_25/gnupg versioning=loose
ARG GNUPG_VERSION=2.5.22-r0

RUN apk add --no-cache "gpg=${GNUPG_VERSION}" "gpg-agent=${GNUPG_VERSION}"

RUN <<EOF
set -eu
binaries="/usr/bin/gpg /usr/bin/gpg-agent"
resolved="$(ldd $binaries)"
libraries="$(echo "$resolved" | awk '$2 == "=>" { print $3 } $1 ~ /^\// && $2 ~ /^\(/ { print $1 }' | sort -u)"
packages=""

for file in $binaries $libraries; do
  target="$(readlink -f "$file")"
  mkdir -p "/rootfs$(dirname "$file")" "/rootfs$(dirname "$target")"
  cp -a "$file" "/rootfs$file"
  cp -a "$target" "/rootfs$target"
  owner="$(apk info -qW "$target")"
  packages="$packages $owner"
done

mkdir -p /rootfs/etc /rootfs/lib/apk/db
cp /etc/os-release /rootfs/etc/os-release
awk -v keep="$packages" '
  BEGIN { RS = ""; ORS = "\n\n"; FS = "\n"; split(keep, names, " "); for (i in names) wanted["P:" names[i]] = 1 }
  { for (i = 1; i <= NF; i++) if ($i in wanted) { print; break } }
' /lib/apk/db/installed > /rootfs/lib/apk/db/installed
for package in $packages; do
  grep -qx "P:$package" /rootfs/lib/apk/db/installed
done
EOF

RUN <<EOF
set -eu
mkdir -m 700 /rootfs/smoke-test
mkdir /rootfs/dev
touch /rootfs/dev/null
cat > /rootfs/smoke-test/parameters <<PARAMETERS
%no-protection
Key-Type: eddsa
Key-Curve: ed25519
Subkey-Type: ecdh
Subkey-Curve: cv25519
Name-Real: smoke-test
Expire-Date: 0
PARAMETERS
chroot /rootfs /usr/bin/gpg --homedir /smoke-test --batch --generate-key /smoke-test/parameters
chroot /rootfs /usr/bin/gpg --homedir /smoke-test --batch --armor --output /smoke-test/secret.asc --export-secret-key
grep -q "BEGIN PGP PRIVATE KEY BLOCK" /rootfs/smoke-test/secret.asc
rm -rf /rootfs/smoke-test /rootfs/dev
EOF

FROM scratch

COPY --from=rootfs /rootfs /

USER 1000:1000

ENTRYPOINT ["/usr/bin/gpg"]
