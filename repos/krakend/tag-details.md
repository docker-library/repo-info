<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `krakend`

-	[`krakend:3`](#krakend3)
-	[`krakend:3.0`](#krakend30)
-	[`krakend:3.0.7`](#krakend307)
-	[`krakend:latest`](#krakendlatest)

## `krakend:3`

```console
$ docker pull krakend@sha256:c07fd13e8e902fb829742e73a9d12373a9a24a147ea40ab2df59fff3cef6da20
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
$ docker pull krakend@sha256:4475c68a9c6f16d5f788ea798e5e71695229567ce41836a8e61e511f2d2b2f05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.0 MB (45964081 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:760e9d2db36d8e0f3354b636fddf20be4eb124527f810959a67a5eead029873a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:13:57 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Wed, 16 Dec 2026 02:13:57 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Wed, 16 Dec 2026 02:14:02 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=a920299b4575fd95775e3d0175dae67cf8f62adf89adf3dbfcb4175ac6ecd5599faaa6511f2768f08e3c20eaa940b1e44e0d66866ed288c328be184bd8c858d5; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=94ea2335fb8e58b949f517b6c33a08500f0c919d299389eb7832bcbb5fdcbf60277ab5dde00aa1b0e495e4810636c62950b327888a48c9f68342279918ca8271; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Wed, 16 Dec 2026 02:14:02 GMT
WORKDIR /etc/krakend
# Wed, 16 Dec 2026 02:14:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:14:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:02 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Wed, 16 Dec 2026 02:14:02 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7be38b5c5b01763554afcec0ef4224248d64ae7a7401aff629f2076fc432d6c3`  
		Last Modified: Wed, 16 Dec 2026 02:14:09 GMT  
		Size: 420.1 KB (420115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83334149bf168637e5eedcd9463ba6dac172ead4345ca16a78bac6e5dc06a05e`  
		Last Modified: Wed, 16 Dec 2026 02:14:10 GMT  
		Size: 41.3 MB (41334095 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc9b9882cb2fbf6c11cfca527866a7e490bdf75a6c1661d9fe2b505725c465f2`  
		Last Modified: Wed, 16 Dec 2026 02:14:09 GMT  
		Size: 627.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:3` - unknown; unknown

```console
$ docker pull krakend@sha256:8119f610094e80d6acf5736c6c55093ed5eae5d1535cec89fb40f196abf96084
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.2 KB (15246 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:05f863e922ffd3d8d30e5baa16c12993b205f1455664a2d4e81d8cc48c3834bd`

```dockerfile
```

-	Layers:
	-	`sha256:312ab06e6a9c8dcd9564e24744f06fe2e0cfd67c2b78309fddc872eedca1ddd8`  
		Last Modified: Wed, 16 Dec 2026 02:14:09 GMT  
		Size: 15.2 KB (15246 bytes)  
		MIME: application/vnd.in-toto+json

## `krakend:3.0`

```console
$ docker pull krakend@sha256:c07fd13e8e902fb829742e73a9d12373a9a24a147ea40ab2df59fff3cef6da20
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
$ docker pull krakend@sha256:4475c68a9c6f16d5f788ea798e5e71695229567ce41836a8e61e511f2d2b2f05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.0 MB (45964081 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:760e9d2db36d8e0f3354b636fddf20be4eb124527f810959a67a5eead029873a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:13:57 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Wed, 16 Dec 2026 02:13:57 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Wed, 16 Dec 2026 02:14:02 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=a920299b4575fd95775e3d0175dae67cf8f62adf89adf3dbfcb4175ac6ecd5599faaa6511f2768f08e3c20eaa940b1e44e0d66866ed288c328be184bd8c858d5; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=94ea2335fb8e58b949f517b6c33a08500f0c919d299389eb7832bcbb5fdcbf60277ab5dde00aa1b0e495e4810636c62950b327888a48c9f68342279918ca8271; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Wed, 16 Dec 2026 02:14:02 GMT
WORKDIR /etc/krakend
# Wed, 16 Dec 2026 02:14:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:14:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:02 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Wed, 16 Dec 2026 02:14:02 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7be38b5c5b01763554afcec0ef4224248d64ae7a7401aff629f2076fc432d6c3`  
		Last Modified: Wed, 16 Dec 2026 02:14:09 GMT  
		Size: 420.1 KB (420115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83334149bf168637e5eedcd9463ba6dac172ead4345ca16a78bac6e5dc06a05e`  
		Last Modified: Wed, 16 Dec 2026 02:14:10 GMT  
		Size: 41.3 MB (41334095 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc9b9882cb2fbf6c11cfca527866a7e490bdf75a6c1661d9fe2b505725c465f2`  
		Last Modified: Wed, 16 Dec 2026 02:14:09 GMT  
		Size: 627.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:3.0` - unknown; unknown

```console
$ docker pull krakend@sha256:8119f610094e80d6acf5736c6c55093ed5eae5d1535cec89fb40f196abf96084
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.2 KB (15246 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:05f863e922ffd3d8d30e5baa16c12993b205f1455664a2d4e81d8cc48c3834bd`

```dockerfile
```

-	Layers:
	-	`sha256:312ab06e6a9c8dcd9564e24744f06fe2e0cfd67c2b78309fddc872eedca1ddd8`  
		Last Modified: Wed, 16 Dec 2026 02:14:09 GMT  
		Size: 15.2 KB (15246 bytes)  
		MIME: application/vnd.in-toto+json

## `krakend:3.0.7`

```console
$ docker pull krakend@sha256:c07fd13e8e902fb829742e73a9d12373a9a24a147ea40ab2df59fff3cef6da20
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
$ docker pull krakend@sha256:4475c68a9c6f16d5f788ea798e5e71695229567ce41836a8e61e511f2d2b2f05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.0 MB (45964081 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:760e9d2db36d8e0f3354b636fddf20be4eb124527f810959a67a5eead029873a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:13:57 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Wed, 16 Dec 2026 02:13:57 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Wed, 16 Dec 2026 02:14:02 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=a920299b4575fd95775e3d0175dae67cf8f62adf89adf3dbfcb4175ac6ecd5599faaa6511f2768f08e3c20eaa940b1e44e0d66866ed288c328be184bd8c858d5; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=94ea2335fb8e58b949f517b6c33a08500f0c919d299389eb7832bcbb5fdcbf60277ab5dde00aa1b0e495e4810636c62950b327888a48c9f68342279918ca8271; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Wed, 16 Dec 2026 02:14:02 GMT
WORKDIR /etc/krakend
# Wed, 16 Dec 2026 02:14:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:14:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:02 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Wed, 16 Dec 2026 02:14:02 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7be38b5c5b01763554afcec0ef4224248d64ae7a7401aff629f2076fc432d6c3`  
		Last Modified: Wed, 16 Dec 2026 02:14:09 GMT  
		Size: 420.1 KB (420115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83334149bf168637e5eedcd9463ba6dac172ead4345ca16a78bac6e5dc06a05e`  
		Last Modified: Wed, 16 Dec 2026 02:14:10 GMT  
		Size: 41.3 MB (41334095 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc9b9882cb2fbf6c11cfca527866a7e490bdf75a6c1661d9fe2b505725c465f2`  
		Last Modified: Wed, 16 Dec 2026 02:14:09 GMT  
		Size: 627.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:3.0.7` - unknown; unknown

```console
$ docker pull krakend@sha256:8119f610094e80d6acf5736c6c55093ed5eae5d1535cec89fb40f196abf96084
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.2 KB (15246 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:05f863e922ffd3d8d30e5baa16c12993b205f1455664a2d4e81d8cc48c3834bd`

```dockerfile
```

-	Layers:
	-	`sha256:312ab06e6a9c8dcd9564e24744f06fe2e0cfd67c2b78309fddc872eedca1ddd8`  
		Last Modified: Wed, 16 Dec 2026 02:14:09 GMT  
		Size: 15.2 KB (15246 bytes)  
		MIME: application/vnd.in-toto+json

## `krakend:latest`

```console
$ docker pull krakend@sha256:c07fd13e8e902fb829742e73a9d12373a9a24a147ea40ab2df59fff3cef6da20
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
$ docker pull krakend@sha256:4475c68a9c6f16d5f788ea798e5e71695229567ce41836a8e61e511f2d2b2f05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.0 MB (45964081 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:760e9d2db36d8e0f3354b636fddf20be4eb124527f810959a67a5eead029873a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:13:57 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Wed, 16 Dec 2026 02:13:57 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Wed, 16 Dec 2026 02:14:02 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=a920299b4575fd95775e3d0175dae67cf8f62adf89adf3dbfcb4175ac6ecd5599faaa6511f2768f08e3c20eaa940b1e44e0d66866ed288c328be184bd8c858d5; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=94ea2335fb8e58b949f517b6c33a08500f0c919d299389eb7832bcbb5fdcbf60277ab5dde00aa1b0e495e4810636c62950b327888a48c9f68342279918ca8271; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Wed, 16 Dec 2026 02:14:02 GMT
WORKDIR /etc/krakend
# Wed, 16 Dec 2026 02:14:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:14:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:02 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Wed, 16 Dec 2026 02:14:02 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7be38b5c5b01763554afcec0ef4224248d64ae7a7401aff629f2076fc432d6c3`  
		Last Modified: Wed, 16 Dec 2026 02:14:09 GMT  
		Size: 420.1 KB (420115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83334149bf168637e5eedcd9463ba6dac172ead4345ca16a78bac6e5dc06a05e`  
		Last Modified: Wed, 16 Dec 2026 02:14:10 GMT  
		Size: 41.3 MB (41334095 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc9b9882cb2fbf6c11cfca527866a7e490bdf75a6c1661d9fe2b505725c465f2`  
		Last Modified: Wed, 16 Dec 2026 02:14:09 GMT  
		Size: 627.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:latest` - unknown; unknown

```console
$ docker pull krakend@sha256:8119f610094e80d6acf5736c6c55093ed5eae5d1535cec89fb40f196abf96084
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.2 KB (15246 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:05f863e922ffd3d8d30e5baa16c12993b205f1455664a2d4e81d8cc48c3834bd`

```dockerfile
```

-	Layers:
	-	`sha256:312ab06e6a9c8dcd9564e24744f06fe2e0cfd67c2b78309fddc872eedca1ddd8`  
		Last Modified: Wed, 16 Dec 2026 02:14:09 GMT  
		Size: 15.2 KB (15246 bytes)  
		MIME: application/vnd.in-toto+json
