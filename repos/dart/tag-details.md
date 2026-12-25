<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `dart`

-	[`dart:3`](#dart3)
-	[`dart:3-sdk`](#dart3-sdk)
-	[`dart:3.14`](#dart314)
-	[`dart:3.14-sdk`](#dart314-sdk)
-	[`dart:3.14.5`](#dart3145)
-	[`dart:3.14.5-sdk`](#dart3145-sdk)
-	[`dart:3.15.0-235.2.beta`](#dart3150-2352beta)
-	[`dart:3.15.0-235.2.beta-sdk`](#dart3150-2352beta-sdk)
-	[`dart:beta`](#dartbeta)
-	[`dart:beta-sdk`](#dartbeta-sdk)
-	[`dart:latest`](#dartlatest)
-	[`dart:sdk`](#dartsdk)
-	[`dart:stable`](#dartstable)
-	[`dart:stable-sdk`](#dartstable-sdk)

## `dart:3`

```console
$ docker pull dart@sha256:6cf47e3b392f2960c69c59f819fa32e2476745e01ecc22d6e9ceede6b3ae9b45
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

### `dart:3` - linux; amd64

```console
$ docker pull dart@sha256:f5d6a19407db353f7e7413e1913dd57952ed3799085de01f433c8b1a8a6a3dc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.0 MB (345990837 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8901b4b73d1fd1368e91dd442d8be8e0770b1ad3e38543840e1c2ebc6cfe146c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:38:54 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:38:55 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:38:55 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:39:06 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55052bf2b529bf960ef20419549c08077fafdb6650d439564743958040dddfc3`  
		Last Modified: Thu, 24 Dec 2026 22:39:44 GMT  
		Size: 42.5 MB (42530142 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:718d89616f2c6eb73417fcecc352d5a6a45b4ff4279b8ed36d3423a522da8e69`  
		Last Modified: Thu, 24 Dec 2026 22:39:42 GMT  
		Size: 1.9 MB (1866306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ace32e6b8abbdf6275076a9d0a4d68c42c9ace98a7ddfcc804a52c03c93ab654`  
		Last Modified: Thu, 24 Dec 2026 22:39:48 GMT  
		Size: 271.7 MB (271664542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3` - unknown; unknown

```console
$ docker pull dart@sha256:6bdb326a33d205d90854d1766481710e7a97f4a6740cb3fdfadadc89cd40d383
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 KB (20616 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8e5edb5e6954fe0e7300acf5afbbd520b8c882d8cf3f267b35bb9061ae69e66`

```dockerfile
```

-	Layers:
	-	`sha256:9f40cc8be11a7d0117dd721bd1d68b25882a3612d4d6bb0dba8f9ab03a608946`  
		Last Modified: Thu, 24 Dec 2026 22:39:42 GMT  
		Size: 20.6 KB (20616 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3` - linux; arm variant v7

```console
$ docker pull dart@sha256:b4e37648301af838972ebd5eda2440ccc3bdb0914238915ffea5d984789312a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **238.7 MB (238687384 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cee67718c810246356c2b56b91a3448419571bda4b8cc9cedadaa84d7af70cc3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:12 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:13 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:13 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:40:21 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3268acdbc7db8f53c277aba41b8c53b8e3d4a33ba8442f4c25b996c2c0485bc`  
		Last Modified: Thu, 24 Dec 2026 22:40:44 GMT  
		Size: 37.5 MB (37531766 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e18ad25374d72a5a2a84f11514fb3a0e728d183912362af32c4716cde3c5149`  
		Last Modified: Thu, 24 Dec 2026 22:40:43 GMT  
		Size: 1.3 MB (1271394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67176a23aed2052d7cabdf1f4f6058c4635c7d2e1d634984aa34fb9e89c499b6`  
		Last Modified: Thu, 24 Dec 2026 22:40:47 GMT  
		Size: 173.5 MB (173535452 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3` - unknown; unknown

```console
$ docker pull dart@sha256:8d2f87257ca72cd2c2b799a1579726fb145153963d18af9d240144d6b713a5a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6cc814c00fc93299f0d4c028f4fefe379b0d7c4c29c767a95596abc0cecc81b`

```dockerfile
```

-	Layers:
	-	`sha256:89f26d7b4b2270618b88022b22a771e448d2e5088ebaabfb7798700b47bf442d`  
		Last Modified: Thu, 24 Dec 2026 22:40:43 GMT  
		Size: 20.8 KB (20770 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:4e46ae73d416652f8ec9a33db08e0910c33f977ba25228dfff829359a953b962
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.1 MB (344064466 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3bf222683881bdc1bc2d40a25fee96d5095e2df46329b15d83cea00832862a0`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:26 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:26 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:40:38 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84e25487672435abcbe085e708fbd3ba9d87dfdaa001855bceccc032c454560c`  
		Last Modified: Thu, 24 Dec 2026 22:41:12 GMT  
		Size: 42.3 MB (42333975 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:474efaf7558407d1d2c966c8896f068f4375ad5506a06e96d8e1b1f1f5d0bbec`  
		Last Modified: Thu, 24 Dec 2026 22:41:10 GMT  
		Size: 1.6 MB (1562212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d65953b22439fd8c8ebf37fb9b17287985671e4b749432630dd6d0b1d0eb58d3`  
		Last Modified: Thu, 24 Dec 2026 22:41:15 GMT  
		Size: 269.9 MB (269883956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3` - unknown; unknown

```console
$ docker pull dart@sha256:b37d8e9d368ab2868c96c612e24136de7394eaae09b16759de72890dcb8edac5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:efde6e9ccbb8bf6c378b81871be1b949c41396d61983e481d5bb5a011651ee63`

```dockerfile
```

-	Layers:
	-	`sha256:fceed36d53a7f7b1d57db94bc429d650c5cc2c5566fb9406aa5e687262fcd48f`  
		Last Modified: Thu, 24 Dec 2026 22:41:10 GMT  
		Size: 20.8 KB (20822 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3` - linux; riscv64

```console
$ docker pull dart@sha256:dbf4f23788c9379163c3fc1a4f636d71806f8ba032e2a431c86e3d121d2e5506
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.1 MB (273115654 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:498c2315bce5b4993fbe023765912ef9947a1faaf130419e7ae69c9250888550`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 23:08:01 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 23:08:03 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Tue, 22 Dec 2026 23:08:03 GMT
ENV DART_SDK=/usr/lib/dart
# Tue, 22 Dec 2026 23:08:03 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 23:08:03 GMT
WORKDIR /root
# Tue, 22 Dec 2026 23:08:56 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:528dbc169d64a9de91561391d66684a2a95a3c56c854e03b26a565f2602d367e`  
		Last Modified: Tue, 22 Dec 2026 23:14:01 GMT  
		Size: 41.6 MB (41605908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a045da93260878a68742c15c03b7c114b7ccbf018d8840f7ba690d735bcdfca5`  
		Last Modified: Tue, 22 Dec 2026 23:13:49 GMT  
		Size: 1.6 MB (1559348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af5ebf8e16700b49ebce43c1ae6071f8fff5e8384c8c5e2058e5ecfc27dddcfa`  
		Last Modified: Tue, 22 Dec 2026 23:14:24 GMT  
		Size: 201.5 MB (201529278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3` - unknown; unknown

```console
$ docker pull dart@sha256:ca804e0fbf73dc72b67e2e0bbd7fdb80c8459e31d651e4ade000e65de44adc1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 KB (20700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2694ab173249c014c86c789f7c6db560a5acebb0fbb6862c4aea93fa71031a76`

```dockerfile
```

-	Layers:
	-	`sha256:462927ce648656a63efc3a3f45e411ab727c00dcdfaaab0b530c9023eb5e6306`  
		Last Modified: Tue, 22 Dec 2026 23:13:48 GMT  
		Size: 20.7 KB (20700 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:3-sdk`

```console
$ docker pull dart@sha256:6cf47e3b392f2960c69c59f819fa32e2476745e01ecc22d6e9ceede6b3ae9b45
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

### `dart:3-sdk` - linux; amd64

```console
$ docker pull dart@sha256:f5d6a19407db353f7e7413e1913dd57952ed3799085de01f433c8b1a8a6a3dc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.0 MB (345990837 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8901b4b73d1fd1368e91dd442d8be8e0770b1ad3e38543840e1c2ebc6cfe146c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:38:54 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:38:55 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:38:55 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:39:06 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55052bf2b529bf960ef20419549c08077fafdb6650d439564743958040dddfc3`  
		Last Modified: Thu, 24 Dec 2026 22:39:44 GMT  
		Size: 42.5 MB (42530142 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:718d89616f2c6eb73417fcecc352d5a6a45b4ff4279b8ed36d3423a522da8e69`  
		Last Modified: Thu, 24 Dec 2026 22:39:42 GMT  
		Size: 1.9 MB (1866306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ace32e6b8abbdf6275076a9d0a4d68c42c9ace98a7ddfcc804a52c03c93ab654`  
		Last Modified: Thu, 24 Dec 2026 22:39:48 GMT  
		Size: 271.7 MB (271664542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:6bdb326a33d205d90854d1766481710e7a97f4a6740cb3fdfadadc89cd40d383
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 KB (20616 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8e5edb5e6954fe0e7300acf5afbbd520b8c882d8cf3f267b35bb9061ae69e66`

```dockerfile
```

-	Layers:
	-	`sha256:9f40cc8be11a7d0117dd721bd1d68b25882a3612d4d6bb0dba8f9ab03a608946`  
		Last Modified: Thu, 24 Dec 2026 22:39:42 GMT  
		Size: 20.6 KB (20616 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3-sdk` - linux; arm variant v7

```console
$ docker pull dart@sha256:b4e37648301af838972ebd5eda2440ccc3bdb0914238915ffea5d984789312a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **238.7 MB (238687384 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cee67718c810246356c2b56b91a3448419571bda4b8cc9cedadaa84d7af70cc3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:12 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:13 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:13 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:40:21 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3268acdbc7db8f53c277aba41b8c53b8e3d4a33ba8442f4c25b996c2c0485bc`  
		Last Modified: Thu, 24 Dec 2026 22:40:44 GMT  
		Size: 37.5 MB (37531766 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e18ad25374d72a5a2a84f11514fb3a0e728d183912362af32c4716cde3c5149`  
		Last Modified: Thu, 24 Dec 2026 22:40:43 GMT  
		Size: 1.3 MB (1271394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67176a23aed2052d7cabdf1f4f6058c4635c7d2e1d634984aa34fb9e89c499b6`  
		Last Modified: Thu, 24 Dec 2026 22:40:47 GMT  
		Size: 173.5 MB (173535452 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:8d2f87257ca72cd2c2b799a1579726fb145153963d18af9d240144d6b713a5a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6cc814c00fc93299f0d4c028f4fefe379b0d7c4c29c767a95596abc0cecc81b`

```dockerfile
```

-	Layers:
	-	`sha256:89f26d7b4b2270618b88022b22a771e448d2e5088ebaabfb7798700b47bf442d`  
		Last Modified: Thu, 24 Dec 2026 22:40:43 GMT  
		Size: 20.8 KB (20770 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3-sdk` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:4e46ae73d416652f8ec9a33db08e0910c33f977ba25228dfff829359a953b962
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.1 MB (344064466 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3bf222683881bdc1bc2d40a25fee96d5095e2df46329b15d83cea00832862a0`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:26 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:26 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:40:38 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84e25487672435abcbe085e708fbd3ba9d87dfdaa001855bceccc032c454560c`  
		Last Modified: Thu, 24 Dec 2026 22:41:12 GMT  
		Size: 42.3 MB (42333975 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:474efaf7558407d1d2c966c8896f068f4375ad5506a06e96d8e1b1f1f5d0bbec`  
		Last Modified: Thu, 24 Dec 2026 22:41:10 GMT  
		Size: 1.6 MB (1562212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d65953b22439fd8c8ebf37fb9b17287985671e4b749432630dd6d0b1d0eb58d3`  
		Last Modified: Thu, 24 Dec 2026 22:41:15 GMT  
		Size: 269.9 MB (269883956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:b37d8e9d368ab2868c96c612e24136de7394eaae09b16759de72890dcb8edac5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:efde6e9ccbb8bf6c378b81871be1b949c41396d61983e481d5bb5a011651ee63`

```dockerfile
```

-	Layers:
	-	`sha256:fceed36d53a7f7b1d57db94bc429d650c5cc2c5566fb9406aa5e687262fcd48f`  
		Last Modified: Thu, 24 Dec 2026 22:41:10 GMT  
		Size: 20.8 KB (20822 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3-sdk` - linux; riscv64

```console
$ docker pull dart@sha256:dbf4f23788c9379163c3fc1a4f636d71806f8ba032e2a431c86e3d121d2e5506
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.1 MB (273115654 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:498c2315bce5b4993fbe023765912ef9947a1faaf130419e7ae69c9250888550`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 23:08:01 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 23:08:03 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Tue, 22 Dec 2026 23:08:03 GMT
ENV DART_SDK=/usr/lib/dart
# Tue, 22 Dec 2026 23:08:03 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 23:08:03 GMT
WORKDIR /root
# Tue, 22 Dec 2026 23:08:56 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:528dbc169d64a9de91561391d66684a2a95a3c56c854e03b26a565f2602d367e`  
		Last Modified: Tue, 22 Dec 2026 23:14:01 GMT  
		Size: 41.6 MB (41605908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a045da93260878a68742c15c03b7c114b7ccbf018d8840f7ba690d735bcdfca5`  
		Last Modified: Tue, 22 Dec 2026 23:13:49 GMT  
		Size: 1.6 MB (1559348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af5ebf8e16700b49ebce43c1ae6071f8fff5e8384c8c5e2058e5ecfc27dddcfa`  
		Last Modified: Tue, 22 Dec 2026 23:14:24 GMT  
		Size: 201.5 MB (201529278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:ca804e0fbf73dc72b67e2e0bbd7fdb80c8459e31d651e4ade000e65de44adc1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 KB (20700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2694ab173249c014c86c789f7c6db560a5acebb0fbb6862c4aea93fa71031a76`

```dockerfile
```

-	Layers:
	-	`sha256:462927ce648656a63efc3a3f45e411ab727c00dcdfaaab0b530c9023eb5e6306`  
		Last Modified: Tue, 22 Dec 2026 23:13:48 GMT  
		Size: 20.7 KB (20700 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:3.14`

```console
$ docker pull dart@sha256:6cf47e3b392f2960c69c59f819fa32e2476745e01ecc22d6e9ceede6b3ae9b45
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

### `dart:3.14` - linux; amd64

```console
$ docker pull dart@sha256:f5d6a19407db353f7e7413e1913dd57952ed3799085de01f433c8b1a8a6a3dc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.0 MB (345990837 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8901b4b73d1fd1368e91dd442d8be8e0770b1ad3e38543840e1c2ebc6cfe146c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:38:54 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:38:55 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:38:55 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:39:06 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55052bf2b529bf960ef20419549c08077fafdb6650d439564743958040dddfc3`  
		Last Modified: Thu, 24 Dec 2026 22:39:44 GMT  
		Size: 42.5 MB (42530142 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:718d89616f2c6eb73417fcecc352d5a6a45b4ff4279b8ed36d3423a522da8e69`  
		Last Modified: Thu, 24 Dec 2026 22:39:42 GMT  
		Size: 1.9 MB (1866306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ace32e6b8abbdf6275076a9d0a4d68c42c9ace98a7ddfcc804a52c03c93ab654`  
		Last Modified: Thu, 24 Dec 2026 22:39:48 GMT  
		Size: 271.7 MB (271664542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14` - unknown; unknown

```console
$ docker pull dart@sha256:6bdb326a33d205d90854d1766481710e7a97f4a6740cb3fdfadadc89cd40d383
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 KB (20616 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8e5edb5e6954fe0e7300acf5afbbd520b8c882d8cf3f267b35bb9061ae69e66`

```dockerfile
```

-	Layers:
	-	`sha256:9f40cc8be11a7d0117dd721bd1d68b25882a3612d4d6bb0dba8f9ab03a608946`  
		Last Modified: Thu, 24 Dec 2026 22:39:42 GMT  
		Size: 20.6 KB (20616 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.14` - linux; arm variant v7

```console
$ docker pull dart@sha256:b4e37648301af838972ebd5eda2440ccc3bdb0914238915ffea5d984789312a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **238.7 MB (238687384 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cee67718c810246356c2b56b91a3448419571bda4b8cc9cedadaa84d7af70cc3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:12 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:13 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:13 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:40:21 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3268acdbc7db8f53c277aba41b8c53b8e3d4a33ba8442f4c25b996c2c0485bc`  
		Last Modified: Thu, 24 Dec 2026 22:40:44 GMT  
		Size: 37.5 MB (37531766 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e18ad25374d72a5a2a84f11514fb3a0e728d183912362af32c4716cde3c5149`  
		Last Modified: Thu, 24 Dec 2026 22:40:43 GMT  
		Size: 1.3 MB (1271394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67176a23aed2052d7cabdf1f4f6058c4635c7d2e1d634984aa34fb9e89c499b6`  
		Last Modified: Thu, 24 Dec 2026 22:40:47 GMT  
		Size: 173.5 MB (173535452 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14` - unknown; unknown

```console
$ docker pull dart@sha256:8d2f87257ca72cd2c2b799a1579726fb145153963d18af9d240144d6b713a5a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6cc814c00fc93299f0d4c028f4fefe379b0d7c4c29c767a95596abc0cecc81b`

```dockerfile
```

-	Layers:
	-	`sha256:89f26d7b4b2270618b88022b22a771e448d2e5088ebaabfb7798700b47bf442d`  
		Last Modified: Thu, 24 Dec 2026 22:40:43 GMT  
		Size: 20.8 KB (20770 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.14` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:4e46ae73d416652f8ec9a33db08e0910c33f977ba25228dfff829359a953b962
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.1 MB (344064466 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3bf222683881bdc1bc2d40a25fee96d5095e2df46329b15d83cea00832862a0`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:26 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:26 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:40:38 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84e25487672435abcbe085e708fbd3ba9d87dfdaa001855bceccc032c454560c`  
		Last Modified: Thu, 24 Dec 2026 22:41:12 GMT  
		Size: 42.3 MB (42333975 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:474efaf7558407d1d2c966c8896f068f4375ad5506a06e96d8e1b1f1f5d0bbec`  
		Last Modified: Thu, 24 Dec 2026 22:41:10 GMT  
		Size: 1.6 MB (1562212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d65953b22439fd8c8ebf37fb9b17287985671e4b749432630dd6d0b1d0eb58d3`  
		Last Modified: Thu, 24 Dec 2026 22:41:15 GMT  
		Size: 269.9 MB (269883956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14` - unknown; unknown

```console
$ docker pull dart@sha256:b37d8e9d368ab2868c96c612e24136de7394eaae09b16759de72890dcb8edac5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:efde6e9ccbb8bf6c378b81871be1b949c41396d61983e481d5bb5a011651ee63`

```dockerfile
```

-	Layers:
	-	`sha256:fceed36d53a7f7b1d57db94bc429d650c5cc2c5566fb9406aa5e687262fcd48f`  
		Last Modified: Thu, 24 Dec 2026 22:41:10 GMT  
		Size: 20.8 KB (20822 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.14` - linux; riscv64

```console
$ docker pull dart@sha256:dbf4f23788c9379163c3fc1a4f636d71806f8ba032e2a431c86e3d121d2e5506
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.1 MB (273115654 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:498c2315bce5b4993fbe023765912ef9947a1faaf130419e7ae69c9250888550`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 23:08:01 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 23:08:03 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Tue, 22 Dec 2026 23:08:03 GMT
ENV DART_SDK=/usr/lib/dart
# Tue, 22 Dec 2026 23:08:03 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 23:08:03 GMT
WORKDIR /root
# Tue, 22 Dec 2026 23:08:56 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:528dbc169d64a9de91561391d66684a2a95a3c56c854e03b26a565f2602d367e`  
		Last Modified: Tue, 22 Dec 2026 23:14:01 GMT  
		Size: 41.6 MB (41605908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a045da93260878a68742c15c03b7c114b7ccbf018d8840f7ba690d735bcdfca5`  
		Last Modified: Tue, 22 Dec 2026 23:13:49 GMT  
		Size: 1.6 MB (1559348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af5ebf8e16700b49ebce43c1ae6071f8fff5e8384c8c5e2058e5ecfc27dddcfa`  
		Last Modified: Tue, 22 Dec 2026 23:14:24 GMT  
		Size: 201.5 MB (201529278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14` - unknown; unknown

```console
$ docker pull dart@sha256:ca804e0fbf73dc72b67e2e0bbd7fdb80c8459e31d651e4ade000e65de44adc1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 KB (20700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2694ab173249c014c86c789f7c6db560a5acebb0fbb6862c4aea93fa71031a76`

```dockerfile
```

-	Layers:
	-	`sha256:462927ce648656a63efc3a3f45e411ab727c00dcdfaaab0b530c9023eb5e6306`  
		Last Modified: Tue, 22 Dec 2026 23:13:48 GMT  
		Size: 20.7 KB (20700 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:3.14-sdk`

```console
$ docker pull dart@sha256:6cf47e3b392f2960c69c59f819fa32e2476745e01ecc22d6e9ceede6b3ae9b45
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

### `dart:3.14-sdk` - linux; amd64

```console
$ docker pull dart@sha256:f5d6a19407db353f7e7413e1913dd57952ed3799085de01f433c8b1a8a6a3dc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.0 MB (345990837 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8901b4b73d1fd1368e91dd442d8be8e0770b1ad3e38543840e1c2ebc6cfe146c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:38:54 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:38:55 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:38:55 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:39:06 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55052bf2b529bf960ef20419549c08077fafdb6650d439564743958040dddfc3`  
		Last Modified: Thu, 24 Dec 2026 22:39:44 GMT  
		Size: 42.5 MB (42530142 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:718d89616f2c6eb73417fcecc352d5a6a45b4ff4279b8ed36d3423a522da8e69`  
		Last Modified: Thu, 24 Dec 2026 22:39:42 GMT  
		Size: 1.9 MB (1866306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ace32e6b8abbdf6275076a9d0a4d68c42c9ace98a7ddfcc804a52c03c93ab654`  
		Last Modified: Thu, 24 Dec 2026 22:39:48 GMT  
		Size: 271.7 MB (271664542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:6bdb326a33d205d90854d1766481710e7a97f4a6740cb3fdfadadc89cd40d383
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 KB (20616 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8e5edb5e6954fe0e7300acf5afbbd520b8c882d8cf3f267b35bb9061ae69e66`

```dockerfile
```

-	Layers:
	-	`sha256:9f40cc8be11a7d0117dd721bd1d68b25882a3612d4d6bb0dba8f9ab03a608946`  
		Last Modified: Thu, 24 Dec 2026 22:39:42 GMT  
		Size: 20.6 KB (20616 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.14-sdk` - linux; arm variant v7

```console
$ docker pull dart@sha256:b4e37648301af838972ebd5eda2440ccc3bdb0914238915ffea5d984789312a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **238.7 MB (238687384 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cee67718c810246356c2b56b91a3448419571bda4b8cc9cedadaa84d7af70cc3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:12 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:13 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:13 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:40:21 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3268acdbc7db8f53c277aba41b8c53b8e3d4a33ba8442f4c25b996c2c0485bc`  
		Last Modified: Thu, 24 Dec 2026 22:40:44 GMT  
		Size: 37.5 MB (37531766 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e18ad25374d72a5a2a84f11514fb3a0e728d183912362af32c4716cde3c5149`  
		Last Modified: Thu, 24 Dec 2026 22:40:43 GMT  
		Size: 1.3 MB (1271394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67176a23aed2052d7cabdf1f4f6058c4635c7d2e1d634984aa34fb9e89c499b6`  
		Last Modified: Thu, 24 Dec 2026 22:40:47 GMT  
		Size: 173.5 MB (173535452 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:8d2f87257ca72cd2c2b799a1579726fb145153963d18af9d240144d6b713a5a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6cc814c00fc93299f0d4c028f4fefe379b0d7c4c29c767a95596abc0cecc81b`

```dockerfile
```

-	Layers:
	-	`sha256:89f26d7b4b2270618b88022b22a771e448d2e5088ebaabfb7798700b47bf442d`  
		Last Modified: Thu, 24 Dec 2026 22:40:43 GMT  
		Size: 20.8 KB (20770 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.14-sdk` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:4e46ae73d416652f8ec9a33db08e0910c33f977ba25228dfff829359a953b962
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.1 MB (344064466 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3bf222683881bdc1bc2d40a25fee96d5095e2df46329b15d83cea00832862a0`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:26 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:26 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:40:38 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84e25487672435abcbe085e708fbd3ba9d87dfdaa001855bceccc032c454560c`  
		Last Modified: Thu, 24 Dec 2026 22:41:12 GMT  
		Size: 42.3 MB (42333975 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:474efaf7558407d1d2c966c8896f068f4375ad5506a06e96d8e1b1f1f5d0bbec`  
		Last Modified: Thu, 24 Dec 2026 22:41:10 GMT  
		Size: 1.6 MB (1562212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d65953b22439fd8c8ebf37fb9b17287985671e4b749432630dd6d0b1d0eb58d3`  
		Last Modified: Thu, 24 Dec 2026 22:41:15 GMT  
		Size: 269.9 MB (269883956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:b37d8e9d368ab2868c96c612e24136de7394eaae09b16759de72890dcb8edac5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:efde6e9ccbb8bf6c378b81871be1b949c41396d61983e481d5bb5a011651ee63`

```dockerfile
```

-	Layers:
	-	`sha256:fceed36d53a7f7b1d57db94bc429d650c5cc2c5566fb9406aa5e687262fcd48f`  
		Last Modified: Thu, 24 Dec 2026 22:41:10 GMT  
		Size: 20.8 KB (20822 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.14-sdk` - linux; riscv64

```console
$ docker pull dart@sha256:dbf4f23788c9379163c3fc1a4f636d71806f8ba032e2a431c86e3d121d2e5506
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.1 MB (273115654 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:498c2315bce5b4993fbe023765912ef9947a1faaf130419e7ae69c9250888550`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 23:08:01 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 23:08:03 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Tue, 22 Dec 2026 23:08:03 GMT
ENV DART_SDK=/usr/lib/dart
# Tue, 22 Dec 2026 23:08:03 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 23:08:03 GMT
WORKDIR /root
# Tue, 22 Dec 2026 23:08:56 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:528dbc169d64a9de91561391d66684a2a95a3c56c854e03b26a565f2602d367e`  
		Last Modified: Tue, 22 Dec 2026 23:14:01 GMT  
		Size: 41.6 MB (41605908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a045da93260878a68742c15c03b7c114b7ccbf018d8840f7ba690d735bcdfca5`  
		Last Modified: Tue, 22 Dec 2026 23:13:49 GMT  
		Size: 1.6 MB (1559348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af5ebf8e16700b49ebce43c1ae6071f8fff5e8384c8c5e2058e5ecfc27dddcfa`  
		Last Modified: Tue, 22 Dec 2026 23:14:24 GMT  
		Size: 201.5 MB (201529278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:ca804e0fbf73dc72b67e2e0bbd7fdb80c8459e31d651e4ade000e65de44adc1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 KB (20700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2694ab173249c014c86c789f7c6db560a5acebb0fbb6862c4aea93fa71031a76`

```dockerfile
```

-	Layers:
	-	`sha256:462927ce648656a63efc3a3f45e411ab727c00dcdfaaab0b530c9023eb5e6306`  
		Last Modified: Tue, 22 Dec 2026 23:13:48 GMT  
		Size: 20.7 KB (20700 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:3.14.5`

```console
$ docker pull dart@sha256:a91df4fd82323e208b097a3546cc7c9187cd6f3256cb30ce579c1dc734da6f92
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `dart:3.14.5` - linux; amd64

```console
$ docker pull dart@sha256:f5d6a19407db353f7e7413e1913dd57952ed3799085de01f433c8b1a8a6a3dc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.0 MB (345990837 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8901b4b73d1fd1368e91dd442d8be8e0770b1ad3e38543840e1c2ebc6cfe146c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:38:54 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:38:55 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:38:55 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:39:06 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55052bf2b529bf960ef20419549c08077fafdb6650d439564743958040dddfc3`  
		Last Modified: Thu, 24 Dec 2026 22:39:44 GMT  
		Size: 42.5 MB (42530142 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:718d89616f2c6eb73417fcecc352d5a6a45b4ff4279b8ed36d3423a522da8e69`  
		Last Modified: Thu, 24 Dec 2026 22:39:42 GMT  
		Size: 1.9 MB (1866306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ace32e6b8abbdf6275076a9d0a4d68c42c9ace98a7ddfcc804a52c03c93ab654`  
		Last Modified: Thu, 24 Dec 2026 22:39:48 GMT  
		Size: 271.7 MB (271664542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14.5` - unknown; unknown

```console
$ docker pull dart@sha256:6bdb326a33d205d90854d1766481710e7a97f4a6740cb3fdfadadc89cd40d383
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 KB (20616 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8e5edb5e6954fe0e7300acf5afbbd520b8c882d8cf3f267b35bb9061ae69e66`

```dockerfile
```

-	Layers:
	-	`sha256:9f40cc8be11a7d0117dd721bd1d68b25882a3612d4d6bb0dba8f9ab03a608946`  
		Last Modified: Thu, 24 Dec 2026 22:39:42 GMT  
		Size: 20.6 KB (20616 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.14.5` - linux; arm variant v7

```console
$ docker pull dart@sha256:b4e37648301af838972ebd5eda2440ccc3bdb0914238915ffea5d984789312a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **238.7 MB (238687384 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cee67718c810246356c2b56b91a3448419571bda4b8cc9cedadaa84d7af70cc3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:12 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:13 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:13 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:40:21 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3268acdbc7db8f53c277aba41b8c53b8e3d4a33ba8442f4c25b996c2c0485bc`  
		Last Modified: Thu, 24 Dec 2026 22:40:44 GMT  
		Size: 37.5 MB (37531766 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e18ad25374d72a5a2a84f11514fb3a0e728d183912362af32c4716cde3c5149`  
		Last Modified: Thu, 24 Dec 2026 22:40:43 GMT  
		Size: 1.3 MB (1271394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67176a23aed2052d7cabdf1f4f6058c4635c7d2e1d634984aa34fb9e89c499b6`  
		Last Modified: Thu, 24 Dec 2026 22:40:47 GMT  
		Size: 173.5 MB (173535452 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14.5` - unknown; unknown

```console
$ docker pull dart@sha256:8d2f87257ca72cd2c2b799a1579726fb145153963d18af9d240144d6b713a5a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6cc814c00fc93299f0d4c028f4fefe379b0d7c4c29c767a95596abc0cecc81b`

```dockerfile
```

-	Layers:
	-	`sha256:89f26d7b4b2270618b88022b22a771e448d2e5088ebaabfb7798700b47bf442d`  
		Last Modified: Thu, 24 Dec 2026 22:40:43 GMT  
		Size: 20.8 KB (20770 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.14.5` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:4e46ae73d416652f8ec9a33db08e0910c33f977ba25228dfff829359a953b962
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.1 MB (344064466 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3bf222683881bdc1bc2d40a25fee96d5095e2df46329b15d83cea00832862a0`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:26 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:26 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:40:38 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84e25487672435abcbe085e708fbd3ba9d87dfdaa001855bceccc032c454560c`  
		Last Modified: Thu, 24 Dec 2026 22:41:12 GMT  
		Size: 42.3 MB (42333975 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:474efaf7558407d1d2c966c8896f068f4375ad5506a06e96d8e1b1f1f5d0bbec`  
		Last Modified: Thu, 24 Dec 2026 22:41:10 GMT  
		Size: 1.6 MB (1562212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d65953b22439fd8c8ebf37fb9b17287985671e4b749432630dd6d0b1d0eb58d3`  
		Last Modified: Thu, 24 Dec 2026 22:41:15 GMT  
		Size: 269.9 MB (269883956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14.5` - unknown; unknown

```console
$ docker pull dart@sha256:b37d8e9d368ab2868c96c612e24136de7394eaae09b16759de72890dcb8edac5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:efde6e9ccbb8bf6c378b81871be1b949c41396d61983e481d5bb5a011651ee63`

```dockerfile
```

-	Layers:
	-	`sha256:fceed36d53a7f7b1d57db94bc429d650c5cc2c5566fb9406aa5e687262fcd48f`  
		Last Modified: Thu, 24 Dec 2026 22:41:10 GMT  
		Size: 20.8 KB (20822 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:3.14.5-sdk`

```console
$ docker pull dart@sha256:a91df4fd82323e208b097a3546cc7c9187cd6f3256cb30ce579c1dc734da6f92
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `dart:3.14.5-sdk` - linux; amd64

```console
$ docker pull dart@sha256:f5d6a19407db353f7e7413e1913dd57952ed3799085de01f433c8b1a8a6a3dc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.0 MB (345990837 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8901b4b73d1fd1368e91dd442d8be8e0770b1ad3e38543840e1c2ebc6cfe146c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:38:54 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:38:55 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:38:55 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:39:06 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55052bf2b529bf960ef20419549c08077fafdb6650d439564743958040dddfc3`  
		Last Modified: Thu, 24 Dec 2026 22:39:44 GMT  
		Size: 42.5 MB (42530142 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:718d89616f2c6eb73417fcecc352d5a6a45b4ff4279b8ed36d3423a522da8e69`  
		Last Modified: Thu, 24 Dec 2026 22:39:42 GMT  
		Size: 1.9 MB (1866306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ace32e6b8abbdf6275076a9d0a4d68c42c9ace98a7ddfcc804a52c03c93ab654`  
		Last Modified: Thu, 24 Dec 2026 22:39:48 GMT  
		Size: 271.7 MB (271664542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14.5-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:6bdb326a33d205d90854d1766481710e7a97f4a6740cb3fdfadadc89cd40d383
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 KB (20616 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8e5edb5e6954fe0e7300acf5afbbd520b8c882d8cf3f267b35bb9061ae69e66`

```dockerfile
```

-	Layers:
	-	`sha256:9f40cc8be11a7d0117dd721bd1d68b25882a3612d4d6bb0dba8f9ab03a608946`  
		Last Modified: Thu, 24 Dec 2026 22:39:42 GMT  
		Size: 20.6 KB (20616 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.14.5-sdk` - linux; arm variant v7

```console
$ docker pull dart@sha256:b4e37648301af838972ebd5eda2440ccc3bdb0914238915ffea5d984789312a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **238.7 MB (238687384 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cee67718c810246356c2b56b91a3448419571bda4b8cc9cedadaa84d7af70cc3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:12 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:13 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:13 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:40:21 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3268acdbc7db8f53c277aba41b8c53b8e3d4a33ba8442f4c25b996c2c0485bc`  
		Last Modified: Thu, 24 Dec 2026 22:40:44 GMT  
		Size: 37.5 MB (37531766 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e18ad25374d72a5a2a84f11514fb3a0e728d183912362af32c4716cde3c5149`  
		Last Modified: Thu, 24 Dec 2026 22:40:43 GMT  
		Size: 1.3 MB (1271394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67176a23aed2052d7cabdf1f4f6058c4635c7d2e1d634984aa34fb9e89c499b6`  
		Last Modified: Thu, 24 Dec 2026 22:40:47 GMT  
		Size: 173.5 MB (173535452 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14.5-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:8d2f87257ca72cd2c2b799a1579726fb145153963d18af9d240144d6b713a5a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6cc814c00fc93299f0d4c028f4fefe379b0d7c4c29c767a95596abc0cecc81b`

```dockerfile
```

-	Layers:
	-	`sha256:89f26d7b4b2270618b88022b22a771e448d2e5088ebaabfb7798700b47bf442d`  
		Last Modified: Thu, 24 Dec 2026 22:40:43 GMT  
		Size: 20.8 KB (20770 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.14.5-sdk` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:4e46ae73d416652f8ec9a33db08e0910c33f977ba25228dfff829359a953b962
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.1 MB (344064466 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3bf222683881bdc1bc2d40a25fee96d5095e2df46329b15d83cea00832862a0`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:26 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:26 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:40:38 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84e25487672435abcbe085e708fbd3ba9d87dfdaa001855bceccc032c454560c`  
		Last Modified: Thu, 24 Dec 2026 22:41:12 GMT  
		Size: 42.3 MB (42333975 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:474efaf7558407d1d2c966c8896f068f4375ad5506a06e96d8e1b1f1f5d0bbec`  
		Last Modified: Thu, 24 Dec 2026 22:41:10 GMT  
		Size: 1.6 MB (1562212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d65953b22439fd8c8ebf37fb9b17287985671e4b749432630dd6d0b1d0eb58d3`  
		Last Modified: Thu, 24 Dec 2026 22:41:15 GMT  
		Size: 269.9 MB (269883956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14.5-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:b37d8e9d368ab2868c96c612e24136de7394eaae09b16759de72890dcb8edac5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:efde6e9ccbb8bf6c378b81871be1b949c41396d61983e481d5bb5a011651ee63`

```dockerfile
```

-	Layers:
	-	`sha256:fceed36d53a7f7b1d57db94bc429d650c5cc2c5566fb9406aa5e687262fcd48f`  
		Last Modified: Thu, 24 Dec 2026 22:41:10 GMT  
		Size: 20.8 KB (20822 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:3.15.0-235.2.beta`

```console
$ docker pull dart@sha256:31f8c10017783394612e343fbf6ac92360aacdda26976000d5879bd964abb169
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `dart:3.15.0-235.2.beta` - linux; amd64

```console
$ docker pull dart@sha256:f0a8954083a71f4dfd738849b49549ec663e911c5abba92890e0329b72e7c7e7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **304.6 MB (304557767 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:03328f0bb331c2c92b159b714a4e81fd5ab2cad863d43dc609430a7e8f6ebf61`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:38:54 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:38:55 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:38:55 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:40:04 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=d3bf1274ce15c95b141d7bf9f7f94c07805b666a86807f14bf1eae13d55836f2;             SDK_ARCH="x64";;         armhf)             DART_SHA256=bc9dd275f804468d6b99fcab8bb5fb8d5df8e11bf3ea705f57cd6dc57566c1f9;             SDK_ARCH="arm";;         arm64)             DART_SHA256=705deb1aef645ad49d3811d08964fd81c21aa4d2882e97e032e4368b89ce794c;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=4a6a9e88e204d0f3101e074a82d726923e77e0ded85210af4dd03b33fa4c0d1b;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.2.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55052bf2b529bf960ef20419549c08077fafdb6650d439564743958040dddfc3`  
		Last Modified: Thu, 24 Dec 2026 22:39:44 GMT  
		Size: 42.5 MB (42530142 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:718d89616f2c6eb73417fcecc352d5a6a45b4ff4279b8ed36d3423a522da8e69`  
		Last Modified: Thu, 24 Dec 2026 22:39:42 GMT  
		Size: 1.9 MB (1866306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbe502546e52e82bb60dacf0ab8fbc3acfeef18da5f2a7d2bca2659858565980`  
		Last Modified: Thu, 24 Dec 2026 22:40:39 GMT  
		Size: 230.2 MB (230231472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.15.0-235.2.beta` - unknown; unknown

```console
$ docker pull dart@sha256:bb72d79937f90b7c8796a2680de0e60abbcf97aaadf30f7c5a67ac43182b2936
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.9 KB (18923 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7e2c533fa28eddc0e78bab58b17bc598226576fb29ccc0785e118dd0e4b6448`

```dockerfile
```

-	Layers:
	-	`sha256:64b58f1b6309716e66746fb0ec6424ffbdc3d8b983a1d86bb6d191126901ab9a`  
		Last Modified: Thu, 24 Dec 2026 22:40:34 GMT  
		Size: 18.9 KB (18923 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.15.0-235.2.beta` - linux; arm variant v7

```console
$ docker pull dart@sha256:9e5d37da327ffe5c003b62483ebcf2faae6812ce4e598f9ba8375948f887d290
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.7 MB (231695433 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a13425801fd0f67f4225f7eefe75c9b2d71a9ce27171c15b045b172c100a6a5f`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:12 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:13 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:13 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:41:01 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=d3bf1274ce15c95b141d7bf9f7f94c07805b666a86807f14bf1eae13d55836f2;             SDK_ARCH="x64";;         armhf)             DART_SHA256=bc9dd275f804468d6b99fcab8bb5fb8d5df8e11bf3ea705f57cd6dc57566c1f9;             SDK_ARCH="arm";;         arm64)             DART_SHA256=705deb1aef645ad49d3811d08964fd81c21aa4d2882e97e032e4368b89ce794c;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=4a6a9e88e204d0f3101e074a82d726923e77e0ded85210af4dd03b33fa4c0d1b;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.2.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3268acdbc7db8f53c277aba41b8c53b8e3d4a33ba8442f4c25b996c2c0485bc`  
		Last Modified: Thu, 24 Dec 2026 22:40:44 GMT  
		Size: 37.5 MB (37531766 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e18ad25374d72a5a2a84f11514fb3a0e728d183912362af32c4716cde3c5149`  
		Last Modified: Thu, 24 Dec 2026 22:40:43 GMT  
		Size: 1.3 MB (1271394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5afc3d4fb0dff73aebee03ea8f388f954d4cbd62af53e300cfff72ef001ba02b`  
		Last Modified: Thu, 24 Dec 2026 22:41:26 GMT  
		Size: 166.5 MB (166543501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.15.0-235.2.beta` - unknown; unknown

```console
$ docker pull dart@sha256:6ae33a8d978c87ca32c7e2b506ee38a06f2331a0e170b9943a05ff1617effbda
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.0 KB (19029 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c9f8c55fa406aefc1ff88a850e514cdbfa2bce1b88ac232b6a6138f591d2cd5`

```dockerfile
```

-	Layers:
	-	`sha256:1344e9fe429949dd314457f09eea778dc9df0bc5cbbce599d37b626c9856788a`  
		Last Modified: Thu, 24 Dec 2026 22:41:22 GMT  
		Size: 19.0 KB (19029 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.15.0-235.2.beta` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:b453397652e9f927f5dc8a4bd32f11cfdd875b713a7d63c470e9ca51c022d3bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **302.7 MB (302710154 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d98214a08f92dbf99a0e958a6e9962fe593f27558bc1a9d8edbb1164dd070cf4`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:26 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:26 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:41:32 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=d3bf1274ce15c95b141d7bf9f7f94c07805b666a86807f14bf1eae13d55836f2;             SDK_ARCH="x64";;         armhf)             DART_SHA256=bc9dd275f804468d6b99fcab8bb5fb8d5df8e11bf3ea705f57cd6dc57566c1f9;             SDK_ARCH="arm";;         arm64)             DART_SHA256=705deb1aef645ad49d3811d08964fd81c21aa4d2882e97e032e4368b89ce794c;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=4a6a9e88e204d0f3101e074a82d726923e77e0ded85210af4dd03b33fa4c0d1b;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.2.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84e25487672435abcbe085e708fbd3ba9d87dfdaa001855bceccc032c454560c`  
		Last Modified: Thu, 24 Dec 2026 22:41:12 GMT  
		Size: 42.3 MB (42333975 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:474efaf7558407d1d2c966c8896f068f4375ad5506a06e96d8e1b1f1f5d0bbec`  
		Last Modified: Thu, 24 Dec 2026 22:41:10 GMT  
		Size: 1.6 MB (1562212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebe4461259d32044c2a7ffcf48e95ff16dc096b4254e3c3c506f74c9bcf337e8`  
		Last Modified: Thu, 24 Dec 2026 22:42:06 GMT  
		Size: 228.5 MB (228529644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.15.0-235.2.beta` - unknown; unknown

```console
$ docker pull dart@sha256:9fc3dcafa7cf0152b0be31b9b69efc96ab84a1a7f184ba5e27261f06dbeacba9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.1 KB (19057 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d52adf60223c8089d7869c60118233db5138c3214f3fd357df819aa362b13b2`

```dockerfile
```

-	Layers:
	-	`sha256:f2f5aa446a02509cc12ddacc20dfce2313dbb579d8c7d3c63f427b4f17ba1cee`  
		Last Modified: Thu, 24 Dec 2026 22:42:01 GMT  
		Size: 19.1 KB (19057 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:3.15.0-235.2.beta-sdk`

```console
$ docker pull dart@sha256:31f8c10017783394612e343fbf6ac92360aacdda26976000d5879bd964abb169
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `dart:3.15.0-235.2.beta-sdk` - linux; amd64

```console
$ docker pull dart@sha256:f0a8954083a71f4dfd738849b49549ec663e911c5abba92890e0329b72e7c7e7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **304.6 MB (304557767 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:03328f0bb331c2c92b159b714a4e81fd5ab2cad863d43dc609430a7e8f6ebf61`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:38:54 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:38:55 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:38:55 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:40:04 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=d3bf1274ce15c95b141d7bf9f7f94c07805b666a86807f14bf1eae13d55836f2;             SDK_ARCH="x64";;         armhf)             DART_SHA256=bc9dd275f804468d6b99fcab8bb5fb8d5df8e11bf3ea705f57cd6dc57566c1f9;             SDK_ARCH="arm";;         arm64)             DART_SHA256=705deb1aef645ad49d3811d08964fd81c21aa4d2882e97e032e4368b89ce794c;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=4a6a9e88e204d0f3101e074a82d726923e77e0ded85210af4dd03b33fa4c0d1b;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.2.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55052bf2b529bf960ef20419549c08077fafdb6650d439564743958040dddfc3`  
		Last Modified: Thu, 24 Dec 2026 22:39:44 GMT  
		Size: 42.5 MB (42530142 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:718d89616f2c6eb73417fcecc352d5a6a45b4ff4279b8ed36d3423a522da8e69`  
		Last Modified: Thu, 24 Dec 2026 22:39:42 GMT  
		Size: 1.9 MB (1866306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbe502546e52e82bb60dacf0ab8fbc3acfeef18da5f2a7d2bca2659858565980`  
		Last Modified: Thu, 24 Dec 2026 22:40:39 GMT  
		Size: 230.2 MB (230231472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.15.0-235.2.beta-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:bb72d79937f90b7c8796a2680de0e60abbcf97aaadf30f7c5a67ac43182b2936
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.9 KB (18923 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7e2c533fa28eddc0e78bab58b17bc598226576fb29ccc0785e118dd0e4b6448`

```dockerfile
```

-	Layers:
	-	`sha256:64b58f1b6309716e66746fb0ec6424ffbdc3d8b983a1d86bb6d191126901ab9a`  
		Last Modified: Thu, 24 Dec 2026 22:40:34 GMT  
		Size: 18.9 KB (18923 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.15.0-235.2.beta-sdk` - linux; arm variant v7

```console
$ docker pull dart@sha256:9e5d37da327ffe5c003b62483ebcf2faae6812ce4e598f9ba8375948f887d290
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.7 MB (231695433 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a13425801fd0f67f4225f7eefe75c9b2d71a9ce27171c15b045b172c100a6a5f`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:12 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:13 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:13 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:41:01 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=d3bf1274ce15c95b141d7bf9f7f94c07805b666a86807f14bf1eae13d55836f2;             SDK_ARCH="x64";;         armhf)             DART_SHA256=bc9dd275f804468d6b99fcab8bb5fb8d5df8e11bf3ea705f57cd6dc57566c1f9;             SDK_ARCH="arm";;         arm64)             DART_SHA256=705deb1aef645ad49d3811d08964fd81c21aa4d2882e97e032e4368b89ce794c;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=4a6a9e88e204d0f3101e074a82d726923e77e0ded85210af4dd03b33fa4c0d1b;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.2.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3268acdbc7db8f53c277aba41b8c53b8e3d4a33ba8442f4c25b996c2c0485bc`  
		Last Modified: Thu, 24 Dec 2026 22:40:44 GMT  
		Size: 37.5 MB (37531766 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e18ad25374d72a5a2a84f11514fb3a0e728d183912362af32c4716cde3c5149`  
		Last Modified: Thu, 24 Dec 2026 22:40:43 GMT  
		Size: 1.3 MB (1271394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5afc3d4fb0dff73aebee03ea8f388f954d4cbd62af53e300cfff72ef001ba02b`  
		Last Modified: Thu, 24 Dec 2026 22:41:26 GMT  
		Size: 166.5 MB (166543501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.15.0-235.2.beta-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:6ae33a8d978c87ca32c7e2b506ee38a06f2331a0e170b9943a05ff1617effbda
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.0 KB (19029 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c9f8c55fa406aefc1ff88a850e514cdbfa2bce1b88ac232b6a6138f591d2cd5`

```dockerfile
```

-	Layers:
	-	`sha256:1344e9fe429949dd314457f09eea778dc9df0bc5cbbce599d37b626c9856788a`  
		Last Modified: Thu, 24 Dec 2026 22:41:22 GMT  
		Size: 19.0 KB (19029 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.15.0-235.2.beta-sdk` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:b453397652e9f927f5dc8a4bd32f11cfdd875b713a7d63c470e9ca51c022d3bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **302.7 MB (302710154 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d98214a08f92dbf99a0e958a6e9962fe593f27558bc1a9d8edbb1164dd070cf4`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:26 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:26 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:41:32 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=d3bf1274ce15c95b141d7bf9f7f94c07805b666a86807f14bf1eae13d55836f2;             SDK_ARCH="x64";;         armhf)             DART_SHA256=bc9dd275f804468d6b99fcab8bb5fb8d5df8e11bf3ea705f57cd6dc57566c1f9;             SDK_ARCH="arm";;         arm64)             DART_SHA256=705deb1aef645ad49d3811d08964fd81c21aa4d2882e97e032e4368b89ce794c;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=4a6a9e88e204d0f3101e074a82d726923e77e0ded85210af4dd03b33fa4c0d1b;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.2.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84e25487672435abcbe085e708fbd3ba9d87dfdaa001855bceccc032c454560c`  
		Last Modified: Thu, 24 Dec 2026 22:41:12 GMT  
		Size: 42.3 MB (42333975 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:474efaf7558407d1d2c966c8896f068f4375ad5506a06e96d8e1b1f1f5d0bbec`  
		Last Modified: Thu, 24 Dec 2026 22:41:10 GMT  
		Size: 1.6 MB (1562212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebe4461259d32044c2a7ffcf48e95ff16dc096b4254e3c3c506f74c9bcf337e8`  
		Last Modified: Thu, 24 Dec 2026 22:42:06 GMT  
		Size: 228.5 MB (228529644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.15.0-235.2.beta-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:9fc3dcafa7cf0152b0be31b9b69efc96ab84a1a7f184ba5e27261f06dbeacba9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.1 KB (19057 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d52adf60223c8089d7869c60118233db5138c3214f3fd357df819aa362b13b2`

```dockerfile
```

-	Layers:
	-	`sha256:f2f5aa446a02509cc12ddacc20dfce2313dbb579d8c7d3c63f427b4f17ba1cee`  
		Last Modified: Thu, 24 Dec 2026 22:42:01 GMT  
		Size: 19.1 KB (19057 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:beta`

```console
$ docker pull dart@sha256:fef40af63ca6fdd0b6899658ee2642889c638dce6f8f3f56d195ac2baea0ff1e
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

### `dart:beta` - linux; amd64

```console
$ docker pull dart@sha256:f0a8954083a71f4dfd738849b49549ec663e911c5abba92890e0329b72e7c7e7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **304.6 MB (304557767 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:03328f0bb331c2c92b159b714a4e81fd5ab2cad863d43dc609430a7e8f6ebf61`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:38:54 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:38:55 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:38:55 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:40:04 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=d3bf1274ce15c95b141d7bf9f7f94c07805b666a86807f14bf1eae13d55836f2;             SDK_ARCH="x64";;         armhf)             DART_SHA256=bc9dd275f804468d6b99fcab8bb5fb8d5df8e11bf3ea705f57cd6dc57566c1f9;             SDK_ARCH="arm";;         arm64)             DART_SHA256=705deb1aef645ad49d3811d08964fd81c21aa4d2882e97e032e4368b89ce794c;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=4a6a9e88e204d0f3101e074a82d726923e77e0ded85210af4dd03b33fa4c0d1b;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.2.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55052bf2b529bf960ef20419549c08077fafdb6650d439564743958040dddfc3`  
		Last Modified: Thu, 24 Dec 2026 22:39:44 GMT  
		Size: 42.5 MB (42530142 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:718d89616f2c6eb73417fcecc352d5a6a45b4ff4279b8ed36d3423a522da8e69`  
		Last Modified: Thu, 24 Dec 2026 22:39:42 GMT  
		Size: 1.9 MB (1866306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbe502546e52e82bb60dacf0ab8fbc3acfeef18da5f2a7d2bca2659858565980`  
		Last Modified: Thu, 24 Dec 2026 22:40:39 GMT  
		Size: 230.2 MB (230231472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:beta` - unknown; unknown

```console
$ docker pull dart@sha256:bb72d79937f90b7c8796a2680de0e60abbcf97aaadf30f7c5a67ac43182b2936
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.9 KB (18923 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7e2c533fa28eddc0e78bab58b17bc598226576fb29ccc0785e118dd0e4b6448`

```dockerfile
```

-	Layers:
	-	`sha256:64b58f1b6309716e66746fb0ec6424ffbdc3d8b983a1d86bb6d191126901ab9a`  
		Last Modified: Thu, 24 Dec 2026 22:40:34 GMT  
		Size: 18.9 KB (18923 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:beta` - linux; arm variant v7

```console
$ docker pull dart@sha256:9e5d37da327ffe5c003b62483ebcf2faae6812ce4e598f9ba8375948f887d290
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.7 MB (231695433 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a13425801fd0f67f4225f7eefe75c9b2d71a9ce27171c15b045b172c100a6a5f`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:12 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:13 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:13 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:41:01 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=d3bf1274ce15c95b141d7bf9f7f94c07805b666a86807f14bf1eae13d55836f2;             SDK_ARCH="x64";;         armhf)             DART_SHA256=bc9dd275f804468d6b99fcab8bb5fb8d5df8e11bf3ea705f57cd6dc57566c1f9;             SDK_ARCH="arm";;         arm64)             DART_SHA256=705deb1aef645ad49d3811d08964fd81c21aa4d2882e97e032e4368b89ce794c;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=4a6a9e88e204d0f3101e074a82d726923e77e0ded85210af4dd03b33fa4c0d1b;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.2.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3268acdbc7db8f53c277aba41b8c53b8e3d4a33ba8442f4c25b996c2c0485bc`  
		Last Modified: Thu, 24 Dec 2026 22:40:44 GMT  
		Size: 37.5 MB (37531766 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e18ad25374d72a5a2a84f11514fb3a0e728d183912362af32c4716cde3c5149`  
		Last Modified: Thu, 24 Dec 2026 22:40:43 GMT  
		Size: 1.3 MB (1271394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5afc3d4fb0dff73aebee03ea8f388f954d4cbd62af53e300cfff72ef001ba02b`  
		Last Modified: Thu, 24 Dec 2026 22:41:26 GMT  
		Size: 166.5 MB (166543501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:beta` - unknown; unknown

```console
$ docker pull dart@sha256:6ae33a8d978c87ca32c7e2b506ee38a06f2331a0e170b9943a05ff1617effbda
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.0 KB (19029 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c9f8c55fa406aefc1ff88a850e514cdbfa2bce1b88ac232b6a6138f591d2cd5`

```dockerfile
```

-	Layers:
	-	`sha256:1344e9fe429949dd314457f09eea778dc9df0bc5cbbce599d37b626c9856788a`  
		Last Modified: Thu, 24 Dec 2026 22:41:22 GMT  
		Size: 19.0 KB (19029 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:beta` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:b453397652e9f927f5dc8a4bd32f11cfdd875b713a7d63c470e9ca51c022d3bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **302.7 MB (302710154 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d98214a08f92dbf99a0e958a6e9962fe593f27558bc1a9d8edbb1164dd070cf4`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:26 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:26 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:41:32 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=d3bf1274ce15c95b141d7bf9f7f94c07805b666a86807f14bf1eae13d55836f2;             SDK_ARCH="x64";;         armhf)             DART_SHA256=bc9dd275f804468d6b99fcab8bb5fb8d5df8e11bf3ea705f57cd6dc57566c1f9;             SDK_ARCH="arm";;         arm64)             DART_SHA256=705deb1aef645ad49d3811d08964fd81c21aa4d2882e97e032e4368b89ce794c;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=4a6a9e88e204d0f3101e074a82d726923e77e0ded85210af4dd03b33fa4c0d1b;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.2.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84e25487672435abcbe085e708fbd3ba9d87dfdaa001855bceccc032c454560c`  
		Last Modified: Thu, 24 Dec 2026 22:41:12 GMT  
		Size: 42.3 MB (42333975 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:474efaf7558407d1d2c966c8896f068f4375ad5506a06e96d8e1b1f1f5d0bbec`  
		Last Modified: Thu, 24 Dec 2026 22:41:10 GMT  
		Size: 1.6 MB (1562212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebe4461259d32044c2a7ffcf48e95ff16dc096b4254e3c3c506f74c9bcf337e8`  
		Last Modified: Thu, 24 Dec 2026 22:42:06 GMT  
		Size: 228.5 MB (228529644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:beta` - unknown; unknown

```console
$ docker pull dart@sha256:9fc3dcafa7cf0152b0be31b9b69efc96ab84a1a7f184ba5e27261f06dbeacba9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.1 KB (19057 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d52adf60223c8089d7869c60118233db5138c3214f3fd357df819aa362b13b2`

```dockerfile
```

-	Layers:
	-	`sha256:f2f5aa446a02509cc12ddacc20dfce2313dbb579d8c7d3c63f427b4f17ba1cee`  
		Last Modified: Thu, 24 Dec 2026 22:42:01 GMT  
		Size: 19.1 KB (19057 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:beta` - linux; riscv64

```console
$ docker pull dart@sha256:ea5cf847888868af0adddb1d1db9530801e3ffe538e16987b2699f8d6b035dbe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **253.3 MB (253307988 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ca801c535e2cc462aa2d1225393e78a648bda927bd1e08e07f5b99b82f88275`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 23:08:01 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 23:08:03 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Tue, 22 Dec 2026 23:08:03 GMT
ENV DART_SDK=/usr/lib/dart
# Tue, 22 Dec 2026 23:08:03 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 23:08:03 GMT
WORKDIR /root
# Tue, 22 Dec 2026 23:15:59 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=f94a3570d44ff715772a132f50b602d5250c890e7f5b601b5ad2f8c7e8577c22;             SDK_ARCH="x64";;         armhf)             DART_SHA256=8526f83d863a7fe68603344faf87542fac00f07db24e5d13dc6c748b712987f0;             SDK_ARCH="arm";;         arm64)             DART_SHA256=c9ddbd2c49cc1793a74e59bd76952ce4f9d1e1fbabd862b1df2684f421e50846;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=b41cdde7d56a0511d0a0109e3c014b7946222614a7232c665f1d5adba734df13;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.1.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:528dbc169d64a9de91561391d66684a2a95a3c56c854e03b26a565f2602d367e`  
		Last Modified: Tue, 22 Dec 2026 23:14:01 GMT  
		Size: 41.6 MB (41605908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a045da93260878a68742c15c03b7c114b7ccbf018d8840f7ba690d735bcdfca5`  
		Last Modified: Tue, 22 Dec 2026 23:13:49 GMT  
		Size: 1.6 MB (1559348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:757a7eb1f88387e0bced9c9aa3ab26fa0c2cfb6006091a5ef3f118ccbddab966`  
		Last Modified: Tue, 22 Dec 2026 23:20:48 GMT  
		Size: 181.7 MB (181721612 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:beta` - unknown; unknown

```console
$ docker pull dart@sha256:6388b05852cbc4d445187c1f80b0cf4bb58ca0e74b5fbd35dbd2131f86459f1e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.0 KB (18971 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fa984cdc5e9a3c63407cfc42867c19753010980457b9c400f06a44ab615dfd62`

```dockerfile
```

-	Layers:
	-	`sha256:7ce5fdc71f39ea1b44b721b0ece9e36cdc195616de8197309f4174f6f2d83515`  
		Last Modified: Tue, 22 Dec 2026 23:20:21 GMT  
		Size: 19.0 KB (18971 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:beta-sdk`

```console
$ docker pull dart@sha256:fef40af63ca6fdd0b6899658ee2642889c638dce6f8f3f56d195ac2baea0ff1e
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
$ docker pull dart@sha256:f0a8954083a71f4dfd738849b49549ec663e911c5abba92890e0329b72e7c7e7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **304.6 MB (304557767 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:03328f0bb331c2c92b159b714a4e81fd5ab2cad863d43dc609430a7e8f6ebf61`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:38:54 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:38:55 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:38:55 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:40:04 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=d3bf1274ce15c95b141d7bf9f7f94c07805b666a86807f14bf1eae13d55836f2;             SDK_ARCH="x64";;         armhf)             DART_SHA256=bc9dd275f804468d6b99fcab8bb5fb8d5df8e11bf3ea705f57cd6dc57566c1f9;             SDK_ARCH="arm";;         arm64)             DART_SHA256=705deb1aef645ad49d3811d08964fd81c21aa4d2882e97e032e4368b89ce794c;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=4a6a9e88e204d0f3101e074a82d726923e77e0ded85210af4dd03b33fa4c0d1b;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.2.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55052bf2b529bf960ef20419549c08077fafdb6650d439564743958040dddfc3`  
		Last Modified: Thu, 24 Dec 2026 22:39:44 GMT  
		Size: 42.5 MB (42530142 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:718d89616f2c6eb73417fcecc352d5a6a45b4ff4279b8ed36d3423a522da8e69`  
		Last Modified: Thu, 24 Dec 2026 22:39:42 GMT  
		Size: 1.9 MB (1866306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbe502546e52e82bb60dacf0ab8fbc3acfeef18da5f2a7d2bca2659858565980`  
		Last Modified: Thu, 24 Dec 2026 22:40:39 GMT  
		Size: 230.2 MB (230231472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:beta-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:bb72d79937f90b7c8796a2680de0e60abbcf97aaadf30f7c5a67ac43182b2936
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.9 KB (18923 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7e2c533fa28eddc0e78bab58b17bc598226576fb29ccc0785e118dd0e4b6448`

```dockerfile
```

-	Layers:
	-	`sha256:64b58f1b6309716e66746fb0ec6424ffbdc3d8b983a1d86bb6d191126901ab9a`  
		Last Modified: Thu, 24 Dec 2026 22:40:34 GMT  
		Size: 18.9 KB (18923 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:beta-sdk` - linux; arm variant v7

```console
$ docker pull dart@sha256:9e5d37da327ffe5c003b62483ebcf2faae6812ce4e598f9ba8375948f887d290
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.7 MB (231695433 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a13425801fd0f67f4225f7eefe75c9b2d71a9ce27171c15b045b172c100a6a5f`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:12 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:13 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:13 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:41:01 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=d3bf1274ce15c95b141d7bf9f7f94c07805b666a86807f14bf1eae13d55836f2;             SDK_ARCH="x64";;         armhf)             DART_SHA256=bc9dd275f804468d6b99fcab8bb5fb8d5df8e11bf3ea705f57cd6dc57566c1f9;             SDK_ARCH="arm";;         arm64)             DART_SHA256=705deb1aef645ad49d3811d08964fd81c21aa4d2882e97e032e4368b89ce794c;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=4a6a9e88e204d0f3101e074a82d726923e77e0ded85210af4dd03b33fa4c0d1b;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.2.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3268acdbc7db8f53c277aba41b8c53b8e3d4a33ba8442f4c25b996c2c0485bc`  
		Last Modified: Thu, 24 Dec 2026 22:40:44 GMT  
		Size: 37.5 MB (37531766 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e18ad25374d72a5a2a84f11514fb3a0e728d183912362af32c4716cde3c5149`  
		Last Modified: Thu, 24 Dec 2026 22:40:43 GMT  
		Size: 1.3 MB (1271394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5afc3d4fb0dff73aebee03ea8f388f954d4cbd62af53e300cfff72ef001ba02b`  
		Last Modified: Thu, 24 Dec 2026 22:41:26 GMT  
		Size: 166.5 MB (166543501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:beta-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:6ae33a8d978c87ca32c7e2b506ee38a06f2331a0e170b9943a05ff1617effbda
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.0 KB (19029 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c9f8c55fa406aefc1ff88a850e514cdbfa2bce1b88ac232b6a6138f591d2cd5`

```dockerfile
```

-	Layers:
	-	`sha256:1344e9fe429949dd314457f09eea778dc9df0bc5cbbce599d37b626c9856788a`  
		Last Modified: Thu, 24 Dec 2026 22:41:22 GMT  
		Size: 19.0 KB (19029 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:beta-sdk` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:b453397652e9f927f5dc8a4bd32f11cfdd875b713a7d63c470e9ca51c022d3bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **302.7 MB (302710154 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d98214a08f92dbf99a0e958a6e9962fe593f27558bc1a9d8edbb1164dd070cf4`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:26 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:26 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:41:32 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=d3bf1274ce15c95b141d7bf9f7f94c07805b666a86807f14bf1eae13d55836f2;             SDK_ARCH="x64";;         armhf)             DART_SHA256=bc9dd275f804468d6b99fcab8bb5fb8d5df8e11bf3ea705f57cd6dc57566c1f9;             SDK_ARCH="arm";;         arm64)             DART_SHA256=705deb1aef645ad49d3811d08964fd81c21aa4d2882e97e032e4368b89ce794c;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=4a6a9e88e204d0f3101e074a82d726923e77e0ded85210af4dd03b33fa4c0d1b;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.2.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84e25487672435abcbe085e708fbd3ba9d87dfdaa001855bceccc032c454560c`  
		Last Modified: Thu, 24 Dec 2026 22:41:12 GMT  
		Size: 42.3 MB (42333975 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:474efaf7558407d1d2c966c8896f068f4375ad5506a06e96d8e1b1f1f5d0bbec`  
		Last Modified: Thu, 24 Dec 2026 22:41:10 GMT  
		Size: 1.6 MB (1562212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebe4461259d32044c2a7ffcf48e95ff16dc096b4254e3c3c506f74c9bcf337e8`  
		Last Modified: Thu, 24 Dec 2026 22:42:06 GMT  
		Size: 228.5 MB (228529644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:beta-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:9fc3dcafa7cf0152b0be31b9b69efc96ab84a1a7f184ba5e27261f06dbeacba9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.1 KB (19057 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d52adf60223c8089d7869c60118233db5138c3214f3fd357df819aa362b13b2`

```dockerfile
```

-	Layers:
	-	`sha256:f2f5aa446a02509cc12ddacc20dfce2313dbb579d8c7d3c63f427b4f17ba1cee`  
		Last Modified: Thu, 24 Dec 2026 22:42:01 GMT  
		Size: 19.1 KB (19057 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:beta-sdk` - linux; riscv64

```console
$ docker pull dart@sha256:ea5cf847888868af0adddb1d1db9530801e3ffe538e16987b2699f8d6b035dbe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **253.3 MB (253307988 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ca801c535e2cc462aa2d1225393e78a648bda927bd1e08e07f5b99b82f88275`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 23:08:01 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 23:08:03 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Tue, 22 Dec 2026 23:08:03 GMT
ENV DART_SDK=/usr/lib/dart
# Tue, 22 Dec 2026 23:08:03 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 23:08:03 GMT
WORKDIR /root
# Tue, 22 Dec 2026 23:15:59 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=f94a3570d44ff715772a132f50b602d5250c890e7f5b601b5ad2f8c7e8577c22;             SDK_ARCH="x64";;         armhf)             DART_SHA256=8526f83d863a7fe68603344faf87542fac00f07db24e5d13dc6c748b712987f0;             SDK_ARCH="arm";;         arm64)             DART_SHA256=c9ddbd2c49cc1793a74e59bd76952ce4f9d1e1fbabd862b1df2684f421e50846;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=b41cdde7d56a0511d0a0109e3c014b7946222614a7232c665f1d5adba734df13;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.1.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:528dbc169d64a9de91561391d66684a2a95a3c56c854e03b26a565f2602d367e`  
		Last Modified: Tue, 22 Dec 2026 23:14:01 GMT  
		Size: 41.6 MB (41605908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a045da93260878a68742c15c03b7c114b7ccbf018d8840f7ba690d735bcdfca5`  
		Last Modified: Tue, 22 Dec 2026 23:13:49 GMT  
		Size: 1.6 MB (1559348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:757a7eb1f88387e0bced9c9aa3ab26fa0c2cfb6006091a5ef3f118ccbddab966`  
		Last Modified: Tue, 22 Dec 2026 23:20:48 GMT  
		Size: 181.7 MB (181721612 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:beta-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:6388b05852cbc4d445187c1f80b0cf4bb58ca0e74b5fbd35dbd2131f86459f1e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.0 KB (18971 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fa984cdc5e9a3c63407cfc42867c19753010980457b9c400f06a44ab615dfd62`

```dockerfile
```

-	Layers:
	-	`sha256:7ce5fdc71f39ea1b44b721b0ece9e36cdc195616de8197309f4174f6f2d83515`  
		Last Modified: Tue, 22 Dec 2026 23:20:21 GMT  
		Size: 19.0 KB (18971 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:latest`

```console
$ docker pull dart@sha256:6cf47e3b392f2960c69c59f819fa32e2476745e01ecc22d6e9ceede6b3ae9b45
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

### `dart:latest` - linux; amd64

```console
$ docker pull dart@sha256:f5d6a19407db353f7e7413e1913dd57952ed3799085de01f433c8b1a8a6a3dc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.0 MB (345990837 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8901b4b73d1fd1368e91dd442d8be8e0770b1ad3e38543840e1c2ebc6cfe146c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:38:54 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:38:55 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:38:55 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:39:06 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55052bf2b529bf960ef20419549c08077fafdb6650d439564743958040dddfc3`  
		Last Modified: Thu, 24 Dec 2026 22:39:44 GMT  
		Size: 42.5 MB (42530142 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:718d89616f2c6eb73417fcecc352d5a6a45b4ff4279b8ed36d3423a522da8e69`  
		Last Modified: Thu, 24 Dec 2026 22:39:42 GMT  
		Size: 1.9 MB (1866306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ace32e6b8abbdf6275076a9d0a4d68c42c9ace98a7ddfcc804a52c03c93ab654`  
		Last Modified: Thu, 24 Dec 2026 22:39:48 GMT  
		Size: 271.7 MB (271664542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:latest` - unknown; unknown

```console
$ docker pull dart@sha256:6bdb326a33d205d90854d1766481710e7a97f4a6740cb3fdfadadc89cd40d383
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 KB (20616 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8e5edb5e6954fe0e7300acf5afbbd520b8c882d8cf3f267b35bb9061ae69e66`

```dockerfile
```

-	Layers:
	-	`sha256:9f40cc8be11a7d0117dd721bd1d68b25882a3612d4d6bb0dba8f9ab03a608946`  
		Last Modified: Thu, 24 Dec 2026 22:39:42 GMT  
		Size: 20.6 KB (20616 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:latest` - linux; arm variant v7

```console
$ docker pull dart@sha256:b4e37648301af838972ebd5eda2440ccc3bdb0914238915ffea5d984789312a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **238.7 MB (238687384 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cee67718c810246356c2b56b91a3448419571bda4b8cc9cedadaa84d7af70cc3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:12 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:13 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:13 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:40:21 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3268acdbc7db8f53c277aba41b8c53b8e3d4a33ba8442f4c25b996c2c0485bc`  
		Last Modified: Thu, 24 Dec 2026 22:40:44 GMT  
		Size: 37.5 MB (37531766 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e18ad25374d72a5a2a84f11514fb3a0e728d183912362af32c4716cde3c5149`  
		Last Modified: Thu, 24 Dec 2026 22:40:43 GMT  
		Size: 1.3 MB (1271394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67176a23aed2052d7cabdf1f4f6058c4635c7d2e1d634984aa34fb9e89c499b6`  
		Last Modified: Thu, 24 Dec 2026 22:40:47 GMT  
		Size: 173.5 MB (173535452 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:latest` - unknown; unknown

```console
$ docker pull dart@sha256:8d2f87257ca72cd2c2b799a1579726fb145153963d18af9d240144d6b713a5a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6cc814c00fc93299f0d4c028f4fefe379b0d7c4c29c767a95596abc0cecc81b`

```dockerfile
```

-	Layers:
	-	`sha256:89f26d7b4b2270618b88022b22a771e448d2e5088ebaabfb7798700b47bf442d`  
		Last Modified: Thu, 24 Dec 2026 22:40:43 GMT  
		Size: 20.8 KB (20770 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:latest` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:4e46ae73d416652f8ec9a33db08e0910c33f977ba25228dfff829359a953b962
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.1 MB (344064466 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3bf222683881bdc1bc2d40a25fee96d5095e2df46329b15d83cea00832862a0`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:26 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:26 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:40:38 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84e25487672435abcbe085e708fbd3ba9d87dfdaa001855bceccc032c454560c`  
		Last Modified: Thu, 24 Dec 2026 22:41:12 GMT  
		Size: 42.3 MB (42333975 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:474efaf7558407d1d2c966c8896f068f4375ad5506a06e96d8e1b1f1f5d0bbec`  
		Last Modified: Thu, 24 Dec 2026 22:41:10 GMT  
		Size: 1.6 MB (1562212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d65953b22439fd8c8ebf37fb9b17287985671e4b749432630dd6d0b1d0eb58d3`  
		Last Modified: Thu, 24 Dec 2026 22:41:15 GMT  
		Size: 269.9 MB (269883956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:latest` - unknown; unknown

```console
$ docker pull dart@sha256:b37d8e9d368ab2868c96c612e24136de7394eaae09b16759de72890dcb8edac5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:efde6e9ccbb8bf6c378b81871be1b949c41396d61983e481d5bb5a011651ee63`

```dockerfile
```

-	Layers:
	-	`sha256:fceed36d53a7f7b1d57db94bc429d650c5cc2c5566fb9406aa5e687262fcd48f`  
		Last Modified: Thu, 24 Dec 2026 22:41:10 GMT  
		Size: 20.8 KB (20822 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:latest` - linux; riscv64

```console
$ docker pull dart@sha256:dbf4f23788c9379163c3fc1a4f636d71806f8ba032e2a431c86e3d121d2e5506
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.1 MB (273115654 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:498c2315bce5b4993fbe023765912ef9947a1faaf130419e7ae69c9250888550`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 23:08:01 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 23:08:03 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Tue, 22 Dec 2026 23:08:03 GMT
ENV DART_SDK=/usr/lib/dart
# Tue, 22 Dec 2026 23:08:03 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 23:08:03 GMT
WORKDIR /root
# Tue, 22 Dec 2026 23:08:56 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:528dbc169d64a9de91561391d66684a2a95a3c56c854e03b26a565f2602d367e`  
		Last Modified: Tue, 22 Dec 2026 23:14:01 GMT  
		Size: 41.6 MB (41605908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a045da93260878a68742c15c03b7c114b7ccbf018d8840f7ba690d735bcdfca5`  
		Last Modified: Tue, 22 Dec 2026 23:13:49 GMT  
		Size: 1.6 MB (1559348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af5ebf8e16700b49ebce43c1ae6071f8fff5e8384c8c5e2058e5ecfc27dddcfa`  
		Last Modified: Tue, 22 Dec 2026 23:14:24 GMT  
		Size: 201.5 MB (201529278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:latest` - unknown; unknown

```console
$ docker pull dart@sha256:ca804e0fbf73dc72b67e2e0bbd7fdb80c8459e31d651e4ade000e65de44adc1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 KB (20700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2694ab173249c014c86c789f7c6db560a5acebb0fbb6862c4aea93fa71031a76`

```dockerfile
```

-	Layers:
	-	`sha256:462927ce648656a63efc3a3f45e411ab727c00dcdfaaab0b530c9023eb5e6306`  
		Last Modified: Tue, 22 Dec 2026 23:13:48 GMT  
		Size: 20.7 KB (20700 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:sdk`

```console
$ docker pull dart@sha256:6cf47e3b392f2960c69c59f819fa32e2476745e01ecc22d6e9ceede6b3ae9b45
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

### `dart:sdk` - linux; amd64

```console
$ docker pull dart@sha256:f5d6a19407db353f7e7413e1913dd57952ed3799085de01f433c8b1a8a6a3dc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.0 MB (345990837 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8901b4b73d1fd1368e91dd442d8be8e0770b1ad3e38543840e1c2ebc6cfe146c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:38:54 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:38:55 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:38:55 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:39:06 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55052bf2b529bf960ef20419549c08077fafdb6650d439564743958040dddfc3`  
		Last Modified: Thu, 24 Dec 2026 22:39:44 GMT  
		Size: 42.5 MB (42530142 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:718d89616f2c6eb73417fcecc352d5a6a45b4ff4279b8ed36d3423a522da8e69`  
		Last Modified: Thu, 24 Dec 2026 22:39:42 GMT  
		Size: 1.9 MB (1866306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ace32e6b8abbdf6275076a9d0a4d68c42c9ace98a7ddfcc804a52c03c93ab654`  
		Last Modified: Thu, 24 Dec 2026 22:39:48 GMT  
		Size: 271.7 MB (271664542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:sdk` - unknown; unknown

```console
$ docker pull dart@sha256:6bdb326a33d205d90854d1766481710e7a97f4a6740cb3fdfadadc89cd40d383
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 KB (20616 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8e5edb5e6954fe0e7300acf5afbbd520b8c882d8cf3f267b35bb9061ae69e66`

```dockerfile
```

-	Layers:
	-	`sha256:9f40cc8be11a7d0117dd721bd1d68b25882a3612d4d6bb0dba8f9ab03a608946`  
		Last Modified: Thu, 24 Dec 2026 22:39:42 GMT  
		Size: 20.6 KB (20616 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:sdk` - linux; arm variant v7

```console
$ docker pull dart@sha256:b4e37648301af838972ebd5eda2440ccc3bdb0914238915ffea5d984789312a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **238.7 MB (238687384 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cee67718c810246356c2b56b91a3448419571bda4b8cc9cedadaa84d7af70cc3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:12 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:13 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:13 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:40:21 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3268acdbc7db8f53c277aba41b8c53b8e3d4a33ba8442f4c25b996c2c0485bc`  
		Last Modified: Thu, 24 Dec 2026 22:40:44 GMT  
		Size: 37.5 MB (37531766 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e18ad25374d72a5a2a84f11514fb3a0e728d183912362af32c4716cde3c5149`  
		Last Modified: Thu, 24 Dec 2026 22:40:43 GMT  
		Size: 1.3 MB (1271394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67176a23aed2052d7cabdf1f4f6058c4635c7d2e1d634984aa34fb9e89c499b6`  
		Last Modified: Thu, 24 Dec 2026 22:40:47 GMT  
		Size: 173.5 MB (173535452 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:sdk` - unknown; unknown

```console
$ docker pull dart@sha256:8d2f87257ca72cd2c2b799a1579726fb145153963d18af9d240144d6b713a5a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6cc814c00fc93299f0d4c028f4fefe379b0d7c4c29c767a95596abc0cecc81b`

```dockerfile
```

-	Layers:
	-	`sha256:89f26d7b4b2270618b88022b22a771e448d2e5088ebaabfb7798700b47bf442d`  
		Last Modified: Thu, 24 Dec 2026 22:40:43 GMT  
		Size: 20.8 KB (20770 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:sdk` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:4e46ae73d416652f8ec9a33db08e0910c33f977ba25228dfff829359a953b962
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.1 MB (344064466 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3bf222683881bdc1bc2d40a25fee96d5095e2df46329b15d83cea00832862a0`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:26 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:26 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:40:38 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84e25487672435abcbe085e708fbd3ba9d87dfdaa001855bceccc032c454560c`  
		Last Modified: Thu, 24 Dec 2026 22:41:12 GMT  
		Size: 42.3 MB (42333975 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:474efaf7558407d1d2c966c8896f068f4375ad5506a06e96d8e1b1f1f5d0bbec`  
		Last Modified: Thu, 24 Dec 2026 22:41:10 GMT  
		Size: 1.6 MB (1562212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d65953b22439fd8c8ebf37fb9b17287985671e4b749432630dd6d0b1d0eb58d3`  
		Last Modified: Thu, 24 Dec 2026 22:41:15 GMT  
		Size: 269.9 MB (269883956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:sdk` - unknown; unknown

```console
$ docker pull dart@sha256:b37d8e9d368ab2868c96c612e24136de7394eaae09b16759de72890dcb8edac5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:efde6e9ccbb8bf6c378b81871be1b949c41396d61983e481d5bb5a011651ee63`

```dockerfile
```

-	Layers:
	-	`sha256:fceed36d53a7f7b1d57db94bc429d650c5cc2c5566fb9406aa5e687262fcd48f`  
		Last Modified: Thu, 24 Dec 2026 22:41:10 GMT  
		Size: 20.8 KB (20822 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:sdk` - linux; riscv64

```console
$ docker pull dart@sha256:dbf4f23788c9379163c3fc1a4f636d71806f8ba032e2a431c86e3d121d2e5506
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.1 MB (273115654 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:498c2315bce5b4993fbe023765912ef9947a1faaf130419e7ae69c9250888550`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 23:08:01 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 23:08:03 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Tue, 22 Dec 2026 23:08:03 GMT
ENV DART_SDK=/usr/lib/dart
# Tue, 22 Dec 2026 23:08:03 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 23:08:03 GMT
WORKDIR /root
# Tue, 22 Dec 2026 23:08:56 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:528dbc169d64a9de91561391d66684a2a95a3c56c854e03b26a565f2602d367e`  
		Last Modified: Tue, 22 Dec 2026 23:14:01 GMT  
		Size: 41.6 MB (41605908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a045da93260878a68742c15c03b7c114b7ccbf018d8840f7ba690d735bcdfca5`  
		Last Modified: Tue, 22 Dec 2026 23:13:49 GMT  
		Size: 1.6 MB (1559348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af5ebf8e16700b49ebce43c1ae6071f8fff5e8384c8c5e2058e5ecfc27dddcfa`  
		Last Modified: Tue, 22 Dec 2026 23:14:24 GMT  
		Size: 201.5 MB (201529278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:sdk` - unknown; unknown

```console
$ docker pull dart@sha256:ca804e0fbf73dc72b67e2e0bbd7fdb80c8459e31d651e4ade000e65de44adc1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 KB (20700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2694ab173249c014c86c789f7c6db560a5acebb0fbb6862c4aea93fa71031a76`

```dockerfile
```

-	Layers:
	-	`sha256:462927ce648656a63efc3a3f45e411ab727c00dcdfaaab0b530c9023eb5e6306`  
		Last Modified: Tue, 22 Dec 2026 23:13:48 GMT  
		Size: 20.7 KB (20700 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:stable`

```console
$ docker pull dart@sha256:6cf47e3b392f2960c69c59f819fa32e2476745e01ecc22d6e9ceede6b3ae9b45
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

### `dart:stable` - linux; amd64

```console
$ docker pull dart@sha256:f5d6a19407db353f7e7413e1913dd57952ed3799085de01f433c8b1a8a6a3dc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.0 MB (345990837 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8901b4b73d1fd1368e91dd442d8be8e0770b1ad3e38543840e1c2ebc6cfe146c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:38:54 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:38:55 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:38:55 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:39:06 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55052bf2b529bf960ef20419549c08077fafdb6650d439564743958040dddfc3`  
		Last Modified: Thu, 24 Dec 2026 22:39:44 GMT  
		Size: 42.5 MB (42530142 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:718d89616f2c6eb73417fcecc352d5a6a45b4ff4279b8ed36d3423a522da8e69`  
		Last Modified: Thu, 24 Dec 2026 22:39:42 GMT  
		Size: 1.9 MB (1866306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ace32e6b8abbdf6275076a9d0a4d68c42c9ace98a7ddfcc804a52c03c93ab654`  
		Last Modified: Thu, 24 Dec 2026 22:39:48 GMT  
		Size: 271.7 MB (271664542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable` - unknown; unknown

```console
$ docker pull dart@sha256:6bdb326a33d205d90854d1766481710e7a97f4a6740cb3fdfadadc89cd40d383
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 KB (20616 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8e5edb5e6954fe0e7300acf5afbbd520b8c882d8cf3f267b35bb9061ae69e66`

```dockerfile
```

-	Layers:
	-	`sha256:9f40cc8be11a7d0117dd721bd1d68b25882a3612d4d6bb0dba8f9ab03a608946`  
		Last Modified: Thu, 24 Dec 2026 22:39:42 GMT  
		Size: 20.6 KB (20616 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:stable` - linux; arm variant v7

```console
$ docker pull dart@sha256:b4e37648301af838972ebd5eda2440ccc3bdb0914238915ffea5d984789312a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **238.7 MB (238687384 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cee67718c810246356c2b56b91a3448419571bda4b8cc9cedadaa84d7af70cc3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:12 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:13 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:13 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:40:21 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3268acdbc7db8f53c277aba41b8c53b8e3d4a33ba8442f4c25b996c2c0485bc`  
		Last Modified: Thu, 24 Dec 2026 22:40:44 GMT  
		Size: 37.5 MB (37531766 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e18ad25374d72a5a2a84f11514fb3a0e728d183912362af32c4716cde3c5149`  
		Last Modified: Thu, 24 Dec 2026 22:40:43 GMT  
		Size: 1.3 MB (1271394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67176a23aed2052d7cabdf1f4f6058c4635c7d2e1d634984aa34fb9e89c499b6`  
		Last Modified: Thu, 24 Dec 2026 22:40:47 GMT  
		Size: 173.5 MB (173535452 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable` - unknown; unknown

```console
$ docker pull dart@sha256:8d2f87257ca72cd2c2b799a1579726fb145153963d18af9d240144d6b713a5a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6cc814c00fc93299f0d4c028f4fefe379b0d7c4c29c767a95596abc0cecc81b`

```dockerfile
```

-	Layers:
	-	`sha256:89f26d7b4b2270618b88022b22a771e448d2e5088ebaabfb7798700b47bf442d`  
		Last Modified: Thu, 24 Dec 2026 22:40:43 GMT  
		Size: 20.8 KB (20770 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:stable` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:4e46ae73d416652f8ec9a33db08e0910c33f977ba25228dfff829359a953b962
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.1 MB (344064466 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3bf222683881bdc1bc2d40a25fee96d5095e2df46329b15d83cea00832862a0`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:26 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:26 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:40:38 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84e25487672435abcbe085e708fbd3ba9d87dfdaa001855bceccc032c454560c`  
		Last Modified: Thu, 24 Dec 2026 22:41:12 GMT  
		Size: 42.3 MB (42333975 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:474efaf7558407d1d2c966c8896f068f4375ad5506a06e96d8e1b1f1f5d0bbec`  
		Last Modified: Thu, 24 Dec 2026 22:41:10 GMT  
		Size: 1.6 MB (1562212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d65953b22439fd8c8ebf37fb9b17287985671e4b749432630dd6d0b1d0eb58d3`  
		Last Modified: Thu, 24 Dec 2026 22:41:15 GMT  
		Size: 269.9 MB (269883956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable` - unknown; unknown

```console
$ docker pull dart@sha256:b37d8e9d368ab2868c96c612e24136de7394eaae09b16759de72890dcb8edac5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:efde6e9ccbb8bf6c378b81871be1b949c41396d61983e481d5bb5a011651ee63`

```dockerfile
```

-	Layers:
	-	`sha256:fceed36d53a7f7b1d57db94bc429d650c5cc2c5566fb9406aa5e687262fcd48f`  
		Last Modified: Thu, 24 Dec 2026 22:41:10 GMT  
		Size: 20.8 KB (20822 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:stable` - linux; riscv64

```console
$ docker pull dart@sha256:dbf4f23788c9379163c3fc1a4f636d71806f8ba032e2a431c86e3d121d2e5506
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.1 MB (273115654 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:498c2315bce5b4993fbe023765912ef9947a1faaf130419e7ae69c9250888550`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 23:08:01 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 23:08:03 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Tue, 22 Dec 2026 23:08:03 GMT
ENV DART_SDK=/usr/lib/dart
# Tue, 22 Dec 2026 23:08:03 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 23:08:03 GMT
WORKDIR /root
# Tue, 22 Dec 2026 23:08:56 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:528dbc169d64a9de91561391d66684a2a95a3c56c854e03b26a565f2602d367e`  
		Last Modified: Tue, 22 Dec 2026 23:14:01 GMT  
		Size: 41.6 MB (41605908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a045da93260878a68742c15c03b7c114b7ccbf018d8840f7ba690d735bcdfca5`  
		Last Modified: Tue, 22 Dec 2026 23:13:49 GMT  
		Size: 1.6 MB (1559348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af5ebf8e16700b49ebce43c1ae6071f8fff5e8384c8c5e2058e5ecfc27dddcfa`  
		Last Modified: Tue, 22 Dec 2026 23:14:24 GMT  
		Size: 201.5 MB (201529278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable` - unknown; unknown

```console
$ docker pull dart@sha256:ca804e0fbf73dc72b67e2e0bbd7fdb80c8459e31d651e4ade000e65de44adc1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 KB (20700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2694ab173249c014c86c789f7c6db560a5acebb0fbb6862c4aea93fa71031a76`

```dockerfile
```

-	Layers:
	-	`sha256:462927ce648656a63efc3a3f45e411ab727c00dcdfaaab0b530c9023eb5e6306`  
		Last Modified: Tue, 22 Dec 2026 23:13:48 GMT  
		Size: 20.7 KB (20700 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:stable-sdk`

```console
$ docker pull dart@sha256:6cf47e3b392f2960c69c59f819fa32e2476745e01ecc22d6e9ceede6b3ae9b45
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
$ docker pull dart@sha256:f5d6a19407db353f7e7413e1913dd57952ed3799085de01f433c8b1a8a6a3dc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.0 MB (345990837 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8901b4b73d1fd1368e91dd442d8be8e0770b1ad3e38543840e1c2ebc6cfe146c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:38:54 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:38:55 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:38:55 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:38:55 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:39:06 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55052bf2b529bf960ef20419549c08077fafdb6650d439564743958040dddfc3`  
		Last Modified: Thu, 24 Dec 2026 22:39:44 GMT  
		Size: 42.5 MB (42530142 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:718d89616f2c6eb73417fcecc352d5a6a45b4ff4279b8ed36d3423a522da8e69`  
		Last Modified: Thu, 24 Dec 2026 22:39:42 GMT  
		Size: 1.9 MB (1866306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ace32e6b8abbdf6275076a9d0a4d68c42c9ace98a7ddfcc804a52c03c93ab654`  
		Last Modified: Thu, 24 Dec 2026 22:39:48 GMT  
		Size: 271.7 MB (271664542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:6bdb326a33d205d90854d1766481710e7a97f4a6740cb3fdfadadc89cd40d383
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 KB (20616 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8e5edb5e6954fe0e7300acf5afbbd520b8c882d8cf3f267b35bb9061ae69e66`

```dockerfile
```

-	Layers:
	-	`sha256:9f40cc8be11a7d0117dd721bd1d68b25882a3612d4d6bb0dba8f9ab03a608946`  
		Last Modified: Thu, 24 Dec 2026 22:39:42 GMT  
		Size: 20.6 KB (20616 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:stable-sdk` - linux; arm variant v7

```console
$ docker pull dart@sha256:b4e37648301af838972ebd5eda2440ccc3bdb0914238915ffea5d984789312a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **238.7 MB (238687384 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cee67718c810246356c2b56b91a3448419571bda4b8cc9cedadaa84d7af70cc3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:12 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:13 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:13 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:13 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:40:21 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3268acdbc7db8f53c277aba41b8c53b8e3d4a33ba8442f4c25b996c2c0485bc`  
		Last Modified: Thu, 24 Dec 2026 22:40:44 GMT  
		Size: 37.5 MB (37531766 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e18ad25374d72a5a2a84f11514fb3a0e728d183912362af32c4716cde3c5149`  
		Last Modified: Thu, 24 Dec 2026 22:40:43 GMT  
		Size: 1.3 MB (1271394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67176a23aed2052d7cabdf1f4f6058c4635c7d2e1d634984aa34fb9e89c499b6`  
		Last Modified: Thu, 24 Dec 2026 22:40:47 GMT  
		Size: 173.5 MB (173535452 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:8d2f87257ca72cd2c2b799a1579726fb145153963d18af9d240144d6b713a5a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6cc814c00fc93299f0d4c028f4fefe379b0d7c4c29c767a95596abc0cecc81b`

```dockerfile
```

-	Layers:
	-	`sha256:89f26d7b4b2270618b88022b22a771e448d2e5088ebaabfb7798700b47bf442d`  
		Last Modified: Thu, 24 Dec 2026 22:40:43 GMT  
		Size: 20.8 KB (20770 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:stable-sdk` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:4e46ae73d416652f8ec9a33db08e0910c33f977ba25228dfff829359a953b962
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.1 MB (344064466 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3bf222683881bdc1bc2d40a25fee96d5095e2df46329b15d83cea00832862a0`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Thu, 24 Dec 2026 22:40:26 GMT
ENV DART_SDK=/usr/lib/dart
# Thu, 24 Dec 2026 22:40:26 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 24 Dec 2026 22:40:26 GMT
WORKDIR /root
# Thu, 24 Dec 2026 22:40:38 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84e25487672435abcbe085e708fbd3ba9d87dfdaa001855bceccc032c454560c`  
		Last Modified: Thu, 24 Dec 2026 22:41:12 GMT  
		Size: 42.3 MB (42333975 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:474efaf7558407d1d2c966c8896f068f4375ad5506a06e96d8e1b1f1f5d0bbec`  
		Last Modified: Thu, 24 Dec 2026 22:41:10 GMT  
		Size: 1.6 MB (1562212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d65953b22439fd8c8ebf37fb9b17287985671e4b749432630dd6d0b1d0eb58d3`  
		Last Modified: Thu, 24 Dec 2026 22:41:15 GMT  
		Size: 269.9 MB (269883956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:b37d8e9d368ab2868c96c612e24136de7394eaae09b16759de72890dcb8edac5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:efde6e9ccbb8bf6c378b81871be1b949c41396d61983e481d5bb5a011651ee63`

```dockerfile
```

-	Layers:
	-	`sha256:fceed36d53a7f7b1d57db94bc429d650c5cc2c5566fb9406aa5e687262fcd48f`  
		Last Modified: Thu, 24 Dec 2026 22:41:10 GMT  
		Size: 20.8 KB (20822 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:stable-sdk` - linux; riscv64

```console
$ docker pull dart@sha256:dbf4f23788c9379163c3fc1a4f636d71806f8ba032e2a431c86e3d121d2e5506
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.1 MB (273115654 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:498c2315bce5b4993fbe023765912ef9947a1faaf130419e7ae69c9250888550`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 23:08:01 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 23:08:03 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Tue, 22 Dec 2026 23:08:03 GMT
ENV DART_SDK=/usr/lib/dart
# Tue, 22 Dec 2026 23:08:03 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 23:08:03 GMT
WORKDIR /root
# Tue, 22 Dec 2026 23:08:56 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:528dbc169d64a9de91561391d66684a2a95a3c56c854e03b26a565f2602d367e`  
		Last Modified: Tue, 22 Dec 2026 23:14:01 GMT  
		Size: 41.6 MB (41605908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a045da93260878a68742c15c03b7c114b7ccbf018d8840f7ba690d735bcdfca5`  
		Last Modified: Tue, 22 Dec 2026 23:13:49 GMT  
		Size: 1.6 MB (1559348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af5ebf8e16700b49ebce43c1ae6071f8fff5e8384c8c5e2058e5ecfc27dddcfa`  
		Last Modified: Tue, 22 Dec 2026 23:14:24 GMT  
		Size: 201.5 MB (201529278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:ca804e0fbf73dc72b67e2e0bbd7fdb80c8459e31d651e4ade000e65de44adc1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 KB (20700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2694ab173249c014c86c789f7c6db560a5acebb0fbb6862c4aea93fa71031a76`

```dockerfile
```

-	Layers:
	-	`sha256:462927ce648656a63efc3a3f45e411ab727c00dcdfaaab0b530c9023eb5e6306`  
		Last Modified: Tue, 22 Dec 2026 23:13:48 GMT  
		Size: 20.7 KB (20700 bytes)  
		MIME: application/vnd.in-toto+json
