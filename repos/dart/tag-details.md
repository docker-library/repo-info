<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `dart`

-	[`dart:3`](#dart3)
-	[`dart:3-sdk`](#dart3-sdk)
-	[`dart:3.14`](#dart314)
-	[`dart:3.14-sdk`](#dart314-sdk)
-	[`dart:3.14.4`](#dart3144)
-	[`dart:3.14.4-sdk`](#dart3144-sdk)
-	[`dart:3.15.0-235.1.beta`](#dart3150-2351beta)
-	[`dart:3.15.0-235.1.beta-sdk`](#dart3150-2351beta-sdk)
-	[`dart:beta`](#dartbeta)
-	[`dart:beta-sdk`](#dartbeta-sdk)
-	[`dart:latest`](#dartlatest)
-	[`dart:sdk`](#dartsdk)
-	[`dart:stable`](#dartstable)
-	[`dart:stable-sdk`](#dartstable-sdk)

## `dart:3`

```console
$ docker pull dart@sha256:a13cce24105ed39b6d44637815dada6c8ac9e8cb977f91597a18c28ed6c7efd8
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
$ docker pull dart@sha256:bd33f8ffcdf162daf663a22f1b323004bce50932590ff287324fa5fc58507d91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.0 MB (345954416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b71b742826147a82be647d88856547200bc8dc9544bd0d98b45e9ec06065a638`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:41:12 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:41:13 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 02:41:13 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 02:41:13 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:41:13 GMT
WORKDIR /root
# Sat, 19 Dec 2026 02:41:24 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13e0cbf9be298d12edafc68c25a9ac85237c608e2a6a21e85b5da6b580869806`  
		Last Modified: Sat, 19 Dec 2026 02:41:56 GMT  
		Size: 42.5 MB (42530016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b15eba8233e4d4e24fabc1dd85371436615e58ac93055f8d325f9a1c061f6dbd`  
		Last Modified: Sat, 19 Dec 2026 02:41:54 GMT  
		Size: 1.9 MB (1866311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f633273533f0c8cf9da79c5b8f77ce1a09112799c5ac8c392d7a6aa99ad24bd`  
		Last Modified: Sat, 19 Dec 2026 02:42:00 GMT  
		Size: 271.6 MB (271628242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3` - unknown; unknown

```console
$ docker pull dart@sha256:d156500015ccfa9fd70ea3cd6d2f273ec9582332900a7eba8d80bbf32d1e4182
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 KB (20615 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:848ecda2659e6df49e9afe2a1437f04a60c9a9d5bb1de27b0304a0d9862dea18`

```dockerfile
```

-	Layers:
	-	`sha256:5d71fb8ffb7178494c255451e061fc455c2027297b8e54dca4cec9cfb1970eab`  
		Last Modified: Sat, 19 Dec 2026 02:41:54 GMT  
		Size: 20.6 KB (20615 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3` - linux; arm variant v7

```console
$ docker pull dart@sha256:b6fe269501cdc141502ae90ac86a9968328f93c8f9eac45567608b240bfe949a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **238.7 MB (238680453 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3e9c0957ffb998c88bda6edd802cf33abaebef9cfc376bbc182cb570c390517`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:39 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:19:39 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 03:19:39 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 03:19:39 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:19:39 GMT
WORKDIR /root
# Sat, 19 Dec 2026 03:19:47 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5aedcd506795179dfac4578faa3796d3e4d958b46c3163f3a511bf6c6129ecdf`  
		Last Modified: Sat, 19 Dec 2026 03:20:11 GMT  
		Size: 37.5 MB (37531758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c5a9370bcf5c9237ba8dc65143439bd5afdb54a0bf8adea6ffba7fe7cfcbdc2`  
		Last Modified: Sat, 19 Dec 2026 03:20:09 GMT  
		Size: 1.3 MB (1271389 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a2e9e50ceec00f4a765d12021a5da858722f24a2996b60d01bc175afa427d1d`  
		Last Modified: Sat, 19 Dec 2026 03:20:13 GMT  
		Size: 173.5 MB (173528534 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3` - unknown; unknown

```console
$ docker pull dart@sha256:21265c7fda964479727cebfc39dd01ca6232873187195749b8fac311b6c13e24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a709365547546d0a60a8acc97c0573a824f361f7666918ee365fa93c7891af27`

```dockerfile
```

-	Layers:
	-	`sha256:6b59d6947a75681c37076c60258a95f7b974f2962321a167a1242672edd7532b`  
		Last Modified: Sat, 19 Dec 2026 03:20:09 GMT  
		Size: 20.8 KB (20770 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:870973deda53f9c75a84f9d6156e4dbbad7e2490c0a1add709c0ed939b3c62b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.0 MB (344049938 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b328f646650e3ce4da4c9f458b55d9a8e27178742a2699e0d78ca9d9f8f21bb3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:27 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:45:28 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 02:45:28 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 02:45:28 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:45:28 GMT
WORKDIR /root
# Sat, 19 Dec 2026 02:45:39 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc92b988aa1e011e34f14cfafcccfef642867ca3f64d93049b60d384559ca242`  
		Last Modified: Sat, 19 Dec 2026 02:46:12 GMT  
		Size: 42.3 MB (42333566 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:219a2fcf374403c8d8abad61a585ba32d0590f2191f6b924fedd1158ebe71d4f`  
		Last Modified: Sat, 19 Dec 2026 02:46:10 GMT  
		Size: 1.6 MB (1562214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59241754d514d6d3632001edfedac952924e7fb0217f1df1ec7045cb49ce01bc`  
		Last Modified: Sat, 19 Dec 2026 02:46:16 GMT  
		Size: 269.9 MB (269869835 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3` - unknown; unknown

```console
$ docker pull dart@sha256:a823e748b3950866578e3b74c2852a0292bc11beb1efb2741fa38f2d6e4d3027
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2c4fc04dc7587e95da7b1bee85797ff6fc7a4e97a268aee1b0554dc4a865ab5`

```dockerfile
```

-	Layers:
	-	`sha256:b2cc049e79be69115b6b175472443153dc7a182574998b830c2cbd491281dace`  
		Last Modified: Sat, 19 Dec 2026 02:46:10 GMT  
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
$ docker pull dart@sha256:a13cce24105ed39b6d44637815dada6c8ac9e8cb977f91597a18c28ed6c7efd8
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
$ docker pull dart@sha256:bd33f8ffcdf162daf663a22f1b323004bce50932590ff287324fa5fc58507d91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.0 MB (345954416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b71b742826147a82be647d88856547200bc8dc9544bd0d98b45e9ec06065a638`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:41:12 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:41:13 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 02:41:13 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 02:41:13 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:41:13 GMT
WORKDIR /root
# Sat, 19 Dec 2026 02:41:24 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13e0cbf9be298d12edafc68c25a9ac85237c608e2a6a21e85b5da6b580869806`  
		Last Modified: Sat, 19 Dec 2026 02:41:56 GMT  
		Size: 42.5 MB (42530016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b15eba8233e4d4e24fabc1dd85371436615e58ac93055f8d325f9a1c061f6dbd`  
		Last Modified: Sat, 19 Dec 2026 02:41:54 GMT  
		Size: 1.9 MB (1866311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f633273533f0c8cf9da79c5b8f77ce1a09112799c5ac8c392d7a6aa99ad24bd`  
		Last Modified: Sat, 19 Dec 2026 02:42:00 GMT  
		Size: 271.6 MB (271628242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:d156500015ccfa9fd70ea3cd6d2f273ec9582332900a7eba8d80bbf32d1e4182
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 KB (20615 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:848ecda2659e6df49e9afe2a1437f04a60c9a9d5bb1de27b0304a0d9862dea18`

```dockerfile
```

-	Layers:
	-	`sha256:5d71fb8ffb7178494c255451e061fc455c2027297b8e54dca4cec9cfb1970eab`  
		Last Modified: Sat, 19 Dec 2026 02:41:54 GMT  
		Size: 20.6 KB (20615 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3-sdk` - linux; arm variant v7

```console
$ docker pull dart@sha256:b6fe269501cdc141502ae90ac86a9968328f93c8f9eac45567608b240bfe949a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **238.7 MB (238680453 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3e9c0957ffb998c88bda6edd802cf33abaebef9cfc376bbc182cb570c390517`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:39 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:19:39 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 03:19:39 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 03:19:39 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:19:39 GMT
WORKDIR /root
# Sat, 19 Dec 2026 03:19:47 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5aedcd506795179dfac4578faa3796d3e4d958b46c3163f3a511bf6c6129ecdf`  
		Last Modified: Sat, 19 Dec 2026 03:20:11 GMT  
		Size: 37.5 MB (37531758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c5a9370bcf5c9237ba8dc65143439bd5afdb54a0bf8adea6ffba7fe7cfcbdc2`  
		Last Modified: Sat, 19 Dec 2026 03:20:09 GMT  
		Size: 1.3 MB (1271389 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a2e9e50ceec00f4a765d12021a5da858722f24a2996b60d01bc175afa427d1d`  
		Last Modified: Sat, 19 Dec 2026 03:20:13 GMT  
		Size: 173.5 MB (173528534 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:21265c7fda964479727cebfc39dd01ca6232873187195749b8fac311b6c13e24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a709365547546d0a60a8acc97c0573a824f361f7666918ee365fa93c7891af27`

```dockerfile
```

-	Layers:
	-	`sha256:6b59d6947a75681c37076c60258a95f7b974f2962321a167a1242672edd7532b`  
		Last Modified: Sat, 19 Dec 2026 03:20:09 GMT  
		Size: 20.8 KB (20770 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3-sdk` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:870973deda53f9c75a84f9d6156e4dbbad7e2490c0a1add709c0ed939b3c62b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.0 MB (344049938 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b328f646650e3ce4da4c9f458b55d9a8e27178742a2699e0d78ca9d9f8f21bb3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:27 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:45:28 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 02:45:28 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 02:45:28 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:45:28 GMT
WORKDIR /root
# Sat, 19 Dec 2026 02:45:39 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc92b988aa1e011e34f14cfafcccfef642867ca3f64d93049b60d384559ca242`  
		Last Modified: Sat, 19 Dec 2026 02:46:12 GMT  
		Size: 42.3 MB (42333566 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:219a2fcf374403c8d8abad61a585ba32d0590f2191f6b924fedd1158ebe71d4f`  
		Last Modified: Sat, 19 Dec 2026 02:46:10 GMT  
		Size: 1.6 MB (1562214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59241754d514d6d3632001edfedac952924e7fb0217f1df1ec7045cb49ce01bc`  
		Last Modified: Sat, 19 Dec 2026 02:46:16 GMT  
		Size: 269.9 MB (269869835 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:a823e748b3950866578e3b74c2852a0292bc11beb1efb2741fa38f2d6e4d3027
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2c4fc04dc7587e95da7b1bee85797ff6fc7a4e97a268aee1b0554dc4a865ab5`

```dockerfile
```

-	Layers:
	-	`sha256:b2cc049e79be69115b6b175472443153dc7a182574998b830c2cbd491281dace`  
		Last Modified: Sat, 19 Dec 2026 02:46:10 GMT  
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
$ docker pull dart@sha256:a13cce24105ed39b6d44637815dada6c8ac9e8cb977f91597a18c28ed6c7efd8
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
$ docker pull dart@sha256:bd33f8ffcdf162daf663a22f1b323004bce50932590ff287324fa5fc58507d91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.0 MB (345954416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b71b742826147a82be647d88856547200bc8dc9544bd0d98b45e9ec06065a638`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:41:12 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:41:13 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 02:41:13 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 02:41:13 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:41:13 GMT
WORKDIR /root
# Sat, 19 Dec 2026 02:41:24 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13e0cbf9be298d12edafc68c25a9ac85237c608e2a6a21e85b5da6b580869806`  
		Last Modified: Sat, 19 Dec 2026 02:41:56 GMT  
		Size: 42.5 MB (42530016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b15eba8233e4d4e24fabc1dd85371436615e58ac93055f8d325f9a1c061f6dbd`  
		Last Modified: Sat, 19 Dec 2026 02:41:54 GMT  
		Size: 1.9 MB (1866311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f633273533f0c8cf9da79c5b8f77ce1a09112799c5ac8c392d7a6aa99ad24bd`  
		Last Modified: Sat, 19 Dec 2026 02:42:00 GMT  
		Size: 271.6 MB (271628242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14` - unknown; unknown

```console
$ docker pull dart@sha256:d156500015ccfa9fd70ea3cd6d2f273ec9582332900a7eba8d80bbf32d1e4182
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 KB (20615 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:848ecda2659e6df49e9afe2a1437f04a60c9a9d5bb1de27b0304a0d9862dea18`

```dockerfile
```

-	Layers:
	-	`sha256:5d71fb8ffb7178494c255451e061fc455c2027297b8e54dca4cec9cfb1970eab`  
		Last Modified: Sat, 19 Dec 2026 02:41:54 GMT  
		Size: 20.6 KB (20615 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.14` - linux; arm variant v7

```console
$ docker pull dart@sha256:b6fe269501cdc141502ae90ac86a9968328f93c8f9eac45567608b240bfe949a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **238.7 MB (238680453 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3e9c0957ffb998c88bda6edd802cf33abaebef9cfc376bbc182cb570c390517`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:39 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:19:39 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 03:19:39 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 03:19:39 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:19:39 GMT
WORKDIR /root
# Sat, 19 Dec 2026 03:19:47 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5aedcd506795179dfac4578faa3796d3e4d958b46c3163f3a511bf6c6129ecdf`  
		Last Modified: Sat, 19 Dec 2026 03:20:11 GMT  
		Size: 37.5 MB (37531758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c5a9370bcf5c9237ba8dc65143439bd5afdb54a0bf8adea6ffba7fe7cfcbdc2`  
		Last Modified: Sat, 19 Dec 2026 03:20:09 GMT  
		Size: 1.3 MB (1271389 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a2e9e50ceec00f4a765d12021a5da858722f24a2996b60d01bc175afa427d1d`  
		Last Modified: Sat, 19 Dec 2026 03:20:13 GMT  
		Size: 173.5 MB (173528534 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14` - unknown; unknown

```console
$ docker pull dart@sha256:21265c7fda964479727cebfc39dd01ca6232873187195749b8fac311b6c13e24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a709365547546d0a60a8acc97c0573a824f361f7666918ee365fa93c7891af27`

```dockerfile
```

-	Layers:
	-	`sha256:6b59d6947a75681c37076c60258a95f7b974f2962321a167a1242672edd7532b`  
		Last Modified: Sat, 19 Dec 2026 03:20:09 GMT  
		Size: 20.8 KB (20770 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.14` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:870973deda53f9c75a84f9d6156e4dbbad7e2490c0a1add709c0ed939b3c62b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.0 MB (344049938 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b328f646650e3ce4da4c9f458b55d9a8e27178742a2699e0d78ca9d9f8f21bb3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:27 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:45:28 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 02:45:28 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 02:45:28 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:45:28 GMT
WORKDIR /root
# Sat, 19 Dec 2026 02:45:39 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc92b988aa1e011e34f14cfafcccfef642867ca3f64d93049b60d384559ca242`  
		Last Modified: Sat, 19 Dec 2026 02:46:12 GMT  
		Size: 42.3 MB (42333566 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:219a2fcf374403c8d8abad61a585ba32d0590f2191f6b924fedd1158ebe71d4f`  
		Last Modified: Sat, 19 Dec 2026 02:46:10 GMT  
		Size: 1.6 MB (1562214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59241754d514d6d3632001edfedac952924e7fb0217f1df1ec7045cb49ce01bc`  
		Last Modified: Sat, 19 Dec 2026 02:46:16 GMT  
		Size: 269.9 MB (269869835 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14` - unknown; unknown

```console
$ docker pull dart@sha256:a823e748b3950866578e3b74c2852a0292bc11beb1efb2741fa38f2d6e4d3027
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2c4fc04dc7587e95da7b1bee85797ff6fc7a4e97a268aee1b0554dc4a865ab5`

```dockerfile
```

-	Layers:
	-	`sha256:b2cc049e79be69115b6b175472443153dc7a182574998b830c2cbd491281dace`  
		Last Modified: Sat, 19 Dec 2026 02:46:10 GMT  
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
$ docker pull dart@sha256:a13cce24105ed39b6d44637815dada6c8ac9e8cb977f91597a18c28ed6c7efd8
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
$ docker pull dart@sha256:bd33f8ffcdf162daf663a22f1b323004bce50932590ff287324fa5fc58507d91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.0 MB (345954416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b71b742826147a82be647d88856547200bc8dc9544bd0d98b45e9ec06065a638`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:41:12 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:41:13 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 02:41:13 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 02:41:13 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:41:13 GMT
WORKDIR /root
# Sat, 19 Dec 2026 02:41:24 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13e0cbf9be298d12edafc68c25a9ac85237c608e2a6a21e85b5da6b580869806`  
		Last Modified: Sat, 19 Dec 2026 02:41:56 GMT  
		Size: 42.5 MB (42530016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b15eba8233e4d4e24fabc1dd85371436615e58ac93055f8d325f9a1c061f6dbd`  
		Last Modified: Sat, 19 Dec 2026 02:41:54 GMT  
		Size: 1.9 MB (1866311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f633273533f0c8cf9da79c5b8f77ce1a09112799c5ac8c392d7a6aa99ad24bd`  
		Last Modified: Sat, 19 Dec 2026 02:42:00 GMT  
		Size: 271.6 MB (271628242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:d156500015ccfa9fd70ea3cd6d2f273ec9582332900a7eba8d80bbf32d1e4182
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 KB (20615 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:848ecda2659e6df49e9afe2a1437f04a60c9a9d5bb1de27b0304a0d9862dea18`

```dockerfile
```

-	Layers:
	-	`sha256:5d71fb8ffb7178494c255451e061fc455c2027297b8e54dca4cec9cfb1970eab`  
		Last Modified: Sat, 19 Dec 2026 02:41:54 GMT  
		Size: 20.6 KB (20615 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.14-sdk` - linux; arm variant v7

```console
$ docker pull dart@sha256:b6fe269501cdc141502ae90ac86a9968328f93c8f9eac45567608b240bfe949a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **238.7 MB (238680453 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3e9c0957ffb998c88bda6edd802cf33abaebef9cfc376bbc182cb570c390517`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:39 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:19:39 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 03:19:39 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 03:19:39 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:19:39 GMT
WORKDIR /root
# Sat, 19 Dec 2026 03:19:47 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5aedcd506795179dfac4578faa3796d3e4d958b46c3163f3a511bf6c6129ecdf`  
		Last Modified: Sat, 19 Dec 2026 03:20:11 GMT  
		Size: 37.5 MB (37531758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c5a9370bcf5c9237ba8dc65143439bd5afdb54a0bf8adea6ffba7fe7cfcbdc2`  
		Last Modified: Sat, 19 Dec 2026 03:20:09 GMT  
		Size: 1.3 MB (1271389 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a2e9e50ceec00f4a765d12021a5da858722f24a2996b60d01bc175afa427d1d`  
		Last Modified: Sat, 19 Dec 2026 03:20:13 GMT  
		Size: 173.5 MB (173528534 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:21265c7fda964479727cebfc39dd01ca6232873187195749b8fac311b6c13e24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a709365547546d0a60a8acc97c0573a824f361f7666918ee365fa93c7891af27`

```dockerfile
```

-	Layers:
	-	`sha256:6b59d6947a75681c37076c60258a95f7b974f2962321a167a1242672edd7532b`  
		Last Modified: Sat, 19 Dec 2026 03:20:09 GMT  
		Size: 20.8 KB (20770 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.14-sdk` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:870973deda53f9c75a84f9d6156e4dbbad7e2490c0a1add709c0ed939b3c62b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.0 MB (344049938 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b328f646650e3ce4da4c9f458b55d9a8e27178742a2699e0d78ca9d9f8f21bb3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:27 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:45:28 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 02:45:28 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 02:45:28 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:45:28 GMT
WORKDIR /root
# Sat, 19 Dec 2026 02:45:39 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc92b988aa1e011e34f14cfafcccfef642867ca3f64d93049b60d384559ca242`  
		Last Modified: Sat, 19 Dec 2026 02:46:12 GMT  
		Size: 42.3 MB (42333566 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:219a2fcf374403c8d8abad61a585ba32d0590f2191f6b924fedd1158ebe71d4f`  
		Last Modified: Sat, 19 Dec 2026 02:46:10 GMT  
		Size: 1.6 MB (1562214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59241754d514d6d3632001edfedac952924e7fb0217f1df1ec7045cb49ce01bc`  
		Last Modified: Sat, 19 Dec 2026 02:46:16 GMT  
		Size: 269.9 MB (269869835 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:a823e748b3950866578e3b74c2852a0292bc11beb1efb2741fa38f2d6e4d3027
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2c4fc04dc7587e95da7b1bee85797ff6fc7a4e97a268aee1b0554dc4a865ab5`

```dockerfile
```

-	Layers:
	-	`sha256:b2cc049e79be69115b6b175472443153dc7a182574998b830c2cbd491281dace`  
		Last Modified: Sat, 19 Dec 2026 02:46:10 GMT  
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

## `dart:3.14.4`

```console
$ docker pull dart@sha256:a13cce24105ed39b6d44637815dada6c8ac9e8cb977f91597a18c28ed6c7efd8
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

### `dart:3.14.4` - linux; amd64

```console
$ docker pull dart@sha256:bd33f8ffcdf162daf663a22f1b323004bce50932590ff287324fa5fc58507d91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.0 MB (345954416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b71b742826147a82be647d88856547200bc8dc9544bd0d98b45e9ec06065a638`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:41:12 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:41:13 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 02:41:13 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 02:41:13 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:41:13 GMT
WORKDIR /root
# Sat, 19 Dec 2026 02:41:24 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13e0cbf9be298d12edafc68c25a9ac85237c608e2a6a21e85b5da6b580869806`  
		Last Modified: Sat, 19 Dec 2026 02:41:56 GMT  
		Size: 42.5 MB (42530016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b15eba8233e4d4e24fabc1dd85371436615e58ac93055f8d325f9a1c061f6dbd`  
		Last Modified: Sat, 19 Dec 2026 02:41:54 GMT  
		Size: 1.9 MB (1866311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f633273533f0c8cf9da79c5b8f77ce1a09112799c5ac8c392d7a6aa99ad24bd`  
		Last Modified: Sat, 19 Dec 2026 02:42:00 GMT  
		Size: 271.6 MB (271628242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14.4` - unknown; unknown

```console
$ docker pull dart@sha256:d156500015ccfa9fd70ea3cd6d2f273ec9582332900a7eba8d80bbf32d1e4182
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 KB (20615 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:848ecda2659e6df49e9afe2a1437f04a60c9a9d5bb1de27b0304a0d9862dea18`

```dockerfile
```

-	Layers:
	-	`sha256:5d71fb8ffb7178494c255451e061fc455c2027297b8e54dca4cec9cfb1970eab`  
		Last Modified: Sat, 19 Dec 2026 02:41:54 GMT  
		Size: 20.6 KB (20615 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.14.4` - linux; arm variant v7

```console
$ docker pull dart@sha256:b6fe269501cdc141502ae90ac86a9968328f93c8f9eac45567608b240bfe949a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **238.7 MB (238680453 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3e9c0957ffb998c88bda6edd802cf33abaebef9cfc376bbc182cb570c390517`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:39 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:19:39 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 03:19:39 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 03:19:39 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:19:39 GMT
WORKDIR /root
# Sat, 19 Dec 2026 03:19:47 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5aedcd506795179dfac4578faa3796d3e4d958b46c3163f3a511bf6c6129ecdf`  
		Last Modified: Sat, 19 Dec 2026 03:20:11 GMT  
		Size: 37.5 MB (37531758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c5a9370bcf5c9237ba8dc65143439bd5afdb54a0bf8adea6ffba7fe7cfcbdc2`  
		Last Modified: Sat, 19 Dec 2026 03:20:09 GMT  
		Size: 1.3 MB (1271389 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a2e9e50ceec00f4a765d12021a5da858722f24a2996b60d01bc175afa427d1d`  
		Last Modified: Sat, 19 Dec 2026 03:20:13 GMT  
		Size: 173.5 MB (173528534 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14.4` - unknown; unknown

```console
$ docker pull dart@sha256:21265c7fda964479727cebfc39dd01ca6232873187195749b8fac311b6c13e24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a709365547546d0a60a8acc97c0573a824f361f7666918ee365fa93c7891af27`

```dockerfile
```

-	Layers:
	-	`sha256:6b59d6947a75681c37076c60258a95f7b974f2962321a167a1242672edd7532b`  
		Last Modified: Sat, 19 Dec 2026 03:20:09 GMT  
		Size: 20.8 KB (20770 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.14.4` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:870973deda53f9c75a84f9d6156e4dbbad7e2490c0a1add709c0ed939b3c62b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.0 MB (344049938 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b328f646650e3ce4da4c9f458b55d9a8e27178742a2699e0d78ca9d9f8f21bb3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:27 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:45:28 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 02:45:28 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 02:45:28 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:45:28 GMT
WORKDIR /root
# Sat, 19 Dec 2026 02:45:39 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc92b988aa1e011e34f14cfafcccfef642867ca3f64d93049b60d384559ca242`  
		Last Modified: Sat, 19 Dec 2026 02:46:12 GMT  
		Size: 42.3 MB (42333566 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:219a2fcf374403c8d8abad61a585ba32d0590f2191f6b924fedd1158ebe71d4f`  
		Last Modified: Sat, 19 Dec 2026 02:46:10 GMT  
		Size: 1.6 MB (1562214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59241754d514d6d3632001edfedac952924e7fb0217f1df1ec7045cb49ce01bc`  
		Last Modified: Sat, 19 Dec 2026 02:46:16 GMT  
		Size: 269.9 MB (269869835 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14.4` - unknown; unknown

```console
$ docker pull dart@sha256:a823e748b3950866578e3b74c2852a0292bc11beb1efb2741fa38f2d6e4d3027
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2c4fc04dc7587e95da7b1bee85797ff6fc7a4e97a268aee1b0554dc4a865ab5`

```dockerfile
```

-	Layers:
	-	`sha256:b2cc049e79be69115b6b175472443153dc7a182574998b830c2cbd491281dace`  
		Last Modified: Sat, 19 Dec 2026 02:46:10 GMT  
		Size: 20.8 KB (20822 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.14.4` - linux; riscv64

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

### `dart:3.14.4` - unknown; unknown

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

## `dart:3.14.4-sdk`

```console
$ docker pull dart@sha256:a13cce24105ed39b6d44637815dada6c8ac9e8cb977f91597a18c28ed6c7efd8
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

### `dart:3.14.4-sdk` - linux; amd64

```console
$ docker pull dart@sha256:bd33f8ffcdf162daf663a22f1b323004bce50932590ff287324fa5fc58507d91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.0 MB (345954416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b71b742826147a82be647d88856547200bc8dc9544bd0d98b45e9ec06065a638`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:41:12 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:41:13 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 02:41:13 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 02:41:13 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:41:13 GMT
WORKDIR /root
# Sat, 19 Dec 2026 02:41:24 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13e0cbf9be298d12edafc68c25a9ac85237c608e2a6a21e85b5da6b580869806`  
		Last Modified: Sat, 19 Dec 2026 02:41:56 GMT  
		Size: 42.5 MB (42530016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b15eba8233e4d4e24fabc1dd85371436615e58ac93055f8d325f9a1c061f6dbd`  
		Last Modified: Sat, 19 Dec 2026 02:41:54 GMT  
		Size: 1.9 MB (1866311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f633273533f0c8cf9da79c5b8f77ce1a09112799c5ac8c392d7a6aa99ad24bd`  
		Last Modified: Sat, 19 Dec 2026 02:42:00 GMT  
		Size: 271.6 MB (271628242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14.4-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:d156500015ccfa9fd70ea3cd6d2f273ec9582332900a7eba8d80bbf32d1e4182
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 KB (20615 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:848ecda2659e6df49e9afe2a1437f04a60c9a9d5bb1de27b0304a0d9862dea18`

```dockerfile
```

-	Layers:
	-	`sha256:5d71fb8ffb7178494c255451e061fc455c2027297b8e54dca4cec9cfb1970eab`  
		Last Modified: Sat, 19 Dec 2026 02:41:54 GMT  
		Size: 20.6 KB (20615 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.14.4-sdk` - linux; arm variant v7

```console
$ docker pull dart@sha256:b6fe269501cdc141502ae90ac86a9968328f93c8f9eac45567608b240bfe949a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **238.7 MB (238680453 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3e9c0957ffb998c88bda6edd802cf33abaebef9cfc376bbc182cb570c390517`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:39 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:19:39 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 03:19:39 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 03:19:39 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:19:39 GMT
WORKDIR /root
# Sat, 19 Dec 2026 03:19:47 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5aedcd506795179dfac4578faa3796d3e4d958b46c3163f3a511bf6c6129ecdf`  
		Last Modified: Sat, 19 Dec 2026 03:20:11 GMT  
		Size: 37.5 MB (37531758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c5a9370bcf5c9237ba8dc65143439bd5afdb54a0bf8adea6ffba7fe7cfcbdc2`  
		Last Modified: Sat, 19 Dec 2026 03:20:09 GMT  
		Size: 1.3 MB (1271389 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a2e9e50ceec00f4a765d12021a5da858722f24a2996b60d01bc175afa427d1d`  
		Last Modified: Sat, 19 Dec 2026 03:20:13 GMT  
		Size: 173.5 MB (173528534 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14.4-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:21265c7fda964479727cebfc39dd01ca6232873187195749b8fac311b6c13e24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a709365547546d0a60a8acc97c0573a824f361f7666918ee365fa93c7891af27`

```dockerfile
```

-	Layers:
	-	`sha256:6b59d6947a75681c37076c60258a95f7b974f2962321a167a1242672edd7532b`  
		Last Modified: Sat, 19 Dec 2026 03:20:09 GMT  
		Size: 20.8 KB (20770 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.14.4-sdk` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:870973deda53f9c75a84f9d6156e4dbbad7e2490c0a1add709c0ed939b3c62b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.0 MB (344049938 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b328f646650e3ce4da4c9f458b55d9a8e27178742a2699e0d78ca9d9f8f21bb3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:27 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:45:28 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 02:45:28 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 02:45:28 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:45:28 GMT
WORKDIR /root
# Sat, 19 Dec 2026 02:45:39 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc92b988aa1e011e34f14cfafcccfef642867ca3f64d93049b60d384559ca242`  
		Last Modified: Sat, 19 Dec 2026 02:46:12 GMT  
		Size: 42.3 MB (42333566 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:219a2fcf374403c8d8abad61a585ba32d0590f2191f6b924fedd1158ebe71d4f`  
		Last Modified: Sat, 19 Dec 2026 02:46:10 GMT  
		Size: 1.6 MB (1562214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59241754d514d6d3632001edfedac952924e7fb0217f1df1ec7045cb49ce01bc`  
		Last Modified: Sat, 19 Dec 2026 02:46:16 GMT  
		Size: 269.9 MB (269869835 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.14.4-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:a823e748b3950866578e3b74c2852a0292bc11beb1efb2741fa38f2d6e4d3027
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2c4fc04dc7587e95da7b1bee85797ff6fc7a4e97a268aee1b0554dc4a865ab5`

```dockerfile
```

-	Layers:
	-	`sha256:b2cc049e79be69115b6b175472443153dc7a182574998b830c2cbd491281dace`  
		Last Modified: Sat, 19 Dec 2026 02:46:10 GMT  
		Size: 20.8 KB (20822 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.14.4-sdk` - linux; riscv64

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

### `dart:3.14.4-sdk` - unknown; unknown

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

## `dart:3.15.0-235.1.beta`

```console
$ docker pull dart@sha256:cca47e271100bcdf265bc44bb2805140e56eb29a96d28d6cdc3d3e23f6fe2b30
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

### `dart:3.15.0-235.1.beta` - linux; amd64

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

### `dart:3.15.0-235.1.beta` - unknown; unknown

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

### `dart:3.15.0-235.1.beta` - linux; arm variant v7

```console
$ docker pull dart@sha256:d936bcf2f039fa219946de24336accb5770bb84e025f7afd7551285def058f7d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.7 MB (231695212 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d71dadbbb08f660fe47aef6cb886dadbe61839916dfcefbed33128a8aca96c8c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:39 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:19:40 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 03:19:40 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 03:19:40 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:19:40 GMT
WORKDIR /root
# Sat, 19 Dec 2026 03:19:48 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=f94a3570d44ff715772a132f50b602d5250c890e7f5b601b5ad2f8c7e8577c22;             SDK_ARCH="x64";;         armhf)             DART_SHA256=8526f83d863a7fe68603344faf87542fac00f07db24e5d13dc6c748b712987f0;             SDK_ARCH="arm";;         arm64)             DART_SHA256=c9ddbd2c49cc1793a74e59bd76952ce4f9d1e1fbabd862b1df2684f421e50846;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=b41cdde7d56a0511d0a0109e3c014b7946222614a7232c665f1d5adba734df13;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.1.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:936d925493d0acdd6f15af8b430a9b147d146621d13bd501f35e11a86deb1b06`  
		Last Modified: Sat, 19 Dec 2026 03:20:11 GMT  
		Size: 37.5 MB (37531819 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89e31582d9e7dcf7dfed7757dcb6087df1eccb14ff676d9ff6a8d44a813b37e3`  
		Last Modified: Sat, 19 Dec 2026 03:20:10 GMT  
		Size: 1.3 MB (1271396 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ad6905177c0a6cb042802424272622231d1390834db8477921e2930c803c476`  
		Last Modified: Sat, 19 Dec 2026 03:20:14 GMT  
		Size: 166.5 MB (166543225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.15.0-235.1.beta` - unknown; unknown

```console
$ docker pull dart@sha256:28252fa32b8c337625bd4c53de6a9678c1894852790771a3db0896787a4d20c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.0 KB (19029 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1ea8864ea68e781c1c39ad4c72493d193ece43eee15ee82331b9c7c7fe6ce06`

```dockerfile
```

-	Layers:
	-	`sha256:a0a8ee4f8d8ef57101e6929280f63ea91cf29a4c04552619577f3e341142c80f`  
		Last Modified: Sat, 19 Dec 2026 03:20:10 GMT  
		Size: 19.0 KB (19029 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.15.0-235.1.beta` - linux; arm64 variant v8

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

### `dart:3.15.0-235.1.beta` - unknown; unknown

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

### `dart:3.15.0-235.1.beta` - linux; riscv64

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

### `dart:3.15.0-235.1.beta` - unknown; unknown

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

## `dart:3.15.0-235.1.beta-sdk`

```console
$ docker pull dart@sha256:cca47e271100bcdf265bc44bb2805140e56eb29a96d28d6cdc3d3e23f6fe2b30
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

### `dart:3.15.0-235.1.beta-sdk` - linux; amd64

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

### `dart:3.15.0-235.1.beta-sdk` - unknown; unknown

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

### `dart:3.15.0-235.1.beta-sdk` - linux; arm variant v7

```console
$ docker pull dart@sha256:d936bcf2f039fa219946de24336accb5770bb84e025f7afd7551285def058f7d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.7 MB (231695212 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d71dadbbb08f660fe47aef6cb886dadbe61839916dfcefbed33128a8aca96c8c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:39 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:19:40 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 03:19:40 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 03:19:40 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:19:40 GMT
WORKDIR /root
# Sat, 19 Dec 2026 03:19:48 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=f94a3570d44ff715772a132f50b602d5250c890e7f5b601b5ad2f8c7e8577c22;             SDK_ARCH="x64";;         armhf)             DART_SHA256=8526f83d863a7fe68603344faf87542fac00f07db24e5d13dc6c748b712987f0;             SDK_ARCH="arm";;         arm64)             DART_SHA256=c9ddbd2c49cc1793a74e59bd76952ce4f9d1e1fbabd862b1df2684f421e50846;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=b41cdde7d56a0511d0a0109e3c014b7946222614a7232c665f1d5adba734df13;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.1.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:936d925493d0acdd6f15af8b430a9b147d146621d13bd501f35e11a86deb1b06`  
		Last Modified: Sat, 19 Dec 2026 03:20:11 GMT  
		Size: 37.5 MB (37531819 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89e31582d9e7dcf7dfed7757dcb6087df1eccb14ff676d9ff6a8d44a813b37e3`  
		Last Modified: Sat, 19 Dec 2026 03:20:10 GMT  
		Size: 1.3 MB (1271396 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ad6905177c0a6cb042802424272622231d1390834db8477921e2930c803c476`  
		Last Modified: Sat, 19 Dec 2026 03:20:14 GMT  
		Size: 166.5 MB (166543225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:3.15.0-235.1.beta-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:28252fa32b8c337625bd4c53de6a9678c1894852790771a3db0896787a4d20c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.0 KB (19029 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1ea8864ea68e781c1c39ad4c72493d193ece43eee15ee82331b9c7c7fe6ce06`

```dockerfile
```

-	Layers:
	-	`sha256:a0a8ee4f8d8ef57101e6929280f63ea91cf29a4c04552619577f3e341142c80f`  
		Last Modified: Sat, 19 Dec 2026 03:20:10 GMT  
		Size: 19.0 KB (19029 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:3.15.0-235.1.beta-sdk` - linux; arm64 variant v8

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

### `dart:3.15.0-235.1.beta-sdk` - unknown; unknown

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

### `dart:3.15.0-235.1.beta-sdk` - linux; riscv64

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

### `dart:3.15.0-235.1.beta-sdk` - unknown; unknown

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

## `dart:beta`

```console
$ docker pull dart@sha256:cca47e271100bcdf265bc44bb2805140e56eb29a96d28d6cdc3d3e23f6fe2b30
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

### `dart:beta` - unknown; unknown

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

### `dart:beta` - linux; arm variant v7

```console
$ docker pull dart@sha256:d936bcf2f039fa219946de24336accb5770bb84e025f7afd7551285def058f7d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.7 MB (231695212 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d71dadbbb08f660fe47aef6cb886dadbe61839916dfcefbed33128a8aca96c8c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:39 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:19:40 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 03:19:40 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 03:19:40 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:19:40 GMT
WORKDIR /root
# Sat, 19 Dec 2026 03:19:48 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=f94a3570d44ff715772a132f50b602d5250c890e7f5b601b5ad2f8c7e8577c22;             SDK_ARCH="x64";;         armhf)             DART_SHA256=8526f83d863a7fe68603344faf87542fac00f07db24e5d13dc6c748b712987f0;             SDK_ARCH="arm";;         arm64)             DART_SHA256=c9ddbd2c49cc1793a74e59bd76952ce4f9d1e1fbabd862b1df2684f421e50846;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=b41cdde7d56a0511d0a0109e3c014b7946222614a7232c665f1d5adba734df13;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.1.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:936d925493d0acdd6f15af8b430a9b147d146621d13bd501f35e11a86deb1b06`  
		Last Modified: Sat, 19 Dec 2026 03:20:11 GMT  
		Size: 37.5 MB (37531819 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89e31582d9e7dcf7dfed7757dcb6087df1eccb14ff676d9ff6a8d44a813b37e3`  
		Last Modified: Sat, 19 Dec 2026 03:20:10 GMT  
		Size: 1.3 MB (1271396 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ad6905177c0a6cb042802424272622231d1390834db8477921e2930c803c476`  
		Last Modified: Sat, 19 Dec 2026 03:20:14 GMT  
		Size: 166.5 MB (166543225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:beta` - unknown; unknown

```console
$ docker pull dart@sha256:28252fa32b8c337625bd4c53de6a9678c1894852790771a3db0896787a4d20c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.0 KB (19029 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1ea8864ea68e781c1c39ad4c72493d193ece43eee15ee82331b9c7c7fe6ce06`

```dockerfile
```

-	Layers:
	-	`sha256:a0a8ee4f8d8ef57101e6929280f63ea91cf29a4c04552619577f3e341142c80f`  
		Last Modified: Sat, 19 Dec 2026 03:20:10 GMT  
		Size: 19.0 KB (19029 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:beta` - linux; arm64 variant v8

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

### `dart:beta` - unknown; unknown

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
$ docker pull dart@sha256:cca47e271100bcdf265bc44bb2805140e56eb29a96d28d6cdc3d3e23f6fe2b30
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
$ docker pull dart@sha256:d936bcf2f039fa219946de24336accb5770bb84e025f7afd7551285def058f7d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.7 MB (231695212 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d71dadbbb08f660fe47aef6cb886dadbe61839916dfcefbed33128a8aca96c8c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:39 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:19:40 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 03:19:40 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 03:19:40 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:19:40 GMT
WORKDIR /root
# Sat, 19 Dec 2026 03:19:48 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=f94a3570d44ff715772a132f50b602d5250c890e7f5b601b5ad2f8c7e8577c22;             SDK_ARCH="x64";;         armhf)             DART_SHA256=8526f83d863a7fe68603344faf87542fac00f07db24e5d13dc6c748b712987f0;             SDK_ARCH="arm";;         arm64)             DART_SHA256=c9ddbd2c49cc1793a74e59bd76952ce4f9d1e1fbabd862b1df2684f421e50846;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=b41cdde7d56a0511d0a0109e3c014b7946222614a7232c665f1d5adba734df13;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/beta/release/3.15.0-235.1.beta/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:936d925493d0acdd6f15af8b430a9b147d146621d13bd501f35e11a86deb1b06`  
		Last Modified: Sat, 19 Dec 2026 03:20:11 GMT  
		Size: 37.5 MB (37531819 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89e31582d9e7dcf7dfed7757dcb6087df1eccb14ff676d9ff6a8d44a813b37e3`  
		Last Modified: Sat, 19 Dec 2026 03:20:10 GMT  
		Size: 1.3 MB (1271396 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ad6905177c0a6cb042802424272622231d1390834db8477921e2930c803c476`  
		Last Modified: Sat, 19 Dec 2026 03:20:14 GMT  
		Size: 166.5 MB (166543225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:beta-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:28252fa32b8c337625bd4c53de6a9678c1894852790771a3db0896787a4d20c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.0 KB (19029 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1ea8864ea68e781c1c39ad4c72493d193ece43eee15ee82331b9c7c7fe6ce06`

```dockerfile
```

-	Layers:
	-	`sha256:a0a8ee4f8d8ef57101e6929280f63ea91cf29a4c04552619577f3e341142c80f`  
		Last Modified: Sat, 19 Dec 2026 03:20:10 GMT  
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
$ docker pull dart@sha256:a13cce24105ed39b6d44637815dada6c8ac9e8cb977f91597a18c28ed6c7efd8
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
$ docker pull dart@sha256:bd33f8ffcdf162daf663a22f1b323004bce50932590ff287324fa5fc58507d91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.0 MB (345954416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b71b742826147a82be647d88856547200bc8dc9544bd0d98b45e9ec06065a638`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:41:12 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:41:13 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 02:41:13 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 02:41:13 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:41:13 GMT
WORKDIR /root
# Sat, 19 Dec 2026 02:41:24 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13e0cbf9be298d12edafc68c25a9ac85237c608e2a6a21e85b5da6b580869806`  
		Last Modified: Sat, 19 Dec 2026 02:41:56 GMT  
		Size: 42.5 MB (42530016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b15eba8233e4d4e24fabc1dd85371436615e58ac93055f8d325f9a1c061f6dbd`  
		Last Modified: Sat, 19 Dec 2026 02:41:54 GMT  
		Size: 1.9 MB (1866311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f633273533f0c8cf9da79c5b8f77ce1a09112799c5ac8c392d7a6aa99ad24bd`  
		Last Modified: Sat, 19 Dec 2026 02:42:00 GMT  
		Size: 271.6 MB (271628242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:latest` - unknown; unknown

```console
$ docker pull dart@sha256:d156500015ccfa9fd70ea3cd6d2f273ec9582332900a7eba8d80bbf32d1e4182
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 KB (20615 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:848ecda2659e6df49e9afe2a1437f04a60c9a9d5bb1de27b0304a0d9862dea18`

```dockerfile
```

-	Layers:
	-	`sha256:5d71fb8ffb7178494c255451e061fc455c2027297b8e54dca4cec9cfb1970eab`  
		Last Modified: Sat, 19 Dec 2026 02:41:54 GMT  
		Size: 20.6 KB (20615 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:latest` - linux; arm variant v7

```console
$ docker pull dart@sha256:b6fe269501cdc141502ae90ac86a9968328f93c8f9eac45567608b240bfe949a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **238.7 MB (238680453 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3e9c0957ffb998c88bda6edd802cf33abaebef9cfc376bbc182cb570c390517`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:39 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:19:39 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 03:19:39 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 03:19:39 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:19:39 GMT
WORKDIR /root
# Sat, 19 Dec 2026 03:19:47 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5aedcd506795179dfac4578faa3796d3e4d958b46c3163f3a511bf6c6129ecdf`  
		Last Modified: Sat, 19 Dec 2026 03:20:11 GMT  
		Size: 37.5 MB (37531758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c5a9370bcf5c9237ba8dc65143439bd5afdb54a0bf8adea6ffba7fe7cfcbdc2`  
		Last Modified: Sat, 19 Dec 2026 03:20:09 GMT  
		Size: 1.3 MB (1271389 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a2e9e50ceec00f4a765d12021a5da858722f24a2996b60d01bc175afa427d1d`  
		Last Modified: Sat, 19 Dec 2026 03:20:13 GMT  
		Size: 173.5 MB (173528534 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:latest` - unknown; unknown

```console
$ docker pull dart@sha256:21265c7fda964479727cebfc39dd01ca6232873187195749b8fac311b6c13e24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a709365547546d0a60a8acc97c0573a824f361f7666918ee365fa93c7891af27`

```dockerfile
```

-	Layers:
	-	`sha256:6b59d6947a75681c37076c60258a95f7b974f2962321a167a1242672edd7532b`  
		Last Modified: Sat, 19 Dec 2026 03:20:09 GMT  
		Size: 20.8 KB (20770 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:latest` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:870973deda53f9c75a84f9d6156e4dbbad7e2490c0a1add709c0ed939b3c62b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.0 MB (344049938 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b328f646650e3ce4da4c9f458b55d9a8e27178742a2699e0d78ca9d9f8f21bb3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:27 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:45:28 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 02:45:28 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 02:45:28 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:45:28 GMT
WORKDIR /root
# Sat, 19 Dec 2026 02:45:39 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc92b988aa1e011e34f14cfafcccfef642867ca3f64d93049b60d384559ca242`  
		Last Modified: Sat, 19 Dec 2026 02:46:12 GMT  
		Size: 42.3 MB (42333566 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:219a2fcf374403c8d8abad61a585ba32d0590f2191f6b924fedd1158ebe71d4f`  
		Last Modified: Sat, 19 Dec 2026 02:46:10 GMT  
		Size: 1.6 MB (1562214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59241754d514d6d3632001edfedac952924e7fb0217f1df1ec7045cb49ce01bc`  
		Last Modified: Sat, 19 Dec 2026 02:46:16 GMT  
		Size: 269.9 MB (269869835 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:latest` - unknown; unknown

```console
$ docker pull dart@sha256:a823e748b3950866578e3b74c2852a0292bc11beb1efb2741fa38f2d6e4d3027
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2c4fc04dc7587e95da7b1bee85797ff6fc7a4e97a268aee1b0554dc4a865ab5`

```dockerfile
```

-	Layers:
	-	`sha256:b2cc049e79be69115b6b175472443153dc7a182574998b830c2cbd491281dace`  
		Last Modified: Sat, 19 Dec 2026 02:46:10 GMT  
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
$ docker pull dart@sha256:a13cce24105ed39b6d44637815dada6c8ac9e8cb977f91597a18c28ed6c7efd8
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
$ docker pull dart@sha256:bd33f8ffcdf162daf663a22f1b323004bce50932590ff287324fa5fc58507d91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.0 MB (345954416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b71b742826147a82be647d88856547200bc8dc9544bd0d98b45e9ec06065a638`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:41:12 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:41:13 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 02:41:13 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 02:41:13 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:41:13 GMT
WORKDIR /root
# Sat, 19 Dec 2026 02:41:24 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13e0cbf9be298d12edafc68c25a9ac85237c608e2a6a21e85b5da6b580869806`  
		Last Modified: Sat, 19 Dec 2026 02:41:56 GMT  
		Size: 42.5 MB (42530016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b15eba8233e4d4e24fabc1dd85371436615e58ac93055f8d325f9a1c061f6dbd`  
		Last Modified: Sat, 19 Dec 2026 02:41:54 GMT  
		Size: 1.9 MB (1866311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f633273533f0c8cf9da79c5b8f77ce1a09112799c5ac8c392d7a6aa99ad24bd`  
		Last Modified: Sat, 19 Dec 2026 02:42:00 GMT  
		Size: 271.6 MB (271628242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:sdk` - unknown; unknown

```console
$ docker pull dart@sha256:d156500015ccfa9fd70ea3cd6d2f273ec9582332900a7eba8d80bbf32d1e4182
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 KB (20615 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:848ecda2659e6df49e9afe2a1437f04a60c9a9d5bb1de27b0304a0d9862dea18`

```dockerfile
```

-	Layers:
	-	`sha256:5d71fb8ffb7178494c255451e061fc455c2027297b8e54dca4cec9cfb1970eab`  
		Last Modified: Sat, 19 Dec 2026 02:41:54 GMT  
		Size: 20.6 KB (20615 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:sdk` - linux; arm variant v7

```console
$ docker pull dart@sha256:b6fe269501cdc141502ae90ac86a9968328f93c8f9eac45567608b240bfe949a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **238.7 MB (238680453 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3e9c0957ffb998c88bda6edd802cf33abaebef9cfc376bbc182cb570c390517`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:39 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:19:39 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 03:19:39 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 03:19:39 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:19:39 GMT
WORKDIR /root
# Sat, 19 Dec 2026 03:19:47 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5aedcd506795179dfac4578faa3796d3e4d958b46c3163f3a511bf6c6129ecdf`  
		Last Modified: Sat, 19 Dec 2026 03:20:11 GMT  
		Size: 37.5 MB (37531758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c5a9370bcf5c9237ba8dc65143439bd5afdb54a0bf8adea6ffba7fe7cfcbdc2`  
		Last Modified: Sat, 19 Dec 2026 03:20:09 GMT  
		Size: 1.3 MB (1271389 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a2e9e50ceec00f4a765d12021a5da858722f24a2996b60d01bc175afa427d1d`  
		Last Modified: Sat, 19 Dec 2026 03:20:13 GMT  
		Size: 173.5 MB (173528534 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:sdk` - unknown; unknown

```console
$ docker pull dart@sha256:21265c7fda964479727cebfc39dd01ca6232873187195749b8fac311b6c13e24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a709365547546d0a60a8acc97c0573a824f361f7666918ee365fa93c7891af27`

```dockerfile
```

-	Layers:
	-	`sha256:6b59d6947a75681c37076c60258a95f7b974f2962321a167a1242672edd7532b`  
		Last Modified: Sat, 19 Dec 2026 03:20:09 GMT  
		Size: 20.8 KB (20770 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:sdk` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:870973deda53f9c75a84f9d6156e4dbbad7e2490c0a1add709c0ed939b3c62b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.0 MB (344049938 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b328f646650e3ce4da4c9f458b55d9a8e27178742a2699e0d78ca9d9f8f21bb3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:27 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:45:28 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 02:45:28 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 02:45:28 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:45:28 GMT
WORKDIR /root
# Sat, 19 Dec 2026 02:45:39 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc92b988aa1e011e34f14cfafcccfef642867ca3f64d93049b60d384559ca242`  
		Last Modified: Sat, 19 Dec 2026 02:46:12 GMT  
		Size: 42.3 MB (42333566 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:219a2fcf374403c8d8abad61a585ba32d0590f2191f6b924fedd1158ebe71d4f`  
		Last Modified: Sat, 19 Dec 2026 02:46:10 GMT  
		Size: 1.6 MB (1562214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59241754d514d6d3632001edfedac952924e7fb0217f1df1ec7045cb49ce01bc`  
		Last Modified: Sat, 19 Dec 2026 02:46:16 GMT  
		Size: 269.9 MB (269869835 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:sdk` - unknown; unknown

```console
$ docker pull dart@sha256:a823e748b3950866578e3b74c2852a0292bc11beb1efb2741fa38f2d6e4d3027
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2c4fc04dc7587e95da7b1bee85797ff6fc7a4e97a268aee1b0554dc4a865ab5`

```dockerfile
```

-	Layers:
	-	`sha256:b2cc049e79be69115b6b175472443153dc7a182574998b830c2cbd491281dace`  
		Last Modified: Sat, 19 Dec 2026 02:46:10 GMT  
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
$ docker pull dart@sha256:a13cce24105ed39b6d44637815dada6c8ac9e8cb977f91597a18c28ed6c7efd8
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
$ docker pull dart@sha256:bd33f8ffcdf162daf663a22f1b323004bce50932590ff287324fa5fc58507d91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.0 MB (345954416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b71b742826147a82be647d88856547200bc8dc9544bd0d98b45e9ec06065a638`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:41:12 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:41:13 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 02:41:13 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 02:41:13 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:41:13 GMT
WORKDIR /root
# Sat, 19 Dec 2026 02:41:24 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13e0cbf9be298d12edafc68c25a9ac85237c608e2a6a21e85b5da6b580869806`  
		Last Modified: Sat, 19 Dec 2026 02:41:56 GMT  
		Size: 42.5 MB (42530016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b15eba8233e4d4e24fabc1dd85371436615e58ac93055f8d325f9a1c061f6dbd`  
		Last Modified: Sat, 19 Dec 2026 02:41:54 GMT  
		Size: 1.9 MB (1866311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f633273533f0c8cf9da79c5b8f77ce1a09112799c5ac8c392d7a6aa99ad24bd`  
		Last Modified: Sat, 19 Dec 2026 02:42:00 GMT  
		Size: 271.6 MB (271628242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable` - unknown; unknown

```console
$ docker pull dart@sha256:d156500015ccfa9fd70ea3cd6d2f273ec9582332900a7eba8d80bbf32d1e4182
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 KB (20615 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:848ecda2659e6df49e9afe2a1437f04a60c9a9d5bb1de27b0304a0d9862dea18`

```dockerfile
```

-	Layers:
	-	`sha256:5d71fb8ffb7178494c255451e061fc455c2027297b8e54dca4cec9cfb1970eab`  
		Last Modified: Sat, 19 Dec 2026 02:41:54 GMT  
		Size: 20.6 KB (20615 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:stable` - linux; arm variant v7

```console
$ docker pull dart@sha256:b6fe269501cdc141502ae90ac86a9968328f93c8f9eac45567608b240bfe949a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **238.7 MB (238680453 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3e9c0957ffb998c88bda6edd802cf33abaebef9cfc376bbc182cb570c390517`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:39 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:19:39 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 03:19:39 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 03:19:39 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:19:39 GMT
WORKDIR /root
# Sat, 19 Dec 2026 03:19:47 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5aedcd506795179dfac4578faa3796d3e4d958b46c3163f3a511bf6c6129ecdf`  
		Last Modified: Sat, 19 Dec 2026 03:20:11 GMT  
		Size: 37.5 MB (37531758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c5a9370bcf5c9237ba8dc65143439bd5afdb54a0bf8adea6ffba7fe7cfcbdc2`  
		Last Modified: Sat, 19 Dec 2026 03:20:09 GMT  
		Size: 1.3 MB (1271389 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a2e9e50ceec00f4a765d12021a5da858722f24a2996b60d01bc175afa427d1d`  
		Last Modified: Sat, 19 Dec 2026 03:20:13 GMT  
		Size: 173.5 MB (173528534 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable` - unknown; unknown

```console
$ docker pull dart@sha256:21265c7fda964479727cebfc39dd01ca6232873187195749b8fac311b6c13e24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a709365547546d0a60a8acc97c0573a824f361f7666918ee365fa93c7891af27`

```dockerfile
```

-	Layers:
	-	`sha256:6b59d6947a75681c37076c60258a95f7b974f2962321a167a1242672edd7532b`  
		Last Modified: Sat, 19 Dec 2026 03:20:09 GMT  
		Size: 20.8 KB (20770 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:stable` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:870973deda53f9c75a84f9d6156e4dbbad7e2490c0a1add709c0ed939b3c62b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.0 MB (344049938 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b328f646650e3ce4da4c9f458b55d9a8e27178742a2699e0d78ca9d9f8f21bb3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:27 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:45:28 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 02:45:28 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 02:45:28 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:45:28 GMT
WORKDIR /root
# Sat, 19 Dec 2026 02:45:39 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc92b988aa1e011e34f14cfafcccfef642867ca3f64d93049b60d384559ca242`  
		Last Modified: Sat, 19 Dec 2026 02:46:12 GMT  
		Size: 42.3 MB (42333566 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:219a2fcf374403c8d8abad61a585ba32d0590f2191f6b924fedd1158ebe71d4f`  
		Last Modified: Sat, 19 Dec 2026 02:46:10 GMT  
		Size: 1.6 MB (1562214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59241754d514d6d3632001edfedac952924e7fb0217f1df1ec7045cb49ce01bc`  
		Last Modified: Sat, 19 Dec 2026 02:46:16 GMT  
		Size: 269.9 MB (269869835 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable` - unknown; unknown

```console
$ docker pull dart@sha256:a823e748b3950866578e3b74c2852a0292bc11beb1efb2741fa38f2d6e4d3027
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2c4fc04dc7587e95da7b1bee85797ff6fc7a4e97a268aee1b0554dc4a865ab5`

```dockerfile
```

-	Layers:
	-	`sha256:b2cc049e79be69115b6b175472443153dc7a182574998b830c2cbd491281dace`  
		Last Modified: Sat, 19 Dec 2026 02:46:10 GMT  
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
$ docker pull dart@sha256:a13cce24105ed39b6d44637815dada6c8ac9e8cb977f91597a18c28ed6c7efd8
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
$ docker pull dart@sha256:bd33f8ffcdf162daf663a22f1b323004bce50932590ff287324fa5fc58507d91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.0 MB (345954416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b71b742826147a82be647d88856547200bc8dc9544bd0d98b45e9ec06065a638`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:41:12 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:41:13 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 02:41:13 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 02:41:13 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:41:13 GMT
WORKDIR /root
# Sat, 19 Dec 2026 02:41:24 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13e0cbf9be298d12edafc68c25a9ac85237c608e2a6a21e85b5da6b580869806`  
		Last Modified: Sat, 19 Dec 2026 02:41:56 GMT  
		Size: 42.5 MB (42530016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b15eba8233e4d4e24fabc1dd85371436615e58ac93055f8d325f9a1c061f6dbd`  
		Last Modified: Sat, 19 Dec 2026 02:41:54 GMT  
		Size: 1.9 MB (1866311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f633273533f0c8cf9da79c5b8f77ce1a09112799c5ac8c392d7a6aa99ad24bd`  
		Last Modified: Sat, 19 Dec 2026 02:42:00 GMT  
		Size: 271.6 MB (271628242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:d156500015ccfa9fd70ea3cd6d2f273ec9582332900a7eba8d80bbf32d1e4182
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 KB (20615 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:848ecda2659e6df49e9afe2a1437f04a60c9a9d5bb1de27b0304a0d9862dea18`

```dockerfile
```

-	Layers:
	-	`sha256:5d71fb8ffb7178494c255451e061fc455c2027297b8e54dca4cec9cfb1970eab`  
		Last Modified: Sat, 19 Dec 2026 02:41:54 GMT  
		Size: 20.6 KB (20615 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:stable-sdk` - linux; arm variant v7

```console
$ docker pull dart@sha256:b6fe269501cdc141502ae90ac86a9968328f93c8f9eac45567608b240bfe949a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **238.7 MB (238680453 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3e9c0957ffb998c88bda6edd802cf33abaebef9cfc376bbc182cb570c390517`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:39 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:19:39 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 03:19:39 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 03:19:39 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:19:39 GMT
WORKDIR /root
# Sat, 19 Dec 2026 03:19:47 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5aedcd506795179dfac4578faa3796d3e4d958b46c3163f3a511bf6c6129ecdf`  
		Last Modified: Sat, 19 Dec 2026 03:20:11 GMT  
		Size: 37.5 MB (37531758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c5a9370bcf5c9237ba8dc65143439bd5afdb54a0bf8adea6ffba7fe7cfcbdc2`  
		Last Modified: Sat, 19 Dec 2026 03:20:09 GMT  
		Size: 1.3 MB (1271389 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a2e9e50ceec00f4a765d12021a5da858722f24a2996b60d01bc175afa427d1d`  
		Last Modified: Sat, 19 Dec 2026 03:20:13 GMT  
		Size: 173.5 MB (173528534 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:21265c7fda964479727cebfc39dd01ca6232873187195749b8fac311b6c13e24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a709365547546d0a60a8acc97c0573a824f361f7666918ee365fa93c7891af27`

```dockerfile
```

-	Layers:
	-	`sha256:6b59d6947a75681c37076c60258a95f7b974f2962321a167a1242672edd7532b`  
		Last Modified: Sat, 19 Dec 2026 03:20:09 GMT  
		Size: 20.8 KB (20770 bytes)  
		MIME: application/vnd.in-toto+json

### `dart:stable-sdk` - linux; arm64 variant v8

```console
$ docker pull dart@sha256:870973deda53f9c75a84f9d6156e4dbbad7e2490c0a1add709c0ed939b3c62b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.0 MB (344049938 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b328f646650e3ce4da4c9f458b55d9a8e27178742a2699e0d78ca9d9f8f21bb3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:27 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         dnsutils         git         openssh-client         unzip     ;     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:45:28 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             TRIPLET="x86_64-linux-gnu" ;             FILES="/lib64/ld-linux-x86-64.so.2" ;;         armhf)             TRIPLET="arm-linux-gnueabihf" ;             FILES="/lib/ld-linux-armhf.so.3                 /lib/arm-linux-gnueabihf/ld-linux-armhf.so.3";;         arm64)             TRIPLET="aarch64-linux-gnu" ;             FILES="/lib/ld-linux-aarch64.so.1                 /lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" ;;         riscv64)             TRIPLET="riscv64-linux-gnu" ;             FILES="/lib/ld-linux-riscv64-lp64d.so.1                 /lib/riscv64-linux-gnu/ld-linux-riscv64-lp64d.so.1" ;;         *)             echo "Unsupported architecture" ;             exit 5;;     esac;     FILES="$FILES         /etc/nsswitch.conf         /etc/ssl/certs         /usr/share/ca-certificates         /lib/$TRIPLET/libc.so.6         /lib/$TRIPLET/libdl.so.2         /lib/$TRIPLET/libm.so.6         /lib/$TRIPLET/libnss_dns.so.2         /lib/$TRIPLET/libpthread.so.0         /lib/$TRIPLET/libresolv.so.2         /lib/$TRIPLET/librt.so.1";     for f in $FILES; do         dir=$(dirname "$f");         mkdir -p "/runtime$dir";         cp --archive --link --dereference --no-target-directory "$f" "/runtime$f";     done # buildkit
# Sat, 19 Dec 2026 02:45:28 GMT
ENV DART_SDK=/usr/lib/dart
# Sat, 19 Dec 2026 02:45:28 GMT
ENV PATH=/usr/lib/dart/bin:/root/.pub-cache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:45:28 GMT
WORKDIR /root
# Sat, 19 Dec 2026 02:45:39 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc92b988aa1e011e34f14cfafcccfef642867ca3f64d93049b60d384559ca242`  
		Last Modified: Sat, 19 Dec 2026 02:46:12 GMT  
		Size: 42.3 MB (42333566 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:219a2fcf374403c8d8abad61a585ba32d0590f2191f6b924fedd1158ebe71d4f`  
		Last Modified: Sat, 19 Dec 2026 02:46:10 GMT  
		Size: 1.6 MB (1562214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59241754d514d6d3632001edfedac952924e7fb0217f1df1ec7045cb49ce01bc`  
		Last Modified: Sat, 19 Dec 2026 02:46:16 GMT  
		Size: 269.9 MB (269869835 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:a823e748b3950866578e3b74c2852a0292bc11beb1efb2741fa38f2d6e4d3027
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.8 KB (20822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2c4fc04dc7587e95da7b1bee85797ff6fc7a4e97a268aee1b0554dc4a865ab5`

```dockerfile
```

-	Layers:
	-	`sha256:b2cc049e79be69115b6b175472443153dc7a182574998b830c2cbd491281dace`  
		Last Modified: Sat, 19 Dec 2026 02:46:10 GMT  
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
