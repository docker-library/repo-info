<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `krakend`

-	[`krakend:3`](#krakend3)
-	[`krakend:3.0`](#krakend30)
-	[`krakend:3.0.7`](#krakend307)
-	[`krakend:latest`](#krakendlatest)

## `krakend:3`

```console
$ docker pull krakend@sha256:de6f79be17a2b4d5cfa8d84fe634b440b1d1f59c14e4bb95fe6af3e99f7be6b6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `krakend:3` - linux; amd64

```console
$ docker pull krakend@sha256:a5899e3df2d07b7d4846a90a5dc62964baccaffb8f0873a35d8a07969c907387
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.2 MB (49218738 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63e5589b9d6ac5da740c33ba6967899cb533859057e241d00475aecf72b09bd2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:09 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Wed, 16 Dec 2026 02:14:09 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Wed, 16 Dec 2026 02:14:14 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=a920299b4575fd95775e3d0175dae67cf8f62adf89adf3dbfcb4175ac6ecd5599faaa6511f2768f08e3c20eaa940b1e44e0d66866ed288c328be184bd8c858d5; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=94ea2335fb8e58b949f517b6c33a08500f0c919d299389eb7832bcbb5fdcbf60277ab5dde00aa1b0e495e4810636c62950b327888a48c9f68342279918ca8271; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Wed, 16 Dec 2026 02:14:14 GMT
WORKDIR /etc/krakend
# Wed, 16 Dec 2026 02:14:14 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:14:14 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:14 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Wed, 16 Dec 2026 02:14:14 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1788a1d57b5ca6d807ca3df67c132a95893ecca752e21372314d7357653632c3`  
		Last Modified: Wed, 16 Dec 2026 02:14:21 GMT  
		Size: 415.9 KB (415945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ea3a05b61de8d98567367ee1ff3c7d7fe64c3bfdf2503910ddf3529fb80acee`  
		Last Modified: Wed, 16 Dec 2026 02:14:23 GMT  
		Size: 44.9 MB (44928318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf27a5346cc90ab801639a3327be046e3d7a6530ccfb66f5393ddacc4f471db0`  
		Last Modified: Wed, 16 Dec 2026 02:14:21 GMT  
		Size: 626.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:3` - unknown; unknown

```console
$ docker pull krakend@sha256:d7d30121312fb36bb4ce5091cc0c6f5fcf915be62b6678afc51b06b23fb3f7f1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.1 KB (15127 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4dde85438ccb93e764eec86f1b1ad97ba7af61bf39e486dc8b5cccdae11ecd9b`

```dockerfile
```

-	Layers:
	-	`sha256:c133e6abb54abc86d8633f6eabc9e10e0bc540e7b04d6da6b4b60c2b4a808174`  
		Last Modified: Wed, 16 Dec 2026 02:14:21 GMT  
		Size: 15.1 KB (15127 bytes)  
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
$ docker pull krakend@sha256:de6f79be17a2b4d5cfa8d84fe634b440b1d1f59c14e4bb95fe6af3e99f7be6b6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `krakend:3.0` - linux; amd64

```console
$ docker pull krakend@sha256:a5899e3df2d07b7d4846a90a5dc62964baccaffb8f0873a35d8a07969c907387
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.2 MB (49218738 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63e5589b9d6ac5da740c33ba6967899cb533859057e241d00475aecf72b09bd2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:09 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Wed, 16 Dec 2026 02:14:09 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Wed, 16 Dec 2026 02:14:14 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=a920299b4575fd95775e3d0175dae67cf8f62adf89adf3dbfcb4175ac6ecd5599faaa6511f2768f08e3c20eaa940b1e44e0d66866ed288c328be184bd8c858d5; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=94ea2335fb8e58b949f517b6c33a08500f0c919d299389eb7832bcbb5fdcbf60277ab5dde00aa1b0e495e4810636c62950b327888a48c9f68342279918ca8271; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Wed, 16 Dec 2026 02:14:14 GMT
WORKDIR /etc/krakend
# Wed, 16 Dec 2026 02:14:14 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:14:14 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:14 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Wed, 16 Dec 2026 02:14:14 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1788a1d57b5ca6d807ca3df67c132a95893ecca752e21372314d7357653632c3`  
		Last Modified: Wed, 16 Dec 2026 02:14:21 GMT  
		Size: 415.9 KB (415945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ea3a05b61de8d98567367ee1ff3c7d7fe64c3bfdf2503910ddf3529fb80acee`  
		Last Modified: Wed, 16 Dec 2026 02:14:23 GMT  
		Size: 44.9 MB (44928318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf27a5346cc90ab801639a3327be046e3d7a6530ccfb66f5393ddacc4f471db0`  
		Last Modified: Wed, 16 Dec 2026 02:14:21 GMT  
		Size: 626.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:3.0` - unknown; unknown

```console
$ docker pull krakend@sha256:d7d30121312fb36bb4ce5091cc0c6f5fcf915be62b6678afc51b06b23fb3f7f1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.1 KB (15127 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4dde85438ccb93e764eec86f1b1ad97ba7af61bf39e486dc8b5cccdae11ecd9b`

```dockerfile
```

-	Layers:
	-	`sha256:c133e6abb54abc86d8633f6eabc9e10e0bc540e7b04d6da6b4b60c2b4a808174`  
		Last Modified: Wed, 16 Dec 2026 02:14:21 GMT  
		Size: 15.1 KB (15127 bytes)  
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
$ docker pull krakend@sha256:de6f79be17a2b4d5cfa8d84fe634b440b1d1f59c14e4bb95fe6af3e99f7be6b6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `krakend:3.0.7` - linux; amd64

```console
$ docker pull krakend@sha256:a5899e3df2d07b7d4846a90a5dc62964baccaffb8f0873a35d8a07969c907387
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.2 MB (49218738 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63e5589b9d6ac5da740c33ba6967899cb533859057e241d00475aecf72b09bd2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:09 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Wed, 16 Dec 2026 02:14:09 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Wed, 16 Dec 2026 02:14:14 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=a920299b4575fd95775e3d0175dae67cf8f62adf89adf3dbfcb4175ac6ecd5599faaa6511f2768f08e3c20eaa940b1e44e0d66866ed288c328be184bd8c858d5; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=94ea2335fb8e58b949f517b6c33a08500f0c919d299389eb7832bcbb5fdcbf60277ab5dde00aa1b0e495e4810636c62950b327888a48c9f68342279918ca8271; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Wed, 16 Dec 2026 02:14:14 GMT
WORKDIR /etc/krakend
# Wed, 16 Dec 2026 02:14:14 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:14:14 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:14 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Wed, 16 Dec 2026 02:14:14 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1788a1d57b5ca6d807ca3df67c132a95893ecca752e21372314d7357653632c3`  
		Last Modified: Wed, 16 Dec 2026 02:14:21 GMT  
		Size: 415.9 KB (415945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ea3a05b61de8d98567367ee1ff3c7d7fe64c3bfdf2503910ddf3529fb80acee`  
		Last Modified: Wed, 16 Dec 2026 02:14:23 GMT  
		Size: 44.9 MB (44928318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf27a5346cc90ab801639a3327be046e3d7a6530ccfb66f5393ddacc4f471db0`  
		Last Modified: Wed, 16 Dec 2026 02:14:21 GMT  
		Size: 626.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:3.0.7` - unknown; unknown

```console
$ docker pull krakend@sha256:d7d30121312fb36bb4ce5091cc0c6f5fcf915be62b6678afc51b06b23fb3f7f1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.1 KB (15127 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4dde85438ccb93e764eec86f1b1ad97ba7af61bf39e486dc8b5cccdae11ecd9b`

```dockerfile
```

-	Layers:
	-	`sha256:c133e6abb54abc86d8633f6eabc9e10e0bc540e7b04d6da6b4b60c2b4a808174`  
		Last Modified: Wed, 16 Dec 2026 02:14:21 GMT  
		Size: 15.1 KB (15127 bytes)  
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
$ docker pull krakend@sha256:de6f79be17a2b4d5cfa8d84fe634b440b1d1f59c14e4bb95fe6af3e99f7be6b6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `krakend:latest` - linux; amd64

```console
$ docker pull krakend@sha256:a5899e3df2d07b7d4846a90a5dc62964baccaffb8f0873a35d8a07969c907387
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.2 MB (49218738 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63e5589b9d6ac5da740c33ba6967899cb533859057e241d00475aecf72b09bd2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:09 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Wed, 16 Dec 2026 02:14:09 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Wed, 16 Dec 2026 02:14:14 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=a920299b4575fd95775e3d0175dae67cf8f62adf89adf3dbfcb4175ac6ecd5599faaa6511f2768f08e3c20eaa940b1e44e0d66866ed288c328be184bd8c858d5; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=94ea2335fb8e58b949f517b6c33a08500f0c919d299389eb7832bcbb5fdcbf60277ab5dde00aa1b0e495e4810636c62950b327888a48c9f68342279918ca8271; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.7/krakend_3.0.7_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Wed, 16 Dec 2026 02:14:14 GMT
WORKDIR /etc/krakend
# Wed, 16 Dec 2026 02:14:14 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:14:14 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:14 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Wed, 16 Dec 2026 02:14:14 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1788a1d57b5ca6d807ca3df67c132a95893ecca752e21372314d7357653632c3`  
		Last Modified: Wed, 16 Dec 2026 02:14:21 GMT  
		Size: 415.9 KB (415945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ea3a05b61de8d98567367ee1ff3c7d7fe64c3bfdf2503910ddf3529fb80acee`  
		Last Modified: Wed, 16 Dec 2026 02:14:23 GMT  
		Size: 44.9 MB (44928318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf27a5346cc90ab801639a3327be046e3d7a6530ccfb66f5393ddacc4f471db0`  
		Last Modified: Wed, 16 Dec 2026 02:14:21 GMT  
		Size: 626.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:latest` - unknown; unknown

```console
$ docker pull krakend@sha256:d7d30121312fb36bb4ce5091cc0c6f5fcf915be62b6678afc51b06b23fb3f7f1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.1 KB (15127 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4dde85438ccb93e764eec86f1b1ad97ba7af61bf39e486dc8b5cccdae11ecd9b`

```dockerfile
```

-	Layers:
	-	`sha256:c133e6abb54abc86d8633f6eabc9e10e0bc540e7b04d6da6b4b60c2b4a808174`  
		Last Modified: Wed, 16 Dec 2026 02:14:21 GMT  
		Size: 15.1 KB (15127 bytes)  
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
