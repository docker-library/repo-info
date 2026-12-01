## `dart:stable-sdk`

```console
$ docker pull dart@sha256:26a3cfda9bcc8b893105ffda771f30fddbef95475216fc43321ce5b427cfdb33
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

### `dart:stable-sdk` - linux; amd64

```console
$ docker pull dart@sha256:37e8038837a6c6b582cfe64fe73fe70a6c0f30277d5f983309fdfe4bbed42b2e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **345.9 MB (345860655 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c17fb6f2417f0e9e5270ee15d495c295016781d5ac02c0715c377cec7d8c1bed`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 01 Dec 2026 18:18:25 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 18:18:26 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Tue, 01 Dec 2026 18:18:26 GMT
ENV DART_SDK=/usr/lib/dart
# Tue, 01 Dec 2026 18:18:26 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:18:26 GMT
WORKDIR /root
# Tue, 01 Dec 2026 18:18:37 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=0cd47a07ebb8dc45d97ad8451448c08db545441005b4592773441e58640acd61;             SDK_ARCH="x64";;         armhf)             DART_SHA256=c73143e0248e680fce15af97da8e51ad9aa05e49017b2ab1e7dcfa6106b6cc85;             SDK_ARCH="arm";;         arm64)             DART_SHA256=f650677bdd7686bf8bc56932b57e21983a570f327a3c089a24a3e8a62b22eb53;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2363bc05eab54bb808f09750207b4849d239d0041b8c745b5a5204a6135c53b1;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.2/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:290d7359b829a9ea4c2ad6b37834bdbdc06bb43de746fbeb29d0ff43237d98f3`  
		Last Modified: Tue, 01 Dec 2026 18:19:09 GMT  
		Size: 42.5 MB (42527104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e10c4d115052fc85b011a71167717a8ec768efd3e8940b6aa9e853eb23c4a71`  
		Last Modified: Tue, 01 Dec 2026 18:19:08 GMT  
		Size: 1.9 MB (1866400 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d969e004701ef3dac5dc1a12722624640cda99fddc59f837d3de79d750b2b85`  
		Last Modified: Tue, 01 Dec 2026 18:19:14 GMT  
		Size: 271.6 MB (271624937 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:e6cad8b379bdb55ccd931382758a247f8bb72c2453edf0379800caf73b258bfe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 KB (20616 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:593375f7eaf0dd29a4f51fbc641a3582074535225f5b1c8b360d611ccaaad6aa`

```dockerfile
```

-	Layers:
	-	`sha256:460a420f73eb459ba57237398d8f8ba0a34baf9740cb1a46f32baadf33b1b3b7`  
		Last Modified: Tue, 01 Dec 2026 18:19:07 GMT  
		Size: 20.6 KB (20616 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:stable-sdk` - linux; arm variant v7

```console
$ docker pull dart@sha256:0ed63d7a8d368a2c15fc2fd88552a037d6efe42670b3c22ff0722a2845a334d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **238.6 MB (238590973 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f5e57b639e4a42222a6fa314ea8c6be9609ab3823c6ef595920f307620ad4bf5`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Tue, 01 Dec 2026 18:18:33 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 18:18:33 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Tue, 01 Dec 2026 18:18:33 GMT
ENV DART_SDK=/usr/lib/dart
# Tue, 01 Dec 2026 18:18:33 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:18:33 GMT
WORKDIR /root
# Tue, 01 Dec 2026 18:18:41 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=0cd47a07ebb8dc45d97ad8451448c08db545441005b4592773441e58640acd61;             SDK_ARCH="x64";;         armhf)             DART_SHA256=c73143e0248e680fce15af97da8e51ad9aa05e49017b2ab1e7dcfa6106b6cc85;             SDK_ARCH="arm";;         arm64)             DART_SHA256=f650677bdd7686bf8bc56932b57e21983a570f327a3c089a24a3e8a62b22eb53;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2363bc05eab54bb808f09750207b4849d239d0041b8c745b5a5204a6135c53b1;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.2/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcbe667536249fe09206ecbf0ef20346d8ac340efe81c59366a2d77e9bff138b`  
		Last Modified: Tue, 01 Dec 2026 18:19:05 GMT  
		Size: 37.5 MB (37529190 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01f121fca2536d126b15ad400fe90850c7534dd088920edb586bdebf2b9172c6`  
		Last Modified: Tue, 01 Dec 2026 18:19:03 GMT  
		Size: 1.3 MB (1271457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88683b8fb2733fe6b0dc3db5a4eab200918c336e90f4fc742107eac643f12962`  
		Last Modified: Tue, 01 Dec 2026 18:19:07 GMT  
		Size: 173.5 MB (173527834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:3a4c25d3b12c036117c05d596e7bb36c3cf65a44fc7a6bb9343fdaf6f45dd929
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad0cb8c742b14790fc6e68946a4b812446205e4a918ad03c9e62cc9ab269b344`

```dockerfile
```

-	Layers:
	-	`sha256:d386d56a5a4996d5d0c6c7e741f16f43f9bccf8b5f69964e1e0175f577bde0c5`  
		Last Modified: Tue, 01 Dec 2026 18:19:03 GMT  
		Size: 20.8 KB (20770 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:stable-sdk` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:a12f7e8415f97db4c772c979b0b05cb06e5c4ea446a30e6e2cd559ecabbfb3b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.0 MB (343962003 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a1edcd39943e808f90fcd512c5e02271070f6988565bbddc9347c76deb32c96`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 01 Dec 2026 18:18:29 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 18:18:30 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Tue, 01 Dec 2026 18:18:30 GMT
ENV DART_SDK=/usr/lib/dart
# Tue, 01 Dec 2026 18:18:30 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:18:30 GMT
WORKDIR /root
# Tue, 01 Dec 2026 18:18:42 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=0cd47a07ebb8dc45d97ad8451448c08db545441005b4592773441e58640acd61;             SDK_ARCH="x64";;         armhf)             DART_SHA256=c73143e0248e680fce15af97da8e51ad9aa05e49017b2ab1e7dcfa6106b6cc85;             SDK_ARCH="arm";;         arm64)             DART_SHA256=f650677bdd7686bf8bc56932b57e21983a570f327a3c089a24a3e8a62b22eb53;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2363bc05eab54bb808f09750207b4849d239d0041b8c745b5a5204a6135c53b1;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.2/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:302148b9517efd3261bcb241a31c79f13b91887cbf0c0f46a09aa0738c75394e`  
		Last Modified: Tue, 01 Dec 2026 18:19:15 GMT  
		Size: 42.3 MB (42332633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8e0232f7ef40edf38d3089d9860e1a971bd0594cc930768fa4d140e7bb79eed`  
		Last Modified: Tue, 01 Dec 2026 18:19:13 GMT  
		Size: 1.6 MB (1561840 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b30339fb4d6ebd8185f0d90b7a2586fecce422dd7b695e60829be82491da07de`  
		Last Modified: Tue, 01 Dec 2026 18:19:19 GMT  
		Size: 269.9 MB (269869464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:e9d52559fa33730b35975db37a598e8c5a6c5fdd7de92e3726c3b9258ec1df81
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1badf5426c078575c8b1b9b4d77c1071c1c38ca87f24ccd383d99fbf7178709e`

```dockerfile
```

-	Layers:
	-	`sha256:d2204368667632ef25e64473a2ffd9c7ba1e4a1772051d6ea645139f9c3d1498`  
		Last Modified: Tue, 01 Dec 2026 18:19:13 GMT  
		Size: 20.8 KB (20822 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:stable-sdk` - linux; riscv64

```console
$ docker pull dart@sha256:38c19192681dfc66b3a77c91591e4133c6ab99bc4b3df1754e41427372f63fb6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.0 MB (273022908 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41a767d65b8893ad6244232ce5b6f272fa0459cda57a145506637aec287453bf`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Fri, 27 Nov 2026 01:53:41 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 27 Nov 2026 01:53:43 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Fri, 27 Nov 2026 01:53:43 GMT
ENV DART_SDK=/usr/lib/dart
# Fri, 27 Nov 2026 01:53:43 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 27 Nov 2026 01:53:43 GMT
WORKDIR /root
# Fri, 27 Nov 2026 01:54:37 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=759bed01e0aeb50e1a0b0a19474ba5c80c6087ce1d37b3214e475c81a44430e8;             SDK_ARCH="x64";;         armhf)             DART_SHA256=f4296ab09348630716370bb93a538c54b9f7aa5a5d7f8990a464f93a00d89ddb;             SDK_ARCH="arm";;         arm64)             DART_SHA256=c6e5581d478ac43ecf7d7028798b1bd10aef509f5e351184c755ec7eeeb1bea9;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=19bd97a25f3acde226a8b595b53dbf3e4f47295ece50f99b474521ef34f279c0;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.1/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06c1da8db403944db8ea987ce8254a3767d7e135769067bd8ffdee64d6bbc22c`  
		Last Modified: Fri, 27 Nov 2026 01:59:34 GMT  
		Size: 41.6 MB (41601146 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a67f13720bcb553de4ea214f2dbef533729bedaa186997426567ee697f6cb44c`  
		Last Modified: Fri, 27 Nov 2026 01:59:21 GMT  
		Size: 1.6 MB (1559707 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52b0623b50d1c5fb6685eb75674cb0d3d2473f670385523f2a89674fa092214e`  
		Last Modified: Fri, 27 Nov 2026 01:59:58 GMT  
		Size: 201.5 MB (201528375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:e194782e4967aefce1814fe47c76790bb6e7ae43953d4c10b8f7ffe1e47233d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 KB (20699 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:efb83b646c43d6199cbef192ea08f60a157004f36a4053df483c5fd510ec2eca`

```dockerfile
```

-	Layers:
	-	`sha256:77c2d168a194b6fa43de816b72de19bf39f8f44e0b0bfd3a3e43294f66d8634b`  
		Last Modified: Fri, 27 Nov 2026 01:59:20 GMT  
		Size: 20.7 KB (20699 bytes)  
		MIME: application/vnd.in-toto+json
