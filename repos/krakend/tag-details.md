<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `krakend`

-	[`krakend:3`](#krakend3)
-	[`krakend:3.0`](#krakend30)
-	[`krakend:3.0.7`](#krakend307)
-	[`krakend:latest`](#krakendlatest)

## `krakend:3`

```console
$ docker pull krakend@sha256:5b8fbadcd957aade1b5af6a73c854535dd46bb4058c1010007d5270223401bc1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `krakend:3` - linux; amd64

```console
$ docker pull krakend@sha256:1456d9b9555043d3411281d14a3d7964fbe3f85b64e0d8ba7ef37fcdcda91f95
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.2 MB (49214891 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ef08635018e1434db5bb0f6a7d02a0f32ef6b693662bc1f95dfcc2eae18506e9`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 21:13:21 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Wed, 09 Dec 2026 21:13:21 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Wed, 09 Dec 2026 21:13:26 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=a920299b4575fd95775e3d0175dae67cf8f62adf89adf3dbfcb4175ac6ecd5599faaa6511f2768f08e3c20eaa940b1e44e0d66866ed288c328be184bd8c858d5; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=94ea2335fb8e58b949f517b6c33a08500f0c919d299389eb7832bcbb5fdcbf60277ab5dde00aa1b0e495e4810636c62950b327888a48c9f68342279918ca8271; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Wed, 09 Dec 2026 21:13:26 GMT
WORKDIR /etc/krakend
# Wed, 09 Dec 2026 21:13:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:13:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:13:26 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Wed, 09 Dec 2026 21:13:26 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:194152650578ec650acbeef584a18472643943976fc9dbb8a0994d7e87adb457`  
		Last Modified: Wed, 09 Dec 2026 21:13:33 GMT  
		Size: 415.9 KB (415944 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3b07c420ec787149bbea0dfbbb2d08d6fe4da90a7c6f3028d107318abfdb8ae`  
		Last Modified: Wed, 09 Dec 2026 21:13:34 GMT  
		Size: 44.9 MB (44928204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0ab911419292742e54fc7451609c659caf1a7d0bbe0a161c18b23b77f0d7af7`  
		Last Modified: Wed, 09 Dec 2026 21:13:33 GMT  
		Size: 627.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:3` - unknown; unknown

```console
$ docker pull krakend@sha256:0ca92842682bbd90354dddd0746369b0d060ebaf23d53ffc9a58f5dbf3284e39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.1 KB (15126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6278870655b5afc28df7aecffdfb5650cd3128dbec505ddf6a725827e9412f11`

```dockerfile
```

-	Layers:
	-	`sha256:8f249f073edf06235fa39cf5cb323e7b1cd25739abe6eb4ad934bc1bd37b1afe`  
		Last Modified: Wed, 09 Dec 2026 21:13:33 GMT  
		Size: 15.1 KB (15126 bytes)  
		MIME: application/vnd.in-toto+json

### `krakend:3` - linux; arm64 variant v8

```console
$ docker pull krakend@sha256:e6e520b84f87747568bd844647916847a5879adaba5a2febbbfc22b262ac0a13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.0 MB (45960203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7da870afdfed9081eb0955df013d3538aa7506a83cdb17bda0a5f0eeda5c4431`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 21:22:30 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Wed, 09 Dec 2026 21:22:30 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Wed, 09 Dec 2026 21:22:35 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=a920299b4575fd95775e3d0175dae67cf8f62adf89adf3dbfcb4175ac6ecd5599faaa6511f2768f08e3c20eaa940b1e44e0d66866ed288c328be184bd8c858d5; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=94ea2335fb8e58b949f517b6c33a08500f0c919d299389eb7832bcbb5fdcbf60277ab5dde00aa1b0e495e4810636c62950b327888a48c9f68342279918ca8271; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Wed, 09 Dec 2026 21:22:35 GMT
WORKDIR /etc/krakend
# Wed, 09 Dec 2026 21:22:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:22:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:22:35 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Wed, 09 Dec 2026 21:22:35 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e31fbe6091af13475f8e40340b10535a14546d90d557357f80602a410bcd8f3e`  
		Last Modified: Wed, 09 Dec 2026 21:22:42 GMT  
		Size: 420.1 KB (420113 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e03a55ade1582d0afa25e36490e4bfec0902940507052726c301b04b947d7f4`  
		Last Modified: Wed, 09 Dec 2026 21:22:43 GMT  
		Size: 41.3 MB (41334108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f44749914e543d986314930b1bb74f28845efb6e4805b2e885dd498f26290d6e`  
		Last Modified: Wed, 09 Dec 2026 21:22:42 GMT  
		Size: 630.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:3` - unknown; unknown

```console
$ docker pull krakend@sha256:542aed88d313dad3c60189b066d6943e610a3be035a63dee2fd64373e2a55a9c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.2 KB (15246 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d244d35d31f11a72d4bb807eaeeb0b6dcee1ba67d94c672713e3301ededacea5`

```dockerfile
```

-	Layers:
	-	`sha256:1f717e8bcfc835a8f386289188ff91b5e560eb4fb7ac496bbdae595e032251dd`  
		Last Modified: Wed, 09 Dec 2026 21:22:42 GMT  
		Size: 15.2 KB (15246 bytes)  
		MIME: application/vnd.in-toto+json

## `krakend:3.0`

```console
$ docker pull krakend@sha256:5b8fbadcd957aade1b5af6a73c854535dd46bb4058c1010007d5270223401bc1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `krakend:3.0` - linux; amd64

```console
$ docker pull krakend@sha256:1456d9b9555043d3411281d14a3d7964fbe3f85b64e0d8ba7ef37fcdcda91f95
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.2 MB (49214891 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ef08635018e1434db5bb0f6a7d02a0f32ef6b693662bc1f95dfcc2eae18506e9`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 21:13:21 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Wed, 09 Dec 2026 21:13:21 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Wed, 09 Dec 2026 21:13:26 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=a920299b4575fd95775e3d0175dae67cf8f62adf89adf3dbfcb4175ac6ecd5599faaa6511f2768f08e3c20eaa940b1e44e0d66866ed288c328be184bd8c858d5; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=94ea2335fb8e58b949f517b6c33a08500f0c919d299389eb7832bcbb5fdcbf60277ab5dde00aa1b0e495e4810636c62950b327888a48c9f68342279918ca8271; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Wed, 09 Dec 2026 21:13:26 GMT
WORKDIR /etc/krakend
# Wed, 09 Dec 2026 21:13:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:13:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:13:26 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Wed, 09 Dec 2026 21:13:26 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:194152650578ec650acbeef584a18472643943976fc9dbb8a0994d7e87adb457`  
		Last Modified: Wed, 09 Dec 2026 21:13:33 GMT  
		Size: 415.9 KB (415944 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3b07c420ec787149bbea0dfbbb2d08d6fe4da90a7c6f3028d107318abfdb8ae`  
		Last Modified: Wed, 09 Dec 2026 21:13:34 GMT  
		Size: 44.9 MB (44928204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0ab911419292742e54fc7451609c659caf1a7d0bbe0a161c18b23b77f0d7af7`  
		Last Modified: Wed, 09 Dec 2026 21:13:33 GMT  
		Size: 627.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:3.0` - unknown; unknown

```console
$ docker pull krakend@sha256:0ca92842682bbd90354dddd0746369b0d060ebaf23d53ffc9a58f5dbf3284e39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.1 KB (15126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6278870655b5afc28df7aecffdfb5650cd3128dbec505ddf6a725827e9412f11`

```dockerfile
```

-	Layers:
	-	`sha256:8f249f073edf06235fa39cf5cb323e7b1cd25739abe6eb4ad934bc1bd37b1afe`  
		Last Modified: Wed, 09 Dec 2026 21:13:33 GMT  
		Size: 15.1 KB (15126 bytes)  
		MIME: application/vnd.in-toto+json

### `krakend:3.0` - linux; arm64 variant v8

```console
$ docker pull krakend@sha256:e6e520b84f87747568bd844647916847a5879adaba5a2febbbfc22b262ac0a13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.0 MB (45960203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7da870afdfed9081eb0955df013d3538aa7506a83cdb17bda0a5f0eeda5c4431`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 21:22:30 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Wed, 09 Dec 2026 21:22:30 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Wed, 09 Dec 2026 21:22:35 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=a920299b4575fd95775e3d0175dae67cf8f62adf89adf3dbfcb4175ac6ecd5599faaa6511f2768f08e3c20eaa940b1e44e0d66866ed288c328be184bd8c858d5; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=94ea2335fb8e58b949f517b6c33a08500f0c919d299389eb7832bcbb5fdcbf60277ab5dde00aa1b0e495e4810636c62950b327888a48c9f68342279918ca8271; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Wed, 09 Dec 2026 21:22:35 GMT
WORKDIR /etc/krakend
# Wed, 09 Dec 2026 21:22:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:22:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:22:35 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Wed, 09 Dec 2026 21:22:35 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e31fbe6091af13475f8e40340b10535a14546d90d557357f80602a410bcd8f3e`  
		Last Modified: Wed, 09 Dec 2026 21:22:42 GMT  
		Size: 420.1 KB (420113 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e03a55ade1582d0afa25e36490e4bfec0902940507052726c301b04b947d7f4`  
		Last Modified: Wed, 09 Dec 2026 21:22:43 GMT  
		Size: 41.3 MB (41334108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f44749914e543d986314930b1bb74f28845efb6e4805b2e885dd498f26290d6e`  
		Last Modified: Wed, 09 Dec 2026 21:22:42 GMT  
		Size: 630.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:3.0` - unknown; unknown

```console
$ docker pull krakend@sha256:542aed88d313dad3c60189b066d6943e610a3be035a63dee2fd64373e2a55a9c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.2 KB (15246 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d244d35d31f11a72d4bb807eaeeb0b6dcee1ba67d94c672713e3301ededacea5`

```dockerfile
```

-	Layers:
	-	`sha256:1f717e8bcfc835a8f386289188ff91b5e560eb4fb7ac496bbdae595e032251dd`  
		Last Modified: Wed, 09 Dec 2026 21:22:42 GMT  
		Size: 15.2 KB (15246 bytes)  
		MIME: application/vnd.in-toto+json

## `krakend:3.0.7`

```console
$ docker pull krakend@sha256:5b8fbadcd957aade1b5af6a73c854535dd46bb4058c1010007d5270223401bc1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `krakend:3.0.7` - linux; amd64

```console
$ docker pull krakend@sha256:1456d9b9555043d3411281d14a3d7964fbe3f85b64e0d8ba7ef37fcdcda91f95
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.2 MB (49214891 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ef08635018e1434db5bb0f6a7d02a0f32ef6b693662bc1f95dfcc2eae18506e9`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 21:13:21 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Wed, 09 Dec 2026 21:13:21 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Wed, 09 Dec 2026 21:13:26 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=a920299b4575fd95775e3d0175dae67cf8f62adf89adf3dbfcb4175ac6ecd5599faaa6511f2768f08e3c20eaa940b1e44e0d66866ed288c328be184bd8c858d5; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=94ea2335fb8e58b949f517b6c33a08500f0c919d299389eb7832bcbb5fdcbf60277ab5dde00aa1b0e495e4810636c62950b327888a48c9f68342279918ca8271; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Wed, 09 Dec 2026 21:13:26 GMT
WORKDIR /etc/krakend
# Wed, 09 Dec 2026 21:13:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:13:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:13:26 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Wed, 09 Dec 2026 21:13:26 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:194152650578ec650acbeef584a18472643943976fc9dbb8a0994d7e87adb457`  
		Last Modified: Wed, 09 Dec 2026 21:13:33 GMT  
		Size: 415.9 KB (415944 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3b07c420ec787149bbea0dfbbb2d08d6fe4da90a7c6f3028d107318abfdb8ae`  
		Last Modified: Wed, 09 Dec 2026 21:13:34 GMT  
		Size: 44.9 MB (44928204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0ab911419292742e54fc7451609c659caf1a7d0bbe0a161c18b23b77f0d7af7`  
		Last Modified: Wed, 09 Dec 2026 21:13:33 GMT  
		Size: 627.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:3.0.7` - unknown; unknown

```console
$ docker pull krakend@sha256:0ca92842682bbd90354dddd0746369b0d060ebaf23d53ffc9a58f5dbf3284e39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.1 KB (15126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6278870655b5afc28df7aecffdfb5650cd3128dbec505ddf6a725827e9412f11`

```dockerfile
```

-	Layers:
	-	`sha256:8f249f073edf06235fa39cf5cb323e7b1cd25739abe6eb4ad934bc1bd37b1afe`  
		Last Modified: Wed, 09 Dec 2026 21:13:33 GMT  
		Size: 15.1 KB (15126 bytes)  
		MIME: application/vnd.in-toto+json

### `krakend:3.0.7` - linux; arm64 variant v8

```console
$ docker pull krakend@sha256:e6e520b84f87747568bd844647916847a5879adaba5a2febbbfc22b262ac0a13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.0 MB (45960203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7da870afdfed9081eb0955df013d3538aa7506a83cdb17bda0a5f0eeda5c4431`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 21:22:30 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Wed, 09 Dec 2026 21:22:30 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Wed, 09 Dec 2026 21:22:35 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=a920299b4575fd95775e3d0175dae67cf8f62adf89adf3dbfcb4175ac6ecd5599faaa6511f2768f08e3c20eaa940b1e44e0d66866ed288c328be184bd8c858d5; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=94ea2335fb8e58b949f517b6c33a08500f0c919d299389eb7832bcbb5fdcbf60277ab5dde00aa1b0e495e4810636c62950b327888a48c9f68342279918ca8271; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Wed, 09 Dec 2026 21:22:35 GMT
WORKDIR /etc/krakend
# Wed, 09 Dec 2026 21:22:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:22:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:22:35 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Wed, 09 Dec 2026 21:22:35 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e31fbe6091af13475f8e40340b10535a14546d90d557357f80602a410bcd8f3e`  
		Last Modified: Wed, 09 Dec 2026 21:22:42 GMT  
		Size: 420.1 KB (420113 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e03a55ade1582d0afa25e36490e4bfec0902940507052726c301b04b947d7f4`  
		Last Modified: Wed, 09 Dec 2026 21:22:43 GMT  
		Size: 41.3 MB (41334108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f44749914e543d986314930b1bb74f28845efb6e4805b2e885dd498f26290d6e`  
		Last Modified: Wed, 09 Dec 2026 21:22:42 GMT  
		Size: 630.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:3.0.7` - unknown; unknown

```console
$ docker pull krakend@sha256:542aed88d313dad3c60189b066d6943e610a3be035a63dee2fd64373e2a55a9c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.2 KB (15246 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d244d35d31f11a72d4bb807eaeeb0b6dcee1ba67d94c672713e3301ededacea5`

```dockerfile
```

-	Layers:
	-	`sha256:1f717e8bcfc835a8f386289188ff91b5e560eb4fb7ac496bbdae595e032251dd`  
		Last Modified: Wed, 09 Dec 2026 21:22:42 GMT  
		Size: 15.2 KB (15246 bytes)  
		MIME: application/vnd.in-toto+json

## `krakend:latest`

```console
$ docker pull krakend@sha256:5b8fbadcd957aade1b5af6a73c854535dd46bb4058c1010007d5270223401bc1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `krakend:latest` - linux; amd64

```console
$ docker pull krakend@sha256:1456d9b9555043d3411281d14a3d7964fbe3f85b64e0d8ba7ef37fcdcda91f95
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.2 MB (49214891 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ef08635018e1434db5bb0f6a7d02a0f32ef6b693662bc1f95dfcc2eae18506e9`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 21:13:21 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Wed, 09 Dec 2026 21:13:21 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Wed, 09 Dec 2026 21:13:26 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=a920299b4575fd95775e3d0175dae67cf8f62adf89adf3dbfcb4175ac6ecd5599faaa6511f2768f08e3c20eaa940b1e44e0d66866ed288c328be184bd8c858d5; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=94ea2335fb8e58b949f517b6c33a08500f0c919d299389eb7832bcbb5fdcbf60277ab5dde00aa1b0e495e4810636c62950b327888a48c9f68342279918ca8271; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Wed, 09 Dec 2026 21:13:26 GMT
WORKDIR /etc/krakend
# Wed, 09 Dec 2026 21:13:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:13:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:13:26 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Wed, 09 Dec 2026 21:13:26 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:194152650578ec650acbeef584a18472643943976fc9dbb8a0994d7e87adb457`  
		Last Modified: Wed, 09 Dec 2026 21:13:33 GMT  
		Size: 415.9 KB (415944 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3b07c420ec787149bbea0dfbbb2d08d6fe4da90a7c6f3028d107318abfdb8ae`  
		Last Modified: Wed, 09 Dec 2026 21:13:34 GMT  
		Size: 44.9 MB (44928204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0ab911419292742e54fc7451609c659caf1a7d0bbe0a161c18b23b77f0d7af7`  
		Last Modified: Wed, 09 Dec 2026 21:13:33 GMT  
		Size: 627.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:latest` - unknown; unknown

```console
$ docker pull krakend@sha256:0ca92842682bbd90354dddd0746369b0d060ebaf23d53ffc9a58f5dbf3284e39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.1 KB (15126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6278870655b5afc28df7aecffdfb5650cd3128dbec505ddf6a725827e9412f11`

```dockerfile
```

-	Layers:
	-	`sha256:8f249f073edf06235fa39cf5cb323e7b1cd25739abe6eb4ad934bc1bd37b1afe`  
		Last Modified: Wed, 09 Dec 2026 21:13:33 GMT  
		Size: 15.1 KB (15126 bytes)  
		MIME: application/vnd.in-toto+json

### `krakend:latest` - linux; arm64 variant v8

```console
$ docker pull krakend@sha256:e6e520b84f87747568bd844647916847a5879adaba5a2febbbfc22b262ac0a13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.0 MB (45960203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7da870afdfed9081eb0955df013d3538aa7506a83cdb17bda0a5f0eeda5c4431`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 21:22:30 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Wed, 09 Dec 2026 21:22:30 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Wed, 09 Dec 2026 21:22:35 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=a920299b4575fd95775e3d0175dae67cf8f62adf89adf3dbfcb4175ac6ecd5599faaa6511f2768f08e3c20eaa940b1e44e0d66866ed288c328be184bd8c858d5; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=94ea2335fb8e58b949f517b6c33a08500f0c919d299389eb7832bcbb5fdcbf60277ab5dde00aa1b0e495e4810636c62950b327888a48c9f68342279918ca8271; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Wed, 09 Dec 2026 21:22:35 GMT
WORKDIR /etc/krakend
# Wed, 09 Dec 2026 21:22:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:22:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:22:35 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Wed, 09 Dec 2026 21:22:35 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e31fbe6091af13475f8e40340b10535a14546d90d557357f80602a410bcd8f3e`  
		Last Modified: Wed, 09 Dec 2026 21:22:42 GMT  
		Size: 420.1 KB (420113 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e03a55ade1582d0afa25e36490e4bfec0902940507052726c301b04b947d7f4`  
		Last Modified: Wed, 09 Dec 2026 21:22:43 GMT  
		Size: 41.3 MB (41334108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f44749914e543d986314930b1bb74f28845efb6e4805b2e885dd498f26290d6e`  
		Last Modified: Wed, 09 Dec 2026 21:22:42 GMT  
		Size: 630.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:latest` - unknown; unknown

```console
$ docker pull krakend@sha256:542aed88d313dad3c60189b066d6943e610a3be035a63dee2fd64373e2a55a9c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.2 KB (15246 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d244d35d31f11a72d4bb807eaeeb0b6dcee1ba67d94c672713e3301ededacea5`

```dockerfile
```

-	Layers:
	-	`sha256:1f717e8bcfc835a8f386289188ff91b5e560eb4fb7ac496bbdae595e032251dd`  
		Last Modified: Wed, 09 Dec 2026 21:22:42 GMT  
		Size: 15.2 KB (15246 bytes)  
		MIME: application/vnd.in-toto+json
