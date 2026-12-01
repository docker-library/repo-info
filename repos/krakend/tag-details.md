<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `krakend`

-	[`krakend:3`](#krakend3)
-	[`krakend:3.0`](#krakend30)
-	[`krakend:3.0.6`](#krakend306)
-	[`krakend:latest`](#krakendlatest)

## `krakend:3`

```console
$ docker pull krakend@sha256:b5a5509f456e63672a58e315ee6e5ed4e7f4bfa87f07eb8561ee9ee2be9c116b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `krakend:3` - linux; amd64

```console
$ docker pull krakend@sha256:1e498cffdfc2c27bf0908d31441526123646e6573e789c8a6686960381e4daae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.1 MB (49069229 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3b29035795e3e1b74ccadd01024357d770096c1cef2f33e072ab69386e37975`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 19:00:28 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Mon, 30 Nov 2026 19:00:28 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Mon, 30 Nov 2026 19:00:32 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=439d5f36f4e1667c6f4e9658251a25b13affd8a46a512b59f12952b789d4f2b4a2779e03a8123c56573245b02fe4bdb37909962cb2a3271f009ef2ad25df781d; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=207cdfb29d9aa638c05577f98ab2eebeb98b889473c352d1dc5b541d9d3e3b3740bd72cebc3edb581425185c0593b6e64a91e78973383c1bd3e1ad44d0aeb575; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.6/krakend_3.0.6_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.6/krakend_3.0.6_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Mon, 30 Nov 2026 19:00:32 GMT
WORKDIR /etc/krakend
# Mon, 30 Nov 2026 19:00:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 30 Nov 2026 19:00:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 30 Nov 2026 19:00:32 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Mon, 30 Nov 2026 19:00:32 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ceffcce1c5995bb68ba055515af9d2c270834498e1a33d26c89cb244bce96c45`  
		Last Modified: Mon, 30 Nov 2026 19:00:40 GMT  
		Size: 415.9 KB (415945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da32e3a4210d66b1e1f14758f2fd40faf2357a87f81002b23ab17e5bcada4f01`  
		Last Modified: Mon, 30 Nov 2026 19:00:41 GMT  
		Size: 44.8 MB (44800035 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c775015f81aabd9f55f9a0ea679fbaec38e27a50af145ad8f15931c6de82a30d`  
		Last Modified: Mon, 30 Nov 2026 19:00:40 GMT  
		Size: 628.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:3` - unknown; unknown

```console
$ docker pull krakend@sha256:bf28d1a25f9c8a27e63241190455c9099451e9e849c62f582fd07ef6921f7b28
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.1 KB (15127 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f9a7ae11504365f83b9b1e60b521972ed7a79de2437da42fbfb2e91ff33ce2b`

```dockerfile
```

-	Layers:
	-	`sha256:7c085a2988634ea0af4b6eb5a300926f793e6a892ffba5c29e14e39ead5db6a9`  
		Last Modified: Mon, 30 Nov 2026 19:00:40 GMT  
		Size: 15.1 KB (15127 bytes)  
		MIME: application/vnd.in-toto+json

### `krakend:3` - linux; arm64 variant v8

```console
$ docker pull krakend@sha256:a3aad41838f9355f9d9087754aa48d3c1f5ec077b519bab67a92582bb379b8be
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **45.8 MB (45841753 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07149b6705b8024d3831f8d5a39e241ac7d3679cc725e6e67c5488c62f262bd9`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 19:00:23 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Mon, 30 Nov 2026 19:00:23 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Mon, 30 Nov 2026 19:00:27 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=439d5f36f4e1667c6f4e9658251a25b13affd8a46a512b59f12952b789d4f2b4a2779e03a8123c56573245b02fe4bdb37909962cb2a3271f009ef2ad25df781d; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=207cdfb29d9aa638c05577f98ab2eebeb98b889473c352d1dc5b541d9d3e3b3740bd72cebc3edb581425185c0593b6e64a91e78973383c1bd3e1ad44d0aeb575; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.6/krakend_3.0.6_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.6/krakend_3.0.6_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Mon, 30 Nov 2026 19:00:27 GMT
WORKDIR /etc/krakend
# Mon, 30 Nov 2026 19:00:27 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 30 Nov 2026 19:00:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 30 Nov 2026 19:00:27 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Mon, 30 Nov 2026 19:00:27 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f88b51c55eca5e18d2d015e118a254cbe92a599849539fc4e0145b1992a619ef`  
		Last Modified: Mon, 30 Nov 2026 19:00:34 GMT  
		Size: 420.1 KB (420130 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:deeac6251a7bc2c01a2a080366481c7e89770789ade9232606657f6e9b07f84a`  
		Last Modified: Mon, 30 Nov 2026 19:00:35 GMT  
		Size: 41.2 MB (41230739 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0147b11156a78488fa823a51d4d683ece2665695fc29a5858614ab9ff3e1e6f9`  
		Last Modified: Mon, 30 Nov 2026 19:00:34 GMT  
		Size: 631.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:3` - unknown; unknown

```console
$ docker pull krakend@sha256:d74456535b16cd47b34d85714936a36d6f8c70fb9553def4d323f0774a85429d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.2 KB (15246 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ffb9525c66f1b7f99c1563aa5f2497c8be5bf47d54bf8d2deeffb9f72829239c`

```dockerfile
```

-	Layers:
	-	`sha256:70ad0e5289663aa8b492ebe183b5ad710befd93661fdb43c959c352b17cf1c84`  
		Last Modified: Mon, 30 Nov 2026 19:00:34 GMT  
		Size: 15.2 KB (15246 bytes)  
		MIME: application/vnd.in-toto+json

## `krakend:3.0`

```console
$ docker pull krakend@sha256:b5a5509f456e63672a58e315ee6e5ed4e7f4bfa87f07eb8561ee9ee2be9c116b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `krakend:3.0` - linux; amd64

```console
$ docker pull krakend@sha256:1e498cffdfc2c27bf0908d31441526123646e6573e789c8a6686960381e4daae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.1 MB (49069229 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3b29035795e3e1b74ccadd01024357d770096c1cef2f33e072ab69386e37975`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 19:00:28 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Mon, 30 Nov 2026 19:00:28 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Mon, 30 Nov 2026 19:00:32 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=439d5f36f4e1667c6f4e9658251a25b13affd8a46a512b59f12952b789d4f2b4a2779e03a8123c56573245b02fe4bdb37909962cb2a3271f009ef2ad25df781d; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=207cdfb29d9aa638c05577f98ab2eebeb98b889473c352d1dc5b541d9d3e3b3740bd72cebc3edb581425185c0593b6e64a91e78973383c1bd3e1ad44d0aeb575; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.6/krakend_3.0.6_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.6/krakend_3.0.6_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Mon, 30 Nov 2026 19:00:32 GMT
WORKDIR /etc/krakend
# Mon, 30 Nov 2026 19:00:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 30 Nov 2026 19:00:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 30 Nov 2026 19:00:32 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Mon, 30 Nov 2026 19:00:32 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ceffcce1c5995bb68ba055515af9d2c270834498e1a33d26c89cb244bce96c45`  
		Last Modified: Mon, 30 Nov 2026 19:00:40 GMT  
		Size: 415.9 KB (415945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da32e3a4210d66b1e1f14758f2fd40faf2357a87f81002b23ab17e5bcada4f01`  
		Last Modified: Mon, 30 Nov 2026 19:00:41 GMT  
		Size: 44.8 MB (44800035 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c775015f81aabd9f55f9a0ea679fbaec38e27a50af145ad8f15931c6de82a30d`  
		Last Modified: Mon, 30 Nov 2026 19:00:40 GMT  
		Size: 628.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:3.0` - unknown; unknown

```console
$ docker pull krakend@sha256:bf28d1a25f9c8a27e63241190455c9099451e9e849c62f582fd07ef6921f7b28
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.1 KB (15127 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f9a7ae11504365f83b9b1e60b521972ed7a79de2437da42fbfb2e91ff33ce2b`

```dockerfile
```

-	Layers:
	-	`sha256:7c085a2988634ea0af4b6eb5a300926f793e6a892ffba5c29e14e39ead5db6a9`  
		Last Modified: Mon, 30 Nov 2026 19:00:40 GMT  
		Size: 15.1 KB (15127 bytes)  
		MIME: application/vnd.in-toto+json

### `krakend:3.0` - linux; arm64 variant v8

```console
$ docker pull krakend@sha256:a3aad41838f9355f9d9087754aa48d3c1f5ec077b519bab67a92582bb379b8be
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **45.8 MB (45841753 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07149b6705b8024d3831f8d5a39e241ac7d3679cc725e6e67c5488c62f262bd9`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 19:00:23 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Mon, 30 Nov 2026 19:00:23 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Mon, 30 Nov 2026 19:00:27 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=439d5f36f4e1667c6f4e9658251a25b13affd8a46a512b59f12952b789d4f2b4a2779e03a8123c56573245b02fe4bdb37909962cb2a3271f009ef2ad25df781d; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=207cdfb29d9aa638c05577f98ab2eebeb98b889473c352d1dc5b541d9d3e3b3740bd72cebc3edb581425185c0593b6e64a91e78973383c1bd3e1ad44d0aeb575; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.6/krakend_3.0.6_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.6/krakend_3.0.6_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Mon, 30 Nov 2026 19:00:27 GMT
WORKDIR /etc/krakend
# Mon, 30 Nov 2026 19:00:27 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 30 Nov 2026 19:00:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 30 Nov 2026 19:00:27 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Mon, 30 Nov 2026 19:00:27 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f88b51c55eca5e18d2d015e118a254cbe92a599849539fc4e0145b1992a619ef`  
		Last Modified: Mon, 30 Nov 2026 19:00:34 GMT  
		Size: 420.1 KB (420130 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:deeac6251a7bc2c01a2a080366481c7e89770789ade9232606657f6e9b07f84a`  
		Last Modified: Mon, 30 Nov 2026 19:00:35 GMT  
		Size: 41.2 MB (41230739 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0147b11156a78488fa823a51d4d683ece2665695fc29a5858614ab9ff3e1e6f9`  
		Last Modified: Mon, 30 Nov 2026 19:00:34 GMT  
		Size: 631.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:3.0` - unknown; unknown

```console
$ docker pull krakend@sha256:d74456535b16cd47b34d85714936a36d6f8c70fb9553def4d323f0774a85429d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.2 KB (15246 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ffb9525c66f1b7f99c1563aa5f2497c8be5bf47d54bf8d2deeffb9f72829239c`

```dockerfile
```

-	Layers:
	-	`sha256:70ad0e5289663aa8b492ebe183b5ad710befd93661fdb43c959c352b17cf1c84`  
		Last Modified: Mon, 30 Nov 2026 19:00:34 GMT  
		Size: 15.2 KB (15246 bytes)  
		MIME: application/vnd.in-toto+json

## `krakend:3.0.6`

```console
$ docker pull krakend@sha256:b5a5509f456e63672a58e315ee6e5ed4e7f4bfa87f07eb8561ee9ee2be9c116b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `krakend:3.0.6` - linux; amd64

```console
$ docker pull krakend@sha256:1e498cffdfc2c27bf0908d31441526123646e6573e789c8a6686960381e4daae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.1 MB (49069229 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3b29035795e3e1b74ccadd01024357d770096c1cef2f33e072ab69386e37975`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 19:00:28 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Mon, 30 Nov 2026 19:00:28 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Mon, 30 Nov 2026 19:00:32 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=439d5f36f4e1667c6f4e9658251a25b13affd8a46a512b59f12952b789d4f2b4a2779e03a8123c56573245b02fe4bdb37909962cb2a3271f009ef2ad25df781d; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=207cdfb29d9aa638c05577f98ab2eebeb98b889473c352d1dc5b541d9d3e3b3740bd72cebc3edb581425185c0593b6e64a91e78973383c1bd3e1ad44d0aeb575; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.6/krakend_3.0.6_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.6/krakend_3.0.6_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Mon, 30 Nov 2026 19:00:32 GMT
WORKDIR /etc/krakend
# Mon, 30 Nov 2026 19:00:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 30 Nov 2026 19:00:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 30 Nov 2026 19:00:32 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Mon, 30 Nov 2026 19:00:32 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ceffcce1c5995bb68ba055515af9d2c270834498e1a33d26c89cb244bce96c45`  
		Last Modified: Mon, 30 Nov 2026 19:00:40 GMT  
		Size: 415.9 KB (415945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da32e3a4210d66b1e1f14758f2fd40faf2357a87f81002b23ab17e5bcada4f01`  
		Last Modified: Mon, 30 Nov 2026 19:00:41 GMT  
		Size: 44.8 MB (44800035 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c775015f81aabd9f55f9a0ea679fbaec38e27a50af145ad8f15931c6de82a30d`  
		Last Modified: Mon, 30 Nov 2026 19:00:40 GMT  
		Size: 628.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:3.0.6` - unknown; unknown

```console
$ docker pull krakend@sha256:bf28d1a25f9c8a27e63241190455c9099451e9e849c62f582fd07ef6921f7b28
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.1 KB (15127 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f9a7ae11504365f83b9b1e60b521972ed7a79de2437da42fbfb2e91ff33ce2b`

```dockerfile
```

-	Layers:
	-	`sha256:7c085a2988634ea0af4b6eb5a300926f793e6a892ffba5c29e14e39ead5db6a9`  
		Last Modified: Mon, 30 Nov 2026 19:00:40 GMT  
		Size: 15.1 KB (15127 bytes)  
		MIME: application/vnd.in-toto+json

### `krakend:3.0.6` - linux; arm64 variant v8

```console
$ docker pull krakend@sha256:a3aad41838f9355f9d9087754aa48d3c1f5ec077b519bab67a92582bb379b8be
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **45.8 MB (45841753 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07149b6705b8024d3831f8d5a39e241ac7d3679cc725e6e67c5488c62f262bd9`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 19:00:23 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Mon, 30 Nov 2026 19:00:23 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Mon, 30 Nov 2026 19:00:27 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=439d5f36f4e1667c6f4e9658251a25b13affd8a46a512b59f12952b789d4f2b4a2779e03a8123c56573245b02fe4bdb37909962cb2a3271f009ef2ad25df781d; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=207cdfb29d9aa638c05577f98ab2eebeb98b889473c352d1dc5b541d9d3e3b3740bd72cebc3edb581425185c0593b6e64a91e78973383c1bd3e1ad44d0aeb575; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.6/krakend_3.0.6_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.6/krakend_3.0.6_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Mon, 30 Nov 2026 19:00:27 GMT
WORKDIR /etc/krakend
# Mon, 30 Nov 2026 19:00:27 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 30 Nov 2026 19:00:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 30 Nov 2026 19:00:27 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Mon, 30 Nov 2026 19:00:27 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f88b51c55eca5e18d2d015e118a254cbe92a599849539fc4e0145b1992a619ef`  
		Last Modified: Mon, 30 Nov 2026 19:00:34 GMT  
		Size: 420.1 KB (420130 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:deeac6251a7bc2c01a2a080366481c7e89770789ade9232606657f6e9b07f84a`  
		Last Modified: Mon, 30 Nov 2026 19:00:35 GMT  
		Size: 41.2 MB (41230739 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0147b11156a78488fa823a51d4d683ece2665695fc29a5858614ab9ff3e1e6f9`  
		Last Modified: Mon, 30 Nov 2026 19:00:34 GMT  
		Size: 631.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:3.0.6` - unknown; unknown

```console
$ docker pull krakend@sha256:d74456535b16cd47b34d85714936a36d6f8c70fb9553def4d323f0774a85429d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.2 KB (15246 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ffb9525c66f1b7f99c1563aa5f2497c8be5bf47d54bf8d2deeffb9f72829239c`

```dockerfile
```

-	Layers:
	-	`sha256:70ad0e5289663aa8b492ebe183b5ad710befd93661fdb43c959c352b17cf1c84`  
		Last Modified: Mon, 30 Nov 2026 19:00:34 GMT  
		Size: 15.2 KB (15246 bytes)  
		MIME: application/vnd.in-toto+json

## `krakend:latest`

```console
$ docker pull krakend@sha256:b5a5509f456e63672a58e315ee6e5ed4e7f4bfa87f07eb8561ee9ee2be9c116b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `krakend:latest` - linux; amd64

```console
$ docker pull krakend@sha256:1e498cffdfc2c27bf0908d31441526123646e6573e789c8a6686960381e4daae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.1 MB (49069229 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3b29035795e3e1b74ccadd01024357d770096c1cef2f33e072ab69386e37975`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 19:00:28 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Mon, 30 Nov 2026 19:00:28 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Mon, 30 Nov 2026 19:00:32 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=439d5f36f4e1667c6f4e9658251a25b13affd8a46a512b59f12952b789d4f2b4a2779e03a8123c56573245b02fe4bdb37909962cb2a3271f009ef2ad25df781d; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=207cdfb29d9aa638c05577f98ab2eebeb98b889473c352d1dc5b541d9d3e3b3740bd72cebc3edb581425185c0593b6e64a91e78973383c1bd3e1ad44d0aeb575; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.6/krakend_3.0.6_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.6/krakend_3.0.6_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Mon, 30 Nov 2026 19:00:32 GMT
WORKDIR /etc/krakend
# Mon, 30 Nov 2026 19:00:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 30 Nov 2026 19:00:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 30 Nov 2026 19:00:32 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Mon, 30 Nov 2026 19:00:32 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ceffcce1c5995bb68ba055515af9d2c270834498e1a33d26c89cb244bce96c45`  
		Last Modified: Mon, 30 Nov 2026 19:00:40 GMT  
		Size: 415.9 KB (415945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da32e3a4210d66b1e1f14758f2fd40faf2357a87f81002b23ab17e5bcada4f01`  
		Last Modified: Mon, 30 Nov 2026 19:00:41 GMT  
		Size: 44.8 MB (44800035 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c775015f81aabd9f55f9a0ea679fbaec38e27a50af145ad8f15931c6de82a30d`  
		Last Modified: Mon, 30 Nov 2026 19:00:40 GMT  
		Size: 628.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:latest` - unknown; unknown

```console
$ docker pull krakend@sha256:bf28d1a25f9c8a27e63241190455c9099451e9e849c62f582fd07ef6921f7b28
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.1 KB (15127 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f9a7ae11504365f83b9b1e60b521972ed7a79de2437da42fbfb2e91ff33ce2b`

```dockerfile
```

-	Layers:
	-	`sha256:7c085a2988634ea0af4b6eb5a300926f793e6a892ffba5c29e14e39ead5db6a9`  
		Last Modified: Mon, 30 Nov 2026 19:00:40 GMT  
		Size: 15.1 KB (15127 bytes)  
		MIME: application/vnd.in-toto+json

### `krakend:latest` - linux; arm64 variant v8

```console
$ docker pull krakend@sha256:a3aad41838f9355f9d9087754aa48d3c1f5ec077b519bab67a92582bb379b8be
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **45.8 MB (45841753 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07149b6705b8024d3831f8d5a39e241ac7d3679cc725e6e67c5488c62f262bd9`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["krakend","run","-c","krakend.json"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 19:00:23 GMT
LABEL org.opencontainers.image.authors=community@krakend.io
# Mon, 30 Nov 2026 19:00:23 GMT
RUN set -eux; 	apk add --no-cache --virtual .run-deps ca-certificates su-exec tzdata; 	adduser -u 1000 -S -D -H krakend; # buildkit
# Mon, 30 Nov 2026 19:00:27 GMT
RUN set -eux;     apk add --no-cache --virtual .build-deps gnupg;     arch="$(apk --print-arch)"; 	case "$arch" in 		'x86_64') 			export GOARCH='amd64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=439d5f36f4e1667c6f4e9658251a25b13affd8a46a512b59f12952b789d4f2b4a2779e03a8123c56573245b02fe4bdb37909962cb2a3271f009ef2ad25df781d; 			;; 		'aarch64') 			export GOARCH='arm64' GOOS='linux'; 			export KRAKEND_DOWNLOAD_SHA512=207cdfb29d9aa638c05577f98ab2eebeb98b889473c352d1dc5b541d9d3e3b3740bd72cebc3edb581425185c0593b6e64a91e78973383c1bd3e1ad44d0aeb575; 			;; 		*) echo >&2 "error: unsupported architecture '$TARGETARCH' (likely packaging update needed)"; exit 1 ;; 	esac;     wget -O krakend.tar.gz "https://github.com/krakend/krakend-ce/releases/download/v3.0.6/krakend_3.0.6_${GOARCH}_alpine.tar.gz";     wget -O krakend.tar.gz.asc "https://github.com/krakend/krakend-ce/releases/download/v3.0.6/krakend_3.0.6_${GOARCH}_alpine.tar.gz.asc";     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 5B270F2E01E375FD9D5635E25DE6FD698AD6FDD2;     gpg --batch --verify krakend.tar.gz.asc krakend.tar.gz;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     echo "$KRAKEND_DOWNLOAD_SHA512 *krakend.tar.gz" | sha512sum -c;     tar -xzf krakend.tar.gz -C / --strip-components 1;     rm -f krakend.tar.gz krakend.tar.gz.asc;     apk del --no-network .build-deps;     echo '{ "version": 4 }' > /etc/krakend/krakend.json # buildkit
# Mon, 30 Nov 2026 19:00:27 GMT
WORKDIR /etc/krakend
# Mon, 30 Nov 2026 19:00:27 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 30 Nov 2026 19:00:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 30 Nov 2026 19:00:27 GMT
EXPOSE map[8080/tcp:{} 8090/tcp:{}]
# Mon, 30 Nov 2026 19:00:27 GMT
CMD ["krakend" "run" "-c" "krakend.json"]
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f88b51c55eca5e18d2d015e118a254cbe92a599849539fc4e0145b1992a619ef`  
		Last Modified: Mon, 30 Nov 2026 19:00:34 GMT  
		Size: 420.1 KB (420130 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:deeac6251a7bc2c01a2a080366481c7e89770789ade9232606657f6e9b07f84a`  
		Last Modified: Mon, 30 Nov 2026 19:00:35 GMT  
		Size: 41.2 MB (41230739 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0147b11156a78488fa823a51d4d683ece2665695fc29a5858614ab9ff3e1e6f9`  
		Last Modified: Mon, 30 Nov 2026 19:00:34 GMT  
		Size: 631.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `krakend:latest` - unknown; unknown

```console
$ docker pull krakend@sha256:d74456535b16cd47b34d85714936a36d6f8c70fb9553def4d323f0774a85429d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.2 KB (15246 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ffb9525c66f1b7f99c1563aa5f2497c8be5bf47d54bf8d2deeffb9f72829239c`

```dockerfile
```

-	Layers:
	-	`sha256:70ad0e5289663aa8b492ebe183b5ad710befd93661fdb43c959c352b17cf1c84`  
		Last Modified: Mon, 30 Nov 2026 19:00:34 GMT  
		Size: 15.2 KB (15246 bytes)  
		MIME: application/vnd.in-toto+json
