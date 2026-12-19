## `dart:beta-sdk`

```console
$ docker pull dart@sha256:2c8c4bf88a4c977c32232a4f896a07d078c708c19fa161cf41cc04ddf4f76d99
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown

### `dart:beta-sdk` - linux; amd64

```console
$ docker pull dart@sha256:88d67297ddb7cf401119e2d7717b0840581b1204c91ae1e15447d67a2da43a6a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **304.6 MB (304558816 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59bfba941dabb473b1973dff11a498597aacda9b1287cb9a9b923876775b7af0`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:41:13 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:41:13 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 02:41:13 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 02:41:13 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:41:13 GMT
WORKDIR /root
# Sat, 19 Dec 2026 02:41:23 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=f94a3570d44ff715772a132f50b602d5250c890e7f5b601b5ad2f8c7e8577c22;             SDK_ARCH="x64";;         armhf)             DART_SHA256=8526f83d863a7fe68603344faf87542fac00f07db24e5d13dc6c748b712987f0;             SDK_ARCH="arm";;         arm64)             DART_SHA256=c9ddbd2c49cc1793a74e59bd76952ce4f9d1e1fbabd862b1df2684f421e50846;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=b41cdde7d56a0511d0a0109e3c014b7946222614a7232c665f1d5adba734df13;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.1.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40d9f455a6d02ae61cab8a4840e3a87efc6de9dadb33b6903bea2688e61a61db`  
		Last Modified: Sat, 19 Dec 2026 02:41:51 GMT  
		Size: 42.5 MB (42530081 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ea13913340aef8cd0e5fdc92fb16307f50be8dccd13b4d7866a2498de88983e`  
		Last Modified: Sat, 19 Dec 2026 02:41:49 GMT  
		Size: 1.9 MB (1866312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f05abcc2903555e26f4869457251b926eca7c4c09f211757b37aa62580a6625b`  
		Last Modified: Sat, 19 Dec 2026 02:41:54 GMT  
		Size: 230.2 MB (230232576 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:beta-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:c2027df0dabfaa495db617215e7b6011883cd9f1d5deef62ce976c9b7e985303
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.9 KB (18922 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c54d8c559d0b3af3a99d124af895f06c644c833024367659a9dbfafd20c3418`

```dockerfile
```

-	Layers:
	-	`sha256:b30ac7015f22ff572956ee50aae1140e556da6011347d847e907294d5ee335c9`  
		Last Modified: Sat, 19 Dec 2026 02:41:49 GMT  
		Size: 18.9 KB (18922 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:beta-sdk` - linux; arm variant v7

```console
$ docker pull dart@sha256:4d81db3565d2f8b821115ac901a8446eccc8364dadbb14ac3aa5f43f8cbc8686
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **233.8 MB (233827119 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:862db5422e15dbe2a151ae3aa22a0f86a61edc14981f4be570495936826835ae`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Tue, 15 Dec 2026 19:28:32 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:28:33 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Tue, 15 Dec 2026 19:28:33 GMT
ENV DART_SDK=/usr/lib/dart
# Tue, 15 Dec 2026 19:28:33 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:28:33 GMT
WORKDIR /root
# Tue, 15 Dec 2026 19:28:41 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=f94a3570d44ff715772a132f50b602d5250c890e7f5b601b5ad2f8c7e8577c22;             SDK_ARCH="x64";;         armhf)             DART_SHA256=8526f83d863a7fe68603344faf87542fac00f07db24e5d13dc6c748b712987f0;             SDK_ARCH="arm";;         arm64)             DART_SHA256=c9ddbd2c49cc1793a74e59bd76952ce4f9d1e1fbabd862b1df2684f421e50846;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=b41cdde7d56a0511d0a0109e3c014b7946222614a7232c665f1d5adba734df13;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.1.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ad5bcacf2d03c0bd4907ac21123f7666be01af88f024cb259eb3640c94bc85f`  
		Last Modified: Tue, 15 Dec 2026 19:29:04 GMT  
		Size: 39.7 MB (39749902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d9ba9d20c34f01cba8d2e33b715414bdaf01fbdb3ce19b4420d9d7b4679c6be`  
		Last Modified: Tue, 15 Dec 2026 19:29:03 GMT  
		Size: 1.3 MB (1271458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ecc03a6bc627cb3cf5b84f1823638f45145b1d4daa805f16c89c3d394e5661e`  
		Last Modified: Tue, 15 Dec 2026 19:29:07 GMT  
		Size: 166.5 MB (166543267 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:beta-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:21c3f827fba737711185111251c9b0430f6a3fc262c40ecfa42aa41f4098ce38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.0 KB (19029 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5af4871dbd9c7027d171392146e5938c38adda9c00c864a08726fe456c0b4b9`

```dockerfile
```

-	Layers:
	-	`sha256:9057c5d2bc6616b9945e2ef522fd6b5438ccd18b1b4c9521cd0da15c461db322`  
		Last Modified: Tue, 15 Dec 2026 19:29:02 GMT  
		Size: 19.0 KB (19029 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:beta-sdk` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:5b3b9ae2ca707603655cae4a0cb1592f03501735b603947401ab3f7cab187d7f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **302.7 MB (302709941 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f32ffe08fd6fd240c2453a527ec02dc575fc771e6f8b26579954e22c9d57ea51`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:28 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:45:28 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 02:45:29 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 02:45:29 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:45:29 GMT
WORKDIR /root
# Sat, 19 Dec 2026 02:45:40 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=f94a3570d44ff715772a132f50b602d5250c890e7f5b601b5ad2f8c7e8577c22;             SDK_ARCH="x64";;         armhf)             DART_SHA256=8526f83d863a7fe68603344faf87542fac00f07db24e5d13dc6c748b712987f0;             SDK_ARCH="arm";;         arm64)             DART_SHA256=c9ddbd2c49cc1793a74e59bd76952ce4f9d1e1fbabd862b1df2684f421e50846;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=b41cdde7d56a0511d0a0109e3c014b7946222614a7232c665f1d5adba734df13;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.1.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c87439e8ac4784569bb70c98a208f40fb37c8529a21b63d688ae40978f8dc5b6`  
		Last Modified: Sat, 19 Dec 2026 02:46:08 GMT  
		Size: 42.3 MB (42333995 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:daeb4f72cb6e8a4060d4da10cb59a210093c145b90b36e43cf5af5c2c898a839`  
		Last Modified: Sat, 19 Dec 2026 02:46:06 GMT  
		Size: 1.6 MB (1562212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0108e5331e07ad0b2a5cab3c47814b6732f0e1e962658faa8fa76a164489eac0`  
		Last Modified: Sat, 19 Dec 2026 02:46:11 GMT  
		Size: 228.5 MB (228529411 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:beta-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:dba3a2947dcff926857aa67e9ee1366833d88b3220dd48c7167ea744a5c1bf1f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.1 KB (19055 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4fbacd218beee7655c5cdf4f3317b7d694694d7b7d842a7f53a725b9f56491ba`

```dockerfile
```

-	Layers:
	-	`sha256:bdbafd8b139c9ef9d67837a1c0a42c70ccbfce375af4fa55e21c2d0a9fbf566c`  
		Last Modified: Sat, 19 Dec 2026 02:46:06 GMT  
		Size: 19.1 KB (19055 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:beta-sdk` - linux; riscv64

```console
$ docker pull dart@sha256:7e51ebf614b30b0098b324c34f25fd980da63af1aedeb66e080699fdd1bd5815
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **255.8 MB (255847279 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eea579694f86cdb3ac8f41e550b2f6a12687c33f4ac05e899cef53d80640b58b`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Tue, 15 Dec 2026 19:33:13 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:33:14 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Tue, 15 Dec 2026 19:33:15 GMT
ENV DART_SDK=/usr/lib/dart
# Tue, 15 Dec 2026 19:33:15 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:33:15 GMT
WORKDIR /root
# Tue, 15 Dec 2026 19:40:50 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=f94a3570d44ff715772a132f50b602d5250c890e7f5b601b5ad2f8c7e8577c22;             SDK_ARCH="x64";;         armhf)             DART_SHA256=8526f83d863a7fe68603344faf87542fac00f07db24e5d13dc6c748b712987f0;             SDK_ARCH="arm";;         arm64)             DART_SHA256=c9ddbd2c49cc1793a74e59bd76952ce4f9d1e1fbabd862b1df2684f421e50846;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=b41cdde7d56a0511d0a0109e3c014b7946222614a7232c665f1d5adba734df13;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.1.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70f367aca1fcf98e9c5ffd794491d1392ac4b69c4f76a42b01893834d4d40642`  
		Last Modified: Tue, 15 Dec 2026 19:39:06 GMT  
		Size: 44.2 MB (44232150 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d324eafdd40da4ba754d870a72b75cabf6f1a9e1e4994b86e6603459ed13991f`  
		Last Modified: Tue, 15 Dec 2026 19:38:53 GMT  
		Size: 1.6 MB (1559716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d95b30fb231c17b92220d86e83e9f8ead69bf93030e8cdc8b4261dc2da96c8e`  
		Last Modified: Tue, 15 Dec 2026 19:45:40 GMT  
		Size: 181.7 MB (181721733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:beta-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:54663e38d794642f52972d0e326758e88105750ece00f287f5f59fdf18f66813
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.0 KB (18971 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78c13b35e5fe5ecc63a83deb9ed473d1615c41a7764fade1d4eea2bb08ef8f86`

```dockerfile
```

-	Layers:
	-	`sha256:619ac48b07992d637d516f65ae24a3323c1ad3fedf932e5094091dc7cb4aabdf`  
		Last Modified: Tue, 15 Dec 2026 19:45:13 GMT  
		Size: 19.0 KB (18971 bytes)  
		MIME: application/vnd.in-toto+json
