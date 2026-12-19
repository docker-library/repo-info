## `dart:stable-sdk`

```console
$ docker pull dart@sha256:d8305614715c7638d847ad57904cd96e4f407363b5cd11984010ec66ab8e0f47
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
$ docker pull dart@sha256:f6aba31073fa4ad7db3d3b310cbbfc058edc28fc4cc1598309061c3f64df87a4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **275.7 MB (275654527 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:58b99e8564e802312292d6a45d503c94de305788c78883ea8d2f1ddcd7c1d605`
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
# Tue, 15 Dec 2026 19:34:07 GMT
RUN set -eux;     case "$(dpkg --print-architecture)" in         amd64)             DART_SHA256=182f6749b1e8c5e3dd7befbed531e0ef99b63f6880b4caba99f6719b503d5070;             SDK_ARCH="x64";;         armhf)             DART_SHA256=ccdb79e8c7dbee7abbed2b89c273b4a31404e25e815be7a32a452a754d8053fe;             SDK_ARCH="arm";;         arm64)             DART_SHA256=be4cb7cfdcd6902e470ce964ade174194a6f5bbdff6eab4fc3fe163343088e40;             SDK_ARCH="arm64";;         riscv64)             DART_SHA256=340394de5a93ada2d84f06e1e2d6f5f9eb43e0fa3a60e2958124be75281f8231;             SDK_ARCH="riscv64";;     esac;     SDK="dartsdk-linux-${SDK_ARCH}-release.zip";     BASEURL="https://storage.googleapis.com/dart-archive/channels";     URL="$BASEURL/stable/release/3.14.4/sdk/$SDK";     echo "SDK: $URL" >> dart_setup.log ;     curl -fLO "$URL";     echo "$DART_SHA256 *$SDK"         | sha256sum --check --status --strict -;     unzip "$SDK" && mv dart-sdk "$DART_SDK" && rm "$SDK"         && chmod 755 "$DART_SDK" && chmod 755 "$DART_SDK/bin"; # buildkit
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
	-	`sha256:e1d5b8e955f23798d87f9d21b74cfeba8a79e8be408dae64ea4db35b2aa82fc5`  
		Last Modified: Tue, 15 Dec 2026 19:39:29 GMT  
		Size: 201.5 MB (201528981 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `dart:stable-sdk` - unknown; unknown

```console
$ docker pull dart@sha256:848f723cbe994245a53b27459bf34bc168f48ab5a95092d87e20adc12e3f38e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 KB (20700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:933213cba6f1e2220da8df25b0af185b0a7ae440a9c1e04ad8639d39e104b6f1`

```dockerfile
```

-	Layers:
	-	`sha256:5eb0990416e017654340b77a4121c2b2e05005570a0367cf0b77a5f4c0d2ad74`  
		Last Modified: Tue, 15 Dec 2026 19:38:52 GMT  
		Size: 20.7 KB (20700 bytes)  
		MIME: application/vnd.in-toto+json
