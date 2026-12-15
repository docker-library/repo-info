## `dart:stable-sdk`

```console
$ docker pull dart@sha256:9ead4f96a1138fafc9d996884d8f21dfb0cf86cb3de724cfbbefef5d14236673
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
$ docker pull dart@sha256:47db45d079b45b64a9b75a9eb3d0b07f1f53d5ff7e0cc5caf11299b1d78f1f8e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **348.8 MB (348839672 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8269bff401cb3ef2945ddd50abeb4b5b12101a980075198af024ba0fa4a8d24`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 15 Dec 2026 19:26:48 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:26:49 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Tue, 15 Dec 2026 19:26:49 GMT
ENV DART_SDK=/usr/lib/dart
# Tue, 15 Dec 2026 19:26:49 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:26:49 GMT
WORKDIR /root
# Tue, 15 Dec 2026 19:27:01 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3df74394cd9f543586970d50783504e41088a38df68026fb3dad559324d4f446`  
		Last Modified: Tue, 15 Dec 2026 19:27:34 GMT  
		Size: 45.5 MB (45502734 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51b4b85cdaa406a9fd5bce6c4ec9b6329d247cb9e9be28d5b77bc20ab70ee81e`  
		Last Modified: Tue, 15 Dec 2026 19:27:32 GMT  
		Size: 1.9 MB (1866401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd11dbaebb2b18d8e91c6d3d3f75e738ac2a086d0e5bab71b3bcc1818b2144c9`  
		Last Modified: Tue, 15 Dec 2026 19:27:39 GMT  
		Size: 271.6 MB (271628323 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:7aa9312511bf0fa0546d51cd3038cabeee4c3c08e951f4e4115c13276ffb1b54
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 KB (20616 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5cbcc1265535d5146d88281807db523928e583605b6eefa12eb01aabf448752f`

```dockerfile
```

-	Layers:
	-	`sha256:d957fe1e4db772c6f0375875bad69685be0dc25147defb01279cafb7a419c93d`  
		Last Modified: Tue, 15 Dec 2026 19:27:32 GMT  
		Size: 20.6 KB (20616 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:stable-sdk` - linux; arm variant v7

```console
$ docker pull dart@sha256:d8c3944e486ba91ad6d71007efd82ef1500f148f7ee73e7f8ce764cac3c4395e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.8 MB (240813320 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d60dae250d11bbc519e7204d6eb8f5f943c265c299c415639b61a8eaa9fd5983`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Tue, 15 Dec 2026 19:27:51 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:27:51 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Tue, 15 Dec 2026 19:27:51 GMT
ENV DART_SDK=/usr/lib/dart
# Tue, 15 Dec 2026 19:27:51 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:27:51 GMT
WORKDIR /root
# Tue, 15 Dec 2026 19:27:59 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca2a089199fdec32e15025a29cfee7d758987e9f224d5810cef3a95220bf6ca4`  
		Last Modified: Tue, 15 Dec 2026 19:28:23 GMT  
		Size: 39.8 MB (39750490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c828e345c8cb95607e2a506e3d2b631ecfebc6f6fcdbc6e0426bfb778a8da18`  
		Last Modified: Tue, 15 Dec 2026 19:28:21 GMT  
		Size: 1.3 MB (1271450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65f7708dcbd3bbea34c8f49c41dd7ba3339908a0dc9f1d21e8a686857f873acc`  
		Last Modified: Tue, 15 Dec 2026 19:28:27 GMT  
		Size: 173.5 MB (173528888 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:e2dc8f2d80f057e75974afb01fe3e3ed3baf921da146141ee841879ff51d6687
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5059a07d62eaa1d3d70158137c0f865a2d52c266b907d4ba6afcd36cfd0b3bd2`

```dockerfile
```

-	Layers:
	-	`sha256:2083f4088dd92b02a1d5654bc4cf5843af2089265a1e209924606d51e2aad88d`  
		Last Modified: Tue, 15 Dec 2026 19:28:21 GMT  
		Size: 20.8 KB (20770 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:stable-sdk` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:fb91bb05093d5628fa6e3d270206957bbab20e46b534fabefaa5700a610bafb0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **347.3 MB (347293974 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4da5a678e164d3ce33a70b404cdaad1ee4e214f33aa5a791389a0fd398ae87db`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 15 Dec 2026 19:26:55 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:26:55 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Tue, 15 Dec 2026 19:26:55 GMT
ENV DART_SDK=/usr/lib/dart
# Tue, 15 Dec 2026 19:26:55 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:26:55 GMT
WORKDIR /root
# Tue, 15 Dec 2026 19:27:07 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35d25f5feb42b345d84ee9a7ad1c988f1a118b118ac25778598fabb9010884d8`  
		Last Modified: Tue, 15 Dec 2026 19:27:41 GMT  
		Size: 45.7 MB (45664379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d4284d9d42e9df0e8bc53b4f256e01067ae7314faa2bb79245b3eb56ac8f8dc`  
		Last Modified: Tue, 15 Dec 2026 19:27:39 GMT  
		Size: 1.6 MB (1561839 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35cb25cca50363f4ed4820f3dadab90ccbc19904974efdb1d159d8b4a3f7d5c9`  
		Last Modified: Tue, 15 Dec 2026 19:27:45 GMT  
		Size: 269.9 MB (269869690 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:9ea2782dda62494d66658b6a6c11d0cd786e78d30e8cbbb4e6a85666ac4c4141
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c420f3293a07a3c7a143237a8d1e1f2bef175a949060794b359310a08bf2eb19`

```dockerfile
```

-	Layers:
	-	`sha256:f50e67f889ee787fa6b8a0072dd4dc3f505f67405541fba05c2eee4ee49164cc`  
		Last Modified: Tue, 15 Dec 2026 19:27:39 GMT  
		Size: 20.8 KB (20822 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:stable-sdk` - linux; riscv64

```console
$ docker pull dart@sha256:42ae6f624e510a27283b1c617dfc1b4593ceffb046889722532a6f7b17af11a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **275.7 MB (275654621 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:029e32a4900b42cdfac4b648b7c70e5cb4ff215c6db2bdae427a27293baa5f6f`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Fri, 11 Dec 2026 07:05:58 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 11 Dec 2026 07:06:00 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Fri, 11 Dec 2026 07:06:00 GMT
ENV DART_SDK=/usr/lib/dart
# Fri, 11 Dec 2026 07:06:00 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 07:06:00 GMT
WORKDIR /root
# Fri, 11 Dec 2026 07:06:54 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=648ebde962aab334099dcb5f9bbbce7c58e7b89a343ae8b28290c9723bfabe02;             SDK_ARCH="x64";;         armhf)             DART_SHA256=9c210f053e33fc0e73a78b8821dd22cd1634efd30c7b0158856237c95773b29a;             SDK_ARCH="arm";;         arm64)             DART_SHA256=d461797668f5445d28ef31f2d500ad851498ddef75a180cb3deca5e7a2df6e9a;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=49d21d2587908faf4c0fcc1a2f779a6259907c0fd2f46b914d9385703894e374;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.3/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b19f606ab8da2dcfbb2bcc6f34f7a53325adc0531135dd594df7b2dc0d2149f0`  
		Last Modified: Fri, 11 Dec 2026 07:11:54 GMT  
		Size: 44.2 MB (44232003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cbe1ad0513594e3ef4f5b60b49ead984b8ab4f3c4a70ff60c3560ec4cf9c2a9`  
		Last Modified: Fri, 11 Dec 2026 07:11:41 GMT  
		Size: 1.6 MB (1559704 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8cd0bae9df4a41abe22afe63809da4669f2ef698fe954bcd6f7fb12db8ac257`  
		Last Modified: Fri, 11 Dec 2026 07:12:18 GMT  
		Size: 201.5 MB (201529234 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:0b077105fc7d965be97ee72ff4b83c52ac8f368fdae231f59b6a609ebf91f686
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 KB (20699 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:616f2cc3ac067c18c4dc5cb674469ec7555c059faeb59bd7ee4c755250f3a4bb`

```dockerfile
```

-	Layers:
	-	`sha256:cc4de7c9992b202a8e8f7a31e97b4bd1cddebf4324601faedf1c1e6fc8b43c2b`  
		Last Modified: Fri, 11 Dec 2026 07:11:41 GMT  
		Size: 20.7 KB (20699 bytes)  
		MIME: application/vnd.in-toto+json
