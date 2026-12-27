<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `krakend`

-	[`krakend:3`](#krakend3)
-	[`krakend:3.0`](#krakend30)
-	[`krakend:3.0.8`](#krakend308)
-	[`krakend:latest`](#krakendlatest)

## `krakend:3`

```console
$ docker pull krakend@sha256:4ee1bd58ebf7aff63032269e606df9cd098a9312bf793046a888301b16ed5af4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `krakend:3` - linux; amd64

```console
$ docker pull krakend@sha256:4e3dab75d061324305b9fd431275d99ff449398cc34c63a72d9cb6f560ed6f5e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.3 MB (49266802 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cea3b7ac058218271363b23c912f5df531ef24c12e434be72bd0fe95432d4b43`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Sat, 26 Dec 2026 22:49:29 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Sat, 26 Dec 2026 22:49:29 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Sat, 26 Dec 2026 22:49:34 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=d2585b4f087037613f5786b2a852711cff515ab8f85aae011b54c447e57a69aa77b6ce0c5a77823bce5acf3905b1f5c2582342009f6d56bb5343710fd047f60f; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=0858e79a083fa532ee482bfe1cc81bfc64259b218c3340d1a617ff45c7ead10c58e75cae28fee04e81af60c65c8348c62e9c4f8d7ea907c227c36c43d561d937; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.8/krakend_3.0.8_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.8/krakend_3.0.8_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Sat, 26 Dec 2026 22:49:34 GMT
WORKDIR /etc/krakend
# Sat, 26 Dec 2026 22:49:34 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 22:49:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 26 Dec 2026 22:49:34 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Sat, 26 Dec 2026 22:49:34 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9e694e3b7ce18ee6c6fb7c3fb457e5e8ceee57895a94dd5edf11cd3278f8cd1`  
		Last Modified: Sat, 26 Dec 2026 22:49:41 GMT  
		Size: 416.0 KB (415954 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66cbb9dec3edf89a1e4660b833fd370e0bd193e134c093bf390404c49719b1ef`  
		Last Modified: Sat, 26 Dec 2026 22:49:42 GMT  
		Size: 45.0 MB (44976373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78d088f1f8b9b295fc3e3ffd9a29b6fc9d21dfb5214a8030772cdab920c92359`  
		Last Modified: Sat, 26 Dec 2026 22:49:41 GMT  
		Size: 626.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:3` - unknown; unknown

```console
$ docker pull krakend@sha256:4d6156770680f70df790c1c0edee06c244502b52c9495ea2ae6312a7df33ebe8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.1 KB (15126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7193a2774b7de2d7bd28ef82727efd9a4204e9b536feda4f1c7319574c3ca6c2`

```dockerfile
```

-	Layers:
	-	`sha256:c9f40c4c2c65d1e1c196c36670fa942adcf58f3ac7c83ce7fe709cd614d827e3`  
		Last Modified: Sat, 26 Dec 2026 22:49:41 GMT  
		Size: 15.1 KB (15126 bytes)  
		MIME: application/vnd.in-toto+json

### `krakend:3` - linux; arm64 variant v8

```console
$ docker pull krakend@sha256:eff2c2f48e4fa423cb02a8d5b4d1d9d217493cd2193e57c4bc50dd2d83f901b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.0 MB (45997663 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e6841696a038ddb6b1e80a80b1d126e0bb9a33dccccb7781853225d2f527678d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Sat, 26 Dec 2026 22:49:46 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Sat, 26 Dec 2026 22:49:46 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Sat, 26 Dec 2026 22:49:51 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=d2585b4f087037613f5786b2a852711cff515ab8f85aae011b54c447e57a69aa77b6ce0c5a77823bce5acf3905b1f5c2582342009f6d56bb5343710fd047f60f; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=0858e79a083fa532ee482bfe1cc81bfc64259b218c3340d1a617ff45c7ead10c58e75cae28fee04e81af60c65c8348c62e9c4f8d7ea907c227c36c43d561d937; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.8/krakend_3.0.8_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.8/krakend_3.0.8_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Sat, 26 Dec 2026 22:49:51 GMT
WORKDIR /etc/krakend
# Sat, 26 Dec 2026 22:49:51 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 22:49:51 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 26 Dec 2026 22:49:51 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Sat, 26 Dec 2026 22:49:51 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3603de637482e8a137c51c1d70061c84bbd544e4a01981eb4531dc34db00938`  
		Last Modified: Sat, 26 Dec 2026 22:49:57 GMT  
		Size: 420.1 KB (420119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:455a4b7114399e7d657a538691d7a925f8b4e26e9a22eb75e679c53250a9d109`  
		Last Modified: Sat, 26 Dec 2026 22:49:59 GMT  
		Size: 41.4 MB (41367674 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d27e99ddc49ef8ca671edca8a66f80b7a62e0550ce293aa965e6e72ec04ddbf`  
		Last Modified: Sat, 26 Dec 2026 22:49:57 GMT  
		Size: 626.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:3` - unknown; unknown

```console
$ docker pull krakend@sha256:208020d9d0ad38af5b4ae3247d0e58127ac94c51ee4df6be1c60a53c87e02dd2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.2 KB (15245 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e045803b35a0ac2cd69400f7df0edcb018fdd1072458cc110ee1c53b4e5f584`

```dockerfile
```

-	Layers:
	-	`sha256:f1b28240d7ab85647a2c4940796d901f5f293ba92b7bd4a96d2565f281df5ef4`  
		Last Modified: Sat, 26 Dec 2026 22:49:57 GMT  
		Size: 15.2 KB (15245 bytes)  
		MIME: application/vnd.in-toto+json

## `krakend:3.0`

```console
$ docker pull krakend@sha256:4ee1bd58ebf7aff63032269e606df9cd098a9312bf793046a888301b16ed5af4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `krakend:3.0` - linux; amd64

```console
$ docker pull krakend@sha256:4e3dab75d061324305b9fd431275d99ff449398cc34c63a72d9cb6f560ed6f5e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.3 MB (49266802 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cea3b7ac058218271363b23c912f5df531ef24c12e434be72bd0fe95432d4b43`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Sat, 26 Dec 2026 22:49:29 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Sat, 26 Dec 2026 22:49:29 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Sat, 26 Dec 2026 22:49:34 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=d2585b4f087037613f5786b2a852711cff515ab8f85aae011b54c447e57a69aa77b6ce0c5a77823bce5acf3905b1f5c2582342009f6d56bb5343710fd047f60f; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=0858e79a083fa532ee482bfe1cc81bfc64259b218c3340d1a617ff45c7ead10c58e75cae28fee04e81af60c65c8348c62e9c4f8d7ea907c227c36c43d561d937; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.8/krakend_3.0.8_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.8/krakend_3.0.8_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Sat, 26 Dec 2026 22:49:34 GMT
WORKDIR /etc/krakend
# Sat, 26 Dec 2026 22:49:34 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 22:49:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 26 Dec 2026 22:49:34 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Sat, 26 Dec 2026 22:49:34 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9e694e3b7ce18ee6c6fb7c3fb457e5e8ceee57895a94dd5edf11cd3278f8cd1`  
		Last Modified: Sat, 26 Dec 2026 22:49:41 GMT  
		Size: 416.0 KB (415954 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66cbb9dec3edf89a1e4660b833fd370e0bd193e134c093bf390404c49719b1ef`  
		Last Modified: Sat, 26 Dec 2026 22:49:42 GMT  
		Size: 45.0 MB (44976373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78d088f1f8b9b295fc3e3ffd9a29b6fc9d21dfb5214a8030772cdab920c92359`  
		Last Modified: Sat, 26 Dec 2026 22:49:41 GMT  
		Size: 626.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:3.0` - unknown; unknown

```console
$ docker pull krakend@sha256:4d6156770680f70df790c1c0edee06c244502b52c9495ea2ae6312a7df33ebe8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.1 KB (15126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7193a2774b7de2d7bd28ef82727efd9a4204e9b536feda4f1c7319574c3ca6c2`

```dockerfile
```

-	Layers:
	-	`sha256:c9f40c4c2c65d1e1c196c36670fa942adcf58f3ac7c83ce7fe709cd614d827e3`  
		Last Modified: Sat, 26 Dec 2026 22:49:41 GMT  
		Size: 15.1 KB (15126 bytes)  
		MIME: application/vnd.in-toto+json

### `krakend:3.0` - linux; arm64 variant v8

```console
$ docker pull krakend@sha256:eff2c2f48e4fa423cb02a8d5b4d1d9d217493cd2193e57c4bc50dd2d83f901b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.0 MB (45997663 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e6841696a038ddb6b1e80a80b1d126e0bb9a33dccccb7781853225d2f527678d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Sat, 26 Dec 2026 22:49:46 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Sat, 26 Dec 2026 22:49:46 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Sat, 26 Dec 2026 22:49:51 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=d2585b4f087037613f5786b2a852711cff515ab8f85aae011b54c447e57a69aa77b6ce0c5a77823bce5acf3905b1f5c2582342009f6d56bb5343710fd047f60f; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=0858e79a083fa532ee482bfe1cc81bfc64259b218c3340d1a617ff45c7ead10c58e75cae28fee04e81af60c65c8348c62e9c4f8d7ea907c227c36c43d561d937; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.8/krakend_3.0.8_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.8/krakend_3.0.8_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Sat, 26 Dec 2026 22:49:51 GMT
WORKDIR /etc/krakend
# Sat, 26 Dec 2026 22:49:51 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 22:49:51 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 26 Dec 2026 22:49:51 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Sat, 26 Dec 2026 22:49:51 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3603de637482e8a137c51c1d70061c84bbd544e4a01981eb4531dc34db00938`  
		Last Modified: Sat, 26 Dec 2026 22:49:57 GMT  
		Size: 420.1 KB (420119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:455a4b7114399e7d657a538691d7a925f8b4e26e9a22eb75e679c53250a9d109`  
		Last Modified: Sat, 26 Dec 2026 22:49:59 GMT  
		Size: 41.4 MB (41367674 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d27e99ddc49ef8ca671edca8a66f80b7a62e0550ce293aa965e6e72ec04ddbf`  
		Last Modified: Sat, 26 Dec 2026 22:49:57 GMT  
		Size: 626.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:3.0` - unknown; unknown

```console
$ docker pull krakend@sha256:208020d9d0ad38af5b4ae3247d0e58127ac94c51ee4df6be1c60a53c87e02dd2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.2 KB (15245 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e045803b35a0ac2cd69400f7df0edcb018fdd1072458cc110ee1c53b4e5f584`

```dockerfile
```

-	Layers:
	-	`sha256:f1b28240d7ab85647a2c4940796d901f5f293ba92b7bd4a96d2565f281df5ef4`  
		Last Modified: Sat, 26 Dec 2026 22:49:57 GMT  
		Size: 15.2 KB (15245 bytes)  
		MIME: application/vnd.in-toto+json

## `krakend:3.0.8`

```console
$ docker pull krakend@sha256:4ee1bd58ebf7aff63032269e606df9cd098a9312bf793046a888301b16ed5af4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `krakend:3.0.8` - linux; amd64

```console
$ docker pull krakend@sha256:4e3dab75d061324305b9fd431275d99ff449398cc34c63a72d9cb6f560ed6f5e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.3 MB (49266802 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cea3b7ac058218271363b23c912f5df531ef24c12e434be72bd0fe95432d4b43`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Sat, 26 Dec 2026 22:49:29 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Sat, 26 Dec 2026 22:49:29 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Sat, 26 Dec 2026 22:49:34 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=d2585b4f087037613f5786b2a852711cff515ab8f85aae011b54c447e57a69aa77b6ce0c5a77823bce5acf3905b1f5c2582342009f6d56bb5343710fd047f60f; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=0858e79a083fa532ee482bfe1cc81bfc64259b218c3340d1a617ff45c7ead10c58e75cae28fee04e81af60c65c8348c62e9c4f8d7ea907c227c36c43d561d937; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.8/krakend_3.0.8_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.8/krakend_3.0.8_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Sat, 26 Dec 2026 22:49:34 GMT
WORKDIR /etc/krakend
# Sat, 26 Dec 2026 22:49:34 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 22:49:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 26 Dec 2026 22:49:34 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Sat, 26 Dec 2026 22:49:34 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9e694e3b7ce18ee6c6fb7c3fb457e5e8ceee57895a94dd5edf11cd3278f8cd1`  
		Last Modified: Sat, 26 Dec 2026 22:49:41 GMT  
		Size: 416.0 KB (415954 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66cbb9dec3edf89a1e4660b833fd370e0bd193e134c093bf390404c49719b1ef`  
		Last Modified: Sat, 26 Dec 2026 22:49:42 GMT  
		Size: 45.0 MB (44976373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78d088f1f8b9b295fc3e3ffd9a29b6fc9d21dfb5214a8030772cdab920c92359`  
		Last Modified: Sat, 26 Dec 2026 22:49:41 GMT  
		Size: 626.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:3.0.8` - unknown; unknown

```console
$ docker pull krakend@sha256:4d6156770680f70df790c1c0edee06c244502b52c9495ea2ae6312a7df33ebe8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.1 KB (15126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7193a2774b7de2d7bd28ef82727efd9a4204e9b536feda4f1c7319574c3ca6c2`

```dockerfile
```

-	Layers:
	-	`sha256:c9f40c4c2c65d1e1c196c36670fa942adcf58f3ac7c83ce7fe709cd614d827e3`  
		Last Modified: Sat, 26 Dec 2026 22:49:41 GMT  
		Size: 15.1 KB (15126 bytes)  
		MIME: application/vnd.in-toto+json

### `krakend:3.0.8` - linux; arm64 variant v8

```console
$ docker pull krakend@sha256:eff2c2f48e4fa423cb02a8d5b4d1d9d217493cd2193e57c4bc50dd2d83f901b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.0 MB (45997663 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e6841696a038ddb6b1e80a80b1d126e0bb9a33dccccb7781853225d2f527678d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Sat, 26 Dec 2026 22:49:46 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Sat, 26 Dec 2026 22:49:46 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Sat, 26 Dec 2026 22:49:51 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=d2585b4f087037613f5786b2a852711cff515ab8f85aae011b54c447e57a69aa77b6ce0c5a77823bce5acf3905b1f5c2582342009f6d56bb5343710fd047f60f; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=0858e79a083fa532ee482bfe1cc81bfc64259b218c3340d1a617ff45c7ead10c58e75cae28fee04e81af60c65c8348c62e9c4f8d7ea907c227c36c43d561d937; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.8/krakend_3.0.8_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.8/krakend_3.0.8_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Sat, 26 Dec 2026 22:49:51 GMT
WORKDIR /etc/krakend
# Sat, 26 Dec 2026 22:49:51 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 22:49:51 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 26 Dec 2026 22:49:51 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Sat, 26 Dec 2026 22:49:51 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3603de637482e8a137c51c1d70061c84bbd544e4a01981eb4531dc34db00938`  
		Last Modified: Sat, 26 Dec 2026 22:49:57 GMT  
		Size: 420.1 KB (420119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:455a4b7114399e7d657a538691d7a925f8b4e26e9a22eb75e679c53250a9d109`  
		Last Modified: Sat, 26 Dec 2026 22:49:59 GMT  
		Size: 41.4 MB (41367674 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d27e99ddc49ef8ca671edca8a66f80b7a62e0550ce293aa965e6e72ec04ddbf`  
		Last Modified: Sat, 26 Dec 2026 22:49:57 GMT  
		Size: 626.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:3.0.8` - unknown; unknown

```console
$ docker pull krakend@sha256:208020d9d0ad38af5b4ae3247d0e58127ac94c51ee4df6be1c60a53c87e02dd2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.2 KB (15245 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e045803b35a0ac2cd69400f7df0edcb018fdd1072458cc110ee1c53b4e5f584`

```dockerfile
```

-	Layers:
	-	`sha256:f1b28240d7ab85647a2c4940796d901f5f293ba92b7bd4a96d2565f281df5ef4`  
		Last Modified: Sat, 26 Dec 2026 22:49:57 GMT  
		Size: 15.2 KB (15245 bytes)  
		MIME: application/vnd.in-toto+json

## `krakend:latest`

```console
$ docker pull krakend@sha256:4ee1bd58ebf7aff63032269e606df9cd098a9312bf793046a888301b16ed5af4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `krakend:latest` - linux; amd64

```console
$ docker pull krakend@sha256:4e3dab75d061324305b9fd431275d99ff449398cc34c63a72d9cb6f560ed6f5e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.3 MB (49266802 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cea3b7ac058218271363b23c912f5df531ef24c12e434be72bd0fe95432d4b43`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Sat, 26 Dec 2026 22:49:29 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Sat, 26 Dec 2026 22:49:29 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Sat, 26 Dec 2026 22:49:34 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=d2585b4f087037613f5786b2a852711cff515ab8f85aae011b54c447e57a69aa77b6ce0c5a77823bce5acf3905b1f5c2582342009f6d56bb5343710fd047f60f; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=0858e79a083fa532ee482bfe1cc81bfc64259b218c3340d1a617ff45c7ead10c58e75cae28fee04e81af60c65c8348c62e9c4f8d7ea907c227c36c43d561d937; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.8/krakend_3.0.8_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.8/krakend_3.0.8_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Sat, 26 Dec 2026 22:49:34 GMT
WORKDIR /etc/krakend
# Sat, 26 Dec 2026 22:49:34 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 22:49:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 26 Dec 2026 22:49:34 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Sat, 26 Dec 2026 22:49:34 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9e694e3b7ce18ee6c6fb7c3fb457e5e8ceee57895a94dd5edf11cd3278f8cd1`  
		Last Modified: Sat, 26 Dec 2026 22:49:41 GMT  
		Size: 416.0 KB (415954 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66cbb9dec3edf89a1e4660b833fd370e0bd193e134c093bf390404c49719b1ef`  
		Last Modified: Sat, 26 Dec 2026 22:49:42 GMT  
		Size: 45.0 MB (44976373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78d088f1f8b9b295fc3e3ffd9a29b6fc9d21dfb5214a8030772cdab920c92359`  
		Last Modified: Sat, 26 Dec 2026 22:49:41 GMT  
		Size: 626.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:latest` - unknown; unknown

```console
$ docker pull krakend@sha256:4d6156770680f70df790c1c0edee06c244502b52c9495ea2ae6312a7df33ebe8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.1 KB (15126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7193a2774b7de2d7bd28ef82727efd9a4204e9b536feda4f1c7319574c3ca6c2`

```dockerfile
```

-	Layers:
	-	`sha256:c9f40c4c2c65d1e1c196c36670fa942adcf58f3ac7c83ce7fe709cd614d827e3`  
		Last Modified: Sat, 26 Dec 2026 22:49:41 GMT  
		Size: 15.1 KB (15126 bytes)  
		MIME: application/vnd.in-toto+json

### `krakend:latest` - linux; arm64 variant v8

```console
$ docker pull krakend@sha256:eff2c2f48e4fa423cb02a8d5b4d1d9d217493cd2193e57c4bc50dd2d83f901b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.0 MB (45997663 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e6841696a038ddb6b1e80a80b1d126e0bb9a33dccccb7781853225d2f527678d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Sat, 26 Dec 2026 22:49:46 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Sat, 26 Dec 2026 22:49:46 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Sat, 26 Dec 2026 22:49:51 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=d2585b4f087037613f5786b2a852711cff515ab8f85aae011b54c447e57a69aa77b6ce0c5a77823bce5acf3905b1f5c2582342009f6d56bb5343710fd047f60f; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=0858e79a083fa532ee482bfe1cc81bfc64259b218c3340d1a617ff45c7ead10c58e75cae28fee04e81af60c65c8348c62e9c4f8d7ea907c227c36c43d561d937; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.8/krakend_3.0.8_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.8/krakend_3.0.8_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Sat, 26 Dec 2026 22:49:51 GMT
WORKDIR /etc/krakend
# Sat, 26 Dec 2026 22:49:51 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 22:49:51 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 26 Dec 2026 22:49:51 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Sat, 26 Dec 2026 22:49:51 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3603de637482e8a137c51c1d70061c84bbd544e4a01981eb4531dc34db00938`  
		Last Modified: Sat, 26 Dec 2026 22:49:57 GMT  
		Size: 420.1 KB (420119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:455a4b7114399e7d657a538691d7a925f8b4e26e9a22eb75e679c53250a9d109`  
		Last Modified: Sat, 26 Dec 2026 22:49:59 GMT  
		Size: 41.4 MB (41367674 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d27e99ddc49ef8ca671edca8a66f80b7a62e0550ce293aa965e6e72ec04ddbf`  
		Last Modified: Sat, 26 Dec 2026 22:49:57 GMT  
		Size: 626.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:latest` - unknown; unknown

```console
$ docker pull krakend@sha256:208020d9d0ad38af5b4ae3247d0e58127ac94c51ee4df6be1c60a53c87e02dd2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.2 KB (15245 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e045803b35a0ac2cd69400f7df0edcb018fdd1072458cc110ee1c53b4e5f584`

```dockerfile
```

-	Layers:
	-	`sha256:f1b28240d7ab85647a2c4940796d901f5f293ba92b7bd4a96d2565f281df5ef4`  
		Last Modified: Sat, 26 Dec 2026 22:49:57 GMT  
		Size: 15.2 KB (15245 bytes)  
		MIME: application/vnd.in-toto+json
