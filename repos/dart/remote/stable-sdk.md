## `dart:stable-sdk`

```console
$ docker pull dart@sha256:95fd2a3dd39ad08ff210d749a63a241916037d1c38eb16251907e084c1e5205a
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
$ docker pull dart@sha256:d28200874c9ad296f65d01df05c55737f75ca6a5533afba9f8599f49b9a08ed6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **348.8 MB (348837071 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b885fa9dec5aae33331d7dacc5e130b08a8fac22ff0f17bcbf467538ac4b02f9`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 08 Dec 2026 20:13:28 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 20:13:29 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Tue, 08 Dec 2026 20:13:29 GMT
ENV DART_SDK=/usr/lib/dart
# Tue, 08 Dec 2026 20:13:29 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 20:13:29 GMT
WORKDIR /root
# Tue, 08 Dec 2026 20:13:40 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=648ebde962aab334099dcb5f9bbbce7c58e7b89a343ae8b28290c9723bfabe02;             SDK_ARCH="x64";;         armhf)             DART_SHA256=9c210f053e33fc0e73a78b8821dd22cd1634efd30c7b0158856237c95773b29a;             SDK_ARCH="arm";;         arm64)             DART_SHA256=d461797668f5445d28ef31f2d500ad851498ddef75a180cb3deca5e7a2df6e9a;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=49d21d2587908faf4c0fcc1a2f779a6259907c0fd2f46b914d9385703894e374;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.3/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b96eb053234582f811dc8d8a05d895e8e07324beeca41095426251d2b2db095a`  
		Last Modified: Tue, 08 Dec 2026 20:14:12 GMT  
		Size: 45.5 MB (45502763 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89645b75af2bdb1c9db99924d0b26f8599bcc94fb4901b52149c63cdd6fbe567`  
		Last Modified: Tue, 08 Dec 2026 20:14:11 GMT  
		Size: 1.9 MB (1866401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a198b2435de3cda39282ae12dc5450c0ac899a71d745ef10227560e98fbbd8d8`  
		Last Modified: Tue, 08 Dec 2026 20:14:17 GMT  
		Size: 271.6 MB (271625693 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:4f7ae119bf3786ab0ebbf3cb2517940bda034deb21918331d8621dbf336b83c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 KB (20616 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09d9d9f5f8cc31fa7f9fccb99f8faa0f1396f4a533fc4f8a4cd10101abdce34a`

```dockerfile
```

-	Layers:
	-	`sha256:d766d566c50014c8e869502082ce57a237d89d25b67c4b83372c3b1a175728bc`  
		Last Modified: Tue, 08 Dec 2026 20:14:11 GMT  
		Size: 20.6 KB (20616 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:stable-sdk` - linux; arm variant v7

```console
$ docker pull dart@sha256:bf77435e503b195dcc2a9420751287e7444a6746b504c6b3d7fb028d671ec52a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.8 MB (240811676 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa25ebdb3b4b9679651a0500a6732bca62c8953090ed9a05249dc430d7b8937b`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Tue, 08 Dec 2026 20:14:44 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 20:14:44 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Tue, 08 Dec 2026 20:14:44 GMT
ENV DART_SDK=/usr/lib/dart
# Tue, 08 Dec 2026 20:14:44 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 20:14:44 GMT
WORKDIR /root
# Tue, 08 Dec 2026 20:14:52 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=648ebde962aab334099dcb5f9bbbce7c58e7b89a343ae8b28290c9723bfabe02;             SDK_ARCH="x64";;         armhf)             DART_SHA256=9c210f053e33fc0e73a78b8821dd22cd1634efd30c7b0158856237c95773b29a;             SDK_ARCH="arm";;         arm64)             DART_SHA256=d461797668f5445d28ef31f2d500ad851498ddef75a180cb3deca5e7a2df6e9a;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=49d21d2587908faf4c0fcc1a2f779a6259907c0fd2f46b914d9385703894e374;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.3/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:943f36a98efd30ef343684a1bba98ba04f061897a17c85e4a3debc8d03c37aa8`  
		Last Modified: Tue, 08 Dec 2026 20:15:16 GMT  
		Size: 39.7 MB (39749903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d71c0804c8fed72643fc359f48b1b2bcc0d93e69925a061afd47ea30da48c467`  
		Last Modified: Tue, 08 Dec 2026 20:15:14 GMT  
		Size: 1.3 MB (1271454 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1ca5d3ccc572098a0f061eb8bf8654e698b5e9ade889518263900d60b3729be`  
		Last Modified: Tue, 08 Dec 2026 20:15:19 GMT  
		Size: 173.5 MB (173527827 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:5df64bbe6700a0fafd2995292f8a5970c85603e62ad106ec0aeab7f54a7c3d5a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf39287fbd6fe74d50839b31710216c2f3dd62b3fb8a07d942c0a83fdf7bfab3`

```dockerfile
```

-	Layers:
	-	`sha256:b9df653f2068d68563903b02f66acb7cdb1a2f53497217d180140478760cbdc9`  
		Last Modified: Tue, 08 Dec 2026 20:15:14 GMT  
		Size: 20.8 KB (20770 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:stable-sdk` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:8614bb342bab586d124dbfc23760755a1de369c4e2e38a9719beb033b95aacb6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **347.3 MB (347296326 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:26e71712b24dbb1ef096f0e75ee6b3ef376279f68f2d924f6b5c63194be15b8e`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 08 Dec 2026 20:14:14 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 20:14:14 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Tue, 08 Dec 2026 20:14:14 GMT
ENV DART_SDK=/usr/lib/dart
# Tue, 08 Dec 2026 20:14:14 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 20:14:14 GMT
WORKDIR /root
# Tue, 08 Dec 2026 20:14:27 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=648ebde962aab334099dcb5f9bbbce7c58e7b89a343ae8b28290c9723bfabe02;             SDK_ARCH="x64";;         armhf)             DART_SHA256=9c210f053e33fc0e73a78b8821dd22cd1634efd30c7b0158856237c95773b29a;             SDK_ARCH="arm";;         arm64)             DART_SHA256=d461797668f5445d28ef31f2d500ad851498ddef75a180cb3deca5e7a2df6e9a;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=49d21d2587908faf4c0fcc1a2f779a6259907c0fd2f46b914d9385703894e374;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.3/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:503d10f95716ea9e328df90c4865dfe7b0bf75b76a95960b91cb1e53a09a80a7`  
		Last Modified: Tue, 08 Dec 2026 20:15:00 GMT  
		Size: 45.7 MB (45664541 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b39c88042a9650e19915fac5f42889046797fc643915916e581494a2c2155e1c`  
		Last Modified: Tue, 08 Dec 2026 20:14:58 GMT  
		Size: 1.6 MB (1561841 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:025312e958b1eb122b84bb3e663b8d65e7b52aaf2d5b5899da9ad67e8ad394a8`  
		Last Modified: Tue, 08 Dec 2026 20:15:06 GMT  
		Size: 269.9 MB (269871878 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:eb5a0b12468f7477520e75c9d885d5560279aa3ceb9a41ddc7bda4db1acb7849
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20820 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6e85cf74cab9de5a84057ebe6cd507ec891e46d746413b4c42462fb4148724e`

```dockerfile
```

-	Layers:
	-	`sha256:fb021810e1703c27c9b4a63997f61259d91d02419d70eaf10e4a923cd922ad1d`  
		Last Modified: Tue, 08 Dec 2026 20:14:58 GMT  
		Size: 20.8 KB (20820 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:stable-sdk` - linux; riscv64

```console
$ docker pull dart@sha256:b40bf64017236d0f47616d3678ccbad6b7a79ffa7ee68b0ee88c2a34c0dd73fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.0 MB (273023450 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6017006eff0a93423f67fe412ec46ccc7607aa677b1961b7afb2f637961656c1`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Thu, 03 Dec 2026 06:29:41 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 06:29:42 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 03 Dec 2026 06:29:42 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 03 Dec 2026 06:29:42 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 03 Dec 2026 06:29:42 GMT
WORKDIR /root
# Thu, 03 Dec 2026 06:30:34 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=0cd47a07ebb8dc45d97ad8451448c08db545441005b4592773441e58640acd61;             SDK_ARCH="x64";;         armhf)             DART_SHA256=c73143e0248e680fce15af97da8e51ad9aa05e49017b2ab1e7dcfa6106b6cc85;             SDK_ARCH="arm";;         arm64)             DART_SHA256=f650677bdd7686bf8bc56932b57e21983a570f327a3c089a24a3e8a62b22eb53;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2363bc05eab54bb808f09750207b4849d239d0041b8c745b5a5204a6135c53b1;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.2/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2faee93f90eccfceac41982c2fe7d0891c98fbbc3a1d0e5dc74458502873228`  
		Last Modified: Thu, 03 Dec 2026 06:35:24 GMT  
		Size: 41.6 MB (41601195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a3f6728b573ed6ac094f7b9db2b7e8a490e730dfa1495a1a8b9ac924f9c1453`  
		Last Modified: Thu, 03 Dec 2026 06:35:12 GMT  
		Size: 1.6 MB (1559715 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4e886ddde164bd217fa8ff974ad66565514869a0da5224305920fbf7f40e30e`  
		Last Modified: Thu, 03 Dec 2026 06:35:48 GMT  
		Size: 201.5 MB (201528860 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:82cdc64ea9222674a460aa9d64d21074f218b3a5099cac81f1a761a7139efe47
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 KB (20699 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a44be9f7e0a381c17f12b26cf78c7f6b2b72a949be1c60b7701358d46606b5e9`

```dockerfile
```

-	Layers:
	-	`sha256:b775421481902ebaf8ee2cd9e48cd3eb78de47388d5534f089c3f824164588a2`  
		Last Modified: Thu, 03 Dec 2026 06:35:11 GMT  
		Size: 20.7 KB (20699 bytes)  
		MIME: application/vnd.in-toto+json
