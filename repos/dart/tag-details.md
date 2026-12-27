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
$ docker pull dart@sha256:c2fab5fa611722bc911f4efb2f9d10d2460cd9ce78c47d3a84039833ddd258ef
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
$ docker pull dart@sha256:de56f807914a2a5f205c6d6bf4ced1fc3472fd5a1baebe4ae05150166652c696
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.1 MB (273117544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2761f39c73086f2534182c6c7c962f190da6929e9b9c821400fab76297d6cadd`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 22:08:11 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:08:12 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 26 Dec 2026 22:08:12 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 26 Dec 2026 22:08:12 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 22:08:12 GMT
WORKDIR /root
# Sat, 26 Dec 2026 22:09:03 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b662718d3c16b452db5d5574324433b459a5c16f0a67e5bddb50f16745511f9b`  
		Last Modified: Sat, 26 Dec 2026 22:14:04 GMT  
		Size: 41.6 MB (41605899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61879d455b1d9f52e363f39b961cded0835b82634b692204fbfb68d1ce8c73dc`  
		Last Modified: Sat, 26 Dec 2026 22:13:51 GMT  
		Size: 1.6 MB (1559341 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14eec7d8ad464b1c6733c57526e11a0bff4d54f8e787b392b2725876450181c4`  
		Last Modified: Sat, 26 Dec 2026 22:14:27 GMT  
		Size: 201.5 MB (201531184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3` - unknown; unknown

```console
$ docker pull dart@sha256:e97795293398db9dbef8b99d2ce1ab0bb6ea3b0dbc17b2e91c3e732c333a67eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 KB (20700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32e3ffef0651babf0f7fe64ebdcb5eb27609a5b849b04dca43d14f7612a79804`

```dockerfile
```

-	Layers:
	-	`sha256:2b9f8591c11ac059caba58c5fdc11b15b2fc9354ad4d93e5fe7880091ba6a055`  
		Last Modified: Sat, 26 Dec 2026 22:13:51 GMT  
		Size: 20.7 KB (20700 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:3-sdk`

```console
$ docker pull dart@sha256:c2fab5fa611722bc911f4efb2f9d10d2460cd9ce78c47d3a84039833ddd258ef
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
$ docker pull dart@sha256:de56f807914a2a5f205c6d6bf4ced1fc3472fd5a1baebe4ae05150166652c696
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.1 MB (273117544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2761f39c73086f2534182c6c7c962f190da6929e9b9c821400fab76297d6cadd`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 22:08:11 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:08:12 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 26 Dec 2026 22:08:12 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 26 Dec 2026 22:08:12 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 22:08:12 GMT
WORKDIR /root
# Sat, 26 Dec 2026 22:09:03 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b662718d3c16b452db5d5574324433b459a5c16f0a67e5bddb50f16745511f9b`  
		Last Modified: Sat, 26 Dec 2026 22:14:04 GMT  
		Size: 41.6 MB (41605899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61879d455b1d9f52e363f39b961cded0835b82634b692204fbfb68d1ce8c73dc`  
		Last Modified: Sat, 26 Dec 2026 22:13:51 GMT  
		Size: 1.6 MB (1559341 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14eec7d8ad464b1c6733c57526e11a0bff4d54f8e787b392b2725876450181c4`  
		Last Modified: Sat, 26 Dec 2026 22:14:27 GMT  
		Size: 201.5 MB (201531184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:e97795293398db9dbef8b99d2ce1ab0bb6ea3b0dbc17b2e91c3e732c333a67eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 KB (20700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32e3ffef0651babf0f7fe64ebdcb5eb27609a5b849b04dca43d14f7612a79804`

```dockerfile
```

-	Layers:
	-	`sha256:2b9f8591c11ac059caba58c5fdc11b15b2fc9354ad4d93e5fe7880091ba6a055`  
		Last Modified: Sat, 26 Dec 2026 22:13:51 GMT  
		Size: 20.7 KB (20700 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:3.14`

```console
$ docker pull dart@sha256:c2fab5fa611722bc911f4efb2f9d10d2460cd9ce78c47d3a84039833ddd258ef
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
$ docker pull dart@sha256:de56f807914a2a5f205c6d6bf4ced1fc3472fd5a1baebe4ae05150166652c696
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.1 MB (273117544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2761f39c73086f2534182c6c7c962f190da6929e9b9c821400fab76297d6cadd`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 22:08:11 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:08:12 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 26 Dec 2026 22:08:12 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 26 Dec 2026 22:08:12 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 22:08:12 GMT
WORKDIR /root
# Sat, 26 Dec 2026 22:09:03 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b662718d3c16b452db5d5574324433b459a5c16f0a67e5bddb50f16745511f9b`  
		Last Modified: Sat, 26 Dec 2026 22:14:04 GMT  
		Size: 41.6 MB (41605899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61879d455b1d9f52e363f39b961cded0835b82634b692204fbfb68d1ce8c73dc`  
		Last Modified: Sat, 26 Dec 2026 22:13:51 GMT  
		Size: 1.6 MB (1559341 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14eec7d8ad464b1c6733c57526e11a0bff4d54f8e787b392b2725876450181c4`  
		Last Modified: Sat, 26 Dec 2026 22:14:27 GMT  
		Size: 201.5 MB (201531184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14` - unknown; unknown

```console
$ docker pull dart@sha256:e97795293398db9dbef8b99d2ce1ab0bb6ea3b0dbc17b2e91c3e732c333a67eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 KB (20700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32e3ffef0651babf0f7fe64ebdcb5eb27609a5b849b04dca43d14f7612a79804`

```dockerfile
```

-	Layers:
	-	`sha256:2b9f8591c11ac059caba58c5fdc11b15b2fc9354ad4d93e5fe7880091ba6a055`  
		Last Modified: Sat, 26 Dec 2026 22:13:51 GMT  
		Size: 20.7 KB (20700 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:3.14-sdk`

```console
$ docker pull dart@sha256:c2fab5fa611722bc911f4efb2f9d10d2460cd9ce78c47d3a84039833ddd258ef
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
$ docker pull dart@sha256:de56f807914a2a5f205c6d6bf4ced1fc3472fd5a1baebe4ae05150166652c696
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.1 MB (273117544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2761f39c73086f2534182c6c7c962f190da6929e9b9c821400fab76297d6cadd`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 22:08:11 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:08:12 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 26 Dec 2026 22:08:12 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 26 Dec 2026 22:08:12 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 22:08:12 GMT
WORKDIR /root
# Sat, 26 Dec 2026 22:09:03 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b662718d3c16b452db5d5574324433b459a5c16f0a67e5bddb50f16745511f9b`  
		Last Modified: Sat, 26 Dec 2026 22:14:04 GMT  
		Size: 41.6 MB (41605899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61879d455b1d9f52e363f39b961cded0835b82634b692204fbfb68d1ce8c73dc`  
		Last Modified: Sat, 26 Dec 2026 22:13:51 GMT  
		Size: 1.6 MB (1559341 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14eec7d8ad464b1c6733c57526e11a0bff4d54f8e787b392b2725876450181c4`  
		Last Modified: Sat, 26 Dec 2026 22:14:27 GMT  
		Size: 201.5 MB (201531184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:e97795293398db9dbef8b99d2ce1ab0bb6ea3b0dbc17b2e91c3e732c333a67eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 KB (20700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32e3ffef0651babf0f7fe64ebdcb5eb27609a5b849b04dca43d14f7612a79804`

```dockerfile
```

-	Layers:
	-	`sha256:2b9f8591c11ac059caba58c5fdc11b15b2fc9354ad4d93e5fe7880091ba6a055`  
		Last Modified: Sat, 26 Dec 2026 22:13:51 GMT  
		Size: 20.7 KB (20700 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:3.14.5`

```console
$ docker pull dart@sha256:c2fab5fa611722bc911f4efb2f9d10d2460cd9ce78c47d3a84039833ddd258ef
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

### `dart:3.14.5` - linux; riscv64

```console
$ docker pull dart@sha256:de56f807914a2a5f205c6d6bf4ced1fc3472fd5a1baebe4ae05150166652c696
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.1 MB (273117544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2761f39c73086f2534182c6c7c962f190da6929e9b9c821400fab76297d6cadd`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 22:08:11 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:08:12 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 26 Dec 2026 22:08:12 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 26 Dec 2026 22:08:12 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 22:08:12 GMT
WORKDIR /root
# Sat, 26 Dec 2026 22:09:03 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b662718d3c16b452db5d5574324433b459a5c16f0a67e5bddb50f16745511f9b`  
		Last Modified: Sat, 26 Dec 2026 22:14:04 GMT  
		Size: 41.6 MB (41605899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61879d455b1d9f52e363f39b961cded0835b82634b692204fbfb68d1ce8c73dc`  
		Last Modified: Sat, 26 Dec 2026 22:13:51 GMT  
		Size: 1.6 MB (1559341 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14eec7d8ad464b1c6733c57526e11a0bff4d54f8e787b392b2725876450181c4`  
		Last Modified: Sat, 26 Dec 2026 22:14:27 GMT  
		Size: 201.5 MB (201531184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14.5` - unknown; unknown

```console
$ docker pull dart@sha256:e97795293398db9dbef8b99d2ce1ab0bb6ea3b0dbc17b2e91c3e732c333a67eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 KB (20700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32e3ffef0651babf0f7fe64ebdcb5eb27609a5b849b04dca43d14f7612a79804`

```dockerfile
```

-	Layers:
	-	`sha256:2b9f8591c11ac059caba58c5fdc11b15b2fc9354ad4d93e5fe7880091ba6a055`  
		Last Modified: Sat, 26 Dec 2026 22:13:51 GMT  
		Size: 20.7 KB (20700 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:3.14.5-sdk`

```console
$ docker pull dart@sha256:c2fab5fa611722bc911f4efb2f9d10d2460cd9ce78c47d3a84039833ddd258ef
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

### `dart:3.14.5-sdk` - linux; riscv64

```console
$ docker pull dart@sha256:de56f807914a2a5f205c6d6bf4ced1fc3472fd5a1baebe4ae05150166652c696
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.1 MB (273117544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2761f39c73086f2534182c6c7c962f190da6929e9b9c821400fab76297d6cadd`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 22:08:11 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:08:12 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 26 Dec 2026 22:08:12 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 26 Dec 2026 22:08:12 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 22:08:12 GMT
WORKDIR /root
# Sat, 26 Dec 2026 22:09:03 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b662718d3c16b452db5d5574324433b459a5c16f0a67e5bddb50f16745511f9b`  
		Last Modified: Sat, 26 Dec 2026 22:14:04 GMT  
		Size: 41.6 MB (41605899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61879d455b1d9f52e363f39b961cded0835b82634b692204fbfb68d1ce8c73dc`  
		Last Modified: Sat, 26 Dec 2026 22:13:51 GMT  
		Size: 1.6 MB (1559341 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14eec7d8ad464b1c6733c57526e11a0bff4d54f8e787b392b2725876450181c4`  
		Last Modified: Sat, 26 Dec 2026 22:14:27 GMT  
		Size: 201.5 MB (201531184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14.5-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:e97795293398db9dbef8b99d2ce1ab0bb6ea3b0dbc17b2e91c3e732c333a67eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 KB (20700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32e3ffef0651babf0f7fe64ebdcb5eb27609a5b849b04dca43d14f7612a79804`

```dockerfile
```

-	Layers:
	-	`sha256:2b9f8591c11ac059caba58c5fdc11b15b2fc9354ad4d93e5fe7880091ba6a055`  
		Last Modified: Sat, 26 Dec 2026 22:13:51 GMT  
		Size: 20.7 KB (20700 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:3.15.0-235.2.beta`

```console
$ docker pull dart@sha256:c7be92f843ff9bc0e9ce47fec94086ab942d46d0b5f08ad9f738d4ea7b592f80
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

### `dart:3.15.0-235.2.beta` - linux; riscv64

```console
$ docker pull dart@sha256:294846a695d25ec800ca06a059a40bf4a3280b4431ee4fbdcb1f91da374b6d57
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **253.3 MB (253313102 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab00c468823879154d0d3529794c84b4da807b5bfc8c439247fe41ede9ae3b79`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 22:17:44 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:17:45 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 26 Dec 2026 22:17:46 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 26 Dec 2026 22:17:46 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 22:17:46 GMT
WORKDIR /root
# Sat, 26 Dec 2026 22:18:33 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=d3bf1274ce15c95b141d7bf9f7f94c07805b666a86807f14bf1eae13d55836f2;             SDK_ARCH="x64";;         armhf)             DART_SHA256=bc9dd275f804468d6b99fcab8bb5fb8d5df8e11bf3ea705f57cd6dc57566c1f9;             SDK_ARCH="arm";;         arm64)             DART_SHA256=705deb1aef645ad49d3811d08964fd81c21aa4d2882e97e032e4368b89ce794c;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=4a6a9e88e204d0f3101e074a82d726923e77e0ded85210af4dd03b33fa4c0d1b;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.2.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54bb5cf1b626327850127d2dfb87ffd5067864e832d27e161be16082ae8b680b`  
		Last Modified: Sat, 26 Dec 2026 22:23:01 GMT  
		Size: 41.6 MB (41605824 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bd9146c59b0694e77fd0ff0473fa1013e0ff17ac6badaf12ebf62a32dd7f236`  
		Last Modified: Sat, 26 Dec 2026 22:22:49 GMT  
		Size: 1.6 MB (1559347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b2298b81536f11ee797b08055a0d3821fe30494e14aa7a8310c4c39576bb739`  
		Last Modified: Sat, 26 Dec 2026 22:23:21 GMT  
		Size: 181.7 MB (181726811 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.15.0-235.2.beta` - unknown; unknown

```console
$ docker pull dart@sha256:c8358be344dcc4dedb30266adee51e5d11938b0483aa6becc747010254952cec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.0 KB (18971 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ecbe6c3a709b404000a9635b430402470062e20d57808d7ede5665b5a7122127`

```dockerfile
```

-	Layers:
	-	`sha256:890f573982be8f7324f7b5ad2afaad37ef074222c0ee0413647a04f4caff6ff9`  
		Last Modified: Sat, 26 Dec 2026 22:22:49 GMT  
		Size: 19.0 KB (18971 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:3.15.0-235.2.beta-sdk`

```console
$ docker pull dart@sha256:c7be92f843ff9bc0e9ce47fec94086ab942d46d0b5f08ad9f738d4ea7b592f80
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

### `dart:3.15.0-235.2.beta-sdk` - linux; riscv64

```console
$ docker pull dart@sha256:294846a695d25ec800ca06a059a40bf4a3280b4431ee4fbdcb1f91da374b6d57
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **253.3 MB (253313102 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab00c468823879154d0d3529794c84b4da807b5bfc8c439247fe41ede9ae3b79`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 22:17:44 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:17:45 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 26 Dec 2026 22:17:46 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 26 Dec 2026 22:17:46 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 22:17:46 GMT
WORKDIR /root
# Sat, 26 Dec 2026 22:18:33 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=d3bf1274ce15c95b141d7bf9f7f94c07805b666a86807f14bf1eae13d55836f2;             SDK_ARCH="x64";;         armhf)             DART_SHA256=bc9dd275f804468d6b99fcab8bb5fb8d5df8e11bf3ea705f57cd6dc57566c1f9;             SDK_ARCH="arm";;         arm64)             DART_SHA256=705deb1aef645ad49d3811d08964fd81c21aa4d2882e97e032e4368b89ce794c;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=4a6a9e88e204d0f3101e074a82d726923e77e0ded85210af4dd03b33fa4c0d1b;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.2.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54bb5cf1b626327850127d2dfb87ffd5067864e832d27e161be16082ae8b680b`  
		Last Modified: Sat, 26 Dec 2026 22:23:01 GMT  
		Size: 41.6 MB (41605824 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bd9146c59b0694e77fd0ff0473fa1013e0ff17ac6badaf12ebf62a32dd7f236`  
		Last Modified: Sat, 26 Dec 2026 22:22:49 GMT  
		Size: 1.6 MB (1559347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b2298b81536f11ee797b08055a0d3821fe30494e14aa7a8310c4c39576bb739`  
		Last Modified: Sat, 26 Dec 2026 22:23:21 GMT  
		Size: 181.7 MB (181726811 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.15.0-235.2.beta-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:c8358be344dcc4dedb30266adee51e5d11938b0483aa6becc747010254952cec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.0 KB (18971 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ecbe6c3a709b404000a9635b430402470062e20d57808d7ede5665b5a7122127`

```dockerfile
```

-	Layers:
	-	`sha256:890f573982be8f7324f7b5ad2afaad37ef074222c0ee0413647a04f4caff6ff9`  
		Last Modified: Sat, 26 Dec 2026 22:22:49 GMT  
		Size: 19.0 KB (18971 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:beta`

```console
$ docker pull dart@sha256:c7be92f843ff9bc0e9ce47fec94086ab942d46d0b5f08ad9f738d4ea7b592f80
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
$ docker pull dart@sha256:294846a695d25ec800ca06a059a40bf4a3280b4431ee4fbdcb1f91da374b6d57
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **253.3 MB (253313102 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab00c468823879154d0d3529794c84b4da807b5bfc8c439247fe41ede9ae3b79`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 22:17:44 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:17:45 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 26 Dec 2026 22:17:46 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 26 Dec 2026 22:17:46 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 22:17:46 GMT
WORKDIR /root
# Sat, 26 Dec 2026 22:18:33 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=d3bf1274ce15c95b141d7bf9f7f94c07805b666a86807f14bf1eae13d55836f2;             SDK_ARCH="x64";;         armhf)             DART_SHA256=bc9dd275f804468d6b99fcab8bb5fb8d5df8e11bf3ea705f57cd6dc57566c1f9;             SDK_ARCH="arm";;         arm64)             DART_SHA256=705deb1aef645ad49d3811d08964fd81c21aa4d2882e97e032e4368b89ce794c;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=4a6a9e88e204d0f3101e074a82d726923e77e0ded85210af4dd03b33fa4c0d1b;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.2.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54bb5cf1b626327850127d2dfb87ffd5067864e832d27e161be16082ae8b680b`  
		Last Modified: Sat, 26 Dec 2026 22:23:01 GMT  
		Size: 41.6 MB (41605824 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bd9146c59b0694e77fd0ff0473fa1013e0ff17ac6badaf12ebf62a32dd7f236`  
		Last Modified: Sat, 26 Dec 2026 22:22:49 GMT  
		Size: 1.6 MB (1559347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b2298b81536f11ee797b08055a0d3821fe30494e14aa7a8310c4c39576bb739`  
		Last Modified: Sat, 26 Dec 2026 22:23:21 GMT  
		Size: 181.7 MB (181726811 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:beta` - unknown; unknown

```console
$ docker pull dart@sha256:c8358be344dcc4dedb30266adee51e5d11938b0483aa6becc747010254952cec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.0 KB (18971 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ecbe6c3a709b404000a9635b430402470062e20d57808d7ede5665b5a7122127`

```dockerfile
```

-	Layers:
	-	`sha256:890f573982be8f7324f7b5ad2afaad37ef074222c0ee0413647a04f4caff6ff9`  
		Last Modified: Sat, 26 Dec 2026 22:22:49 GMT  
		Size: 19.0 KB (18971 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:beta-sdk`

```console
$ docker pull dart@sha256:c7be92f843ff9bc0e9ce47fec94086ab942d46d0b5f08ad9f738d4ea7b592f80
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
$ docker pull dart@sha256:294846a695d25ec800ca06a059a40bf4a3280b4431ee4fbdcb1f91da374b6d57
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **253.3 MB (253313102 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab00c468823879154d0d3529794c84b4da807b5bfc8c439247fe41ede9ae3b79`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 22:17:44 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:17:45 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 26 Dec 2026 22:17:46 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 26 Dec 2026 22:17:46 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 22:17:46 GMT
WORKDIR /root
# Sat, 26 Dec 2026 22:18:33 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=d3bf1274ce15c95b141d7bf9f7f94c07805b666a86807f14bf1eae13d55836f2;             SDK_ARCH="x64";;         armhf)             DART_SHA256=bc9dd275f804468d6b99fcab8bb5fb8d5df8e11bf3ea705f57cd6dc57566c1f9;             SDK_ARCH="arm";;         arm64)             DART_SHA256=705deb1aef645ad49d3811d08964fd81c21aa4d2882e97e032e4368b89ce794c;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=4a6a9e88e204d0f3101e074a82d726923e77e0ded85210af4dd03b33fa4c0d1b;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.2.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54bb5cf1b626327850127d2dfb87ffd5067864e832d27e161be16082ae8b680b`  
		Last Modified: Sat, 26 Dec 2026 22:23:01 GMT  
		Size: 41.6 MB (41605824 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bd9146c59b0694e77fd0ff0473fa1013e0ff17ac6badaf12ebf62a32dd7f236`  
		Last Modified: Sat, 26 Dec 2026 22:22:49 GMT  
		Size: 1.6 MB (1559347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b2298b81536f11ee797b08055a0d3821fe30494e14aa7a8310c4c39576bb739`  
		Last Modified: Sat, 26 Dec 2026 22:23:21 GMT  
		Size: 181.7 MB (181726811 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:beta-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:c8358be344dcc4dedb30266adee51e5d11938b0483aa6becc747010254952cec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.0 KB (18971 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ecbe6c3a709b404000a9635b430402470062e20d57808d7ede5665b5a7122127`

```dockerfile
```

-	Layers:
	-	`sha256:890f573982be8f7324f7b5ad2afaad37ef074222c0ee0413647a04f4caff6ff9`  
		Last Modified: Sat, 26 Dec 2026 22:22:49 GMT  
		Size: 19.0 KB (18971 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:latest`

```console
$ docker pull dart@sha256:c2fab5fa611722bc911f4efb2f9d10d2460cd9ce78c47d3a84039833ddd258ef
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
$ docker pull dart@sha256:de56f807914a2a5f205c6d6bf4ced1fc3472fd5a1baebe4ae05150166652c696
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.1 MB (273117544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2761f39c73086f2534182c6c7c962f190da6929e9b9c821400fab76297d6cadd`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 22:08:11 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:08:12 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 26 Dec 2026 22:08:12 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 26 Dec 2026 22:08:12 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 22:08:12 GMT
WORKDIR /root
# Sat, 26 Dec 2026 22:09:03 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b662718d3c16b452db5d5574324433b459a5c16f0a67e5bddb50f16745511f9b`  
		Last Modified: Sat, 26 Dec 2026 22:14:04 GMT  
		Size: 41.6 MB (41605899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61879d455b1d9f52e363f39b961cded0835b82634b692204fbfb68d1ce8c73dc`  
		Last Modified: Sat, 26 Dec 2026 22:13:51 GMT  
		Size: 1.6 MB (1559341 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14eec7d8ad464b1c6733c57526e11a0bff4d54f8e787b392b2725876450181c4`  
		Last Modified: Sat, 26 Dec 2026 22:14:27 GMT  
		Size: 201.5 MB (201531184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:latest` - unknown; unknown

```console
$ docker pull dart@sha256:e97795293398db9dbef8b99d2ce1ab0bb6ea3b0dbc17b2e91c3e732c333a67eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 KB (20700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32e3ffef0651babf0f7fe64ebdcb5eb27609a5b849b04dca43d14f7612a79804`

```dockerfile
```

-	Layers:
	-	`sha256:2b9f8591c11ac059caba58c5fdc11b15b2fc9354ad4d93e5fe7880091ba6a055`  
		Last Modified: Sat, 26 Dec 2026 22:13:51 GMT  
		Size: 20.7 KB (20700 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:sdk`

```console
$ docker pull dart@sha256:c2fab5fa611722bc911f4efb2f9d10d2460cd9ce78c47d3a84039833ddd258ef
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
$ docker pull dart@sha256:de56f807914a2a5f205c6d6bf4ced1fc3472fd5a1baebe4ae05150166652c696
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.1 MB (273117544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2761f39c73086f2534182c6c7c962f190da6929e9b9c821400fab76297d6cadd`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 22:08:11 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:08:12 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 26 Dec 2026 22:08:12 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 26 Dec 2026 22:08:12 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 22:08:12 GMT
WORKDIR /root
# Sat, 26 Dec 2026 22:09:03 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b662718d3c16b452db5d5574324433b459a5c16f0a67e5bddb50f16745511f9b`  
		Last Modified: Sat, 26 Dec 2026 22:14:04 GMT  
		Size: 41.6 MB (41605899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61879d455b1d9f52e363f39b961cded0835b82634b692204fbfb68d1ce8c73dc`  
		Last Modified: Sat, 26 Dec 2026 22:13:51 GMT  
		Size: 1.6 MB (1559341 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14eec7d8ad464b1c6733c57526e11a0bff4d54f8e787b392b2725876450181c4`  
		Last Modified: Sat, 26 Dec 2026 22:14:27 GMT  
		Size: 201.5 MB (201531184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:sdk` - unknown; unknown

```console
$ docker pull dart@sha256:e97795293398db9dbef8b99d2ce1ab0bb6ea3b0dbc17b2e91c3e732c333a67eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 KB (20700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32e3ffef0651babf0f7fe64ebdcb5eb27609a5b849b04dca43d14f7612a79804`

```dockerfile
```

-	Layers:
	-	`sha256:2b9f8591c11ac059caba58c5fdc11b15b2fc9354ad4d93e5fe7880091ba6a055`  
		Last Modified: Sat, 26 Dec 2026 22:13:51 GMT  
		Size: 20.7 KB (20700 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:stable`

```console
$ docker pull dart@sha256:c2fab5fa611722bc911f4efb2f9d10d2460cd9ce78c47d3a84039833ddd258ef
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
$ docker pull dart@sha256:de56f807914a2a5f205c6d6bf4ced1fc3472fd5a1baebe4ae05150166652c696
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.1 MB (273117544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2761f39c73086f2534182c6c7c962f190da6929e9b9c821400fab76297d6cadd`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 22:08:11 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:08:12 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 26 Dec 2026 22:08:12 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 26 Dec 2026 22:08:12 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 22:08:12 GMT
WORKDIR /root
# Sat, 26 Dec 2026 22:09:03 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b662718d3c16b452db5d5574324433b459a5c16f0a67e5bddb50f16745511f9b`  
		Last Modified: Sat, 26 Dec 2026 22:14:04 GMT  
		Size: 41.6 MB (41605899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61879d455b1d9f52e363f39b961cded0835b82634b692204fbfb68d1ce8c73dc`  
		Last Modified: Sat, 26 Dec 2026 22:13:51 GMT  
		Size: 1.6 MB (1559341 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14eec7d8ad464b1c6733c57526e11a0bff4d54f8e787b392b2725876450181c4`  
		Last Modified: Sat, 26 Dec 2026 22:14:27 GMT  
		Size: 201.5 MB (201531184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable` - unknown; unknown

```console
$ docker pull dart@sha256:e97795293398db9dbef8b99d2ce1ab0bb6ea3b0dbc17b2e91c3e732c333a67eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 KB (20700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32e3ffef0651babf0f7fe64ebdcb5eb27609a5b849b04dca43d14f7612a79804`

```dockerfile
```

-	Layers:
	-	`sha256:2b9f8591c11ac059caba58c5fdc11b15b2fc9354ad4d93e5fe7880091ba6a055`  
		Last Modified: Sat, 26 Dec 2026 22:13:51 GMT  
		Size: 20.7 KB (20700 bytes)  
		MIME: application/vnd.in-toto+json

## `dart:stable-sdk`

```console
$ docker pull dart@sha256:c2fab5fa611722bc911f4efb2f9d10d2460cd9ce78c47d3a84039833ddd258ef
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
$ docker pull dart@sha256:de56f807914a2a5f205c6d6bf4ced1fc3472fd5a1baebe4ae05150166652c696
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.1 MB (273117544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2761f39c73086f2534182c6c7c962f190da6929e9b9c821400fab76297d6cadd`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 22:08:11 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 26 Dec 2026 22:08:12 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 26 Dec 2026 22:08:12 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 26 Dec 2026 22:08:12 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 22:08:12 GMT
WORKDIR /root
# Sat, 26 Dec 2026 22:09:03 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=a3adc63537fd9b84a3cc53bd3efff002f9360afb73ca9da6c43e1295e1b1051c;             SDK_ARCH="x64";;         armhf)             DART_SHA256=2d9b9631fff0ff097062bdfbea1c5bfb90105edbe36ba680663bf80c4998af21;             SDK_ARCH="arm";;         arm64)             DART_SHA256=7558b59d3e4c1155a18227a57cbeef7d03169037cb56c08a7e09dca0b80bf8f5;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=2bbb6e1cb57fd491a9034af2bc9c81dc8c35aed76f05db4b1adc8b078482f598;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.5/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b662718d3c16b452db5d5574324433b459a5c16f0a67e5bddb50f16745511f9b`  
		Last Modified: Sat, 26 Dec 2026 22:14:04 GMT  
		Size: 41.6 MB (41605899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61879d455b1d9f52e363f39b961cded0835b82634b692204fbfb68d1ce8c73dc`  
		Last Modified: Sat, 26 Dec 2026 22:13:51 GMT  
		Size: 1.6 MB (1559341 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14eec7d8ad464b1c6733c57526e11a0bff4d54f8e787b392b2725876450181c4`  
		Last Modified: Sat, 26 Dec 2026 22:14:27 GMT  
		Size: 201.5 MB (201531184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:e97795293398db9dbef8b99d2ce1ab0bb6ea3b0dbc17b2e91c3e732c333a67eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 KB (20700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32e3ffef0651babf0f7fe64ebdcb5eb27609a5b849b04dca43d14f7612a79804`

```dockerfile
```

-	Layers:
	-	`sha256:2b9f8591c11ac059caba58c5fdc11b15b2fc9354ad4d93e5fe7880091ba6a055`  
		Last Modified: Sat, 26 Dec 2026 22:13:51 GMT  
		Size: 20.7 KB (20700 bytes)  
		MIME: application/vnd.in-toto+json
