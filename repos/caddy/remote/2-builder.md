## `caddy:2-builder`

```console
$ docker pull caddy@sha256:debf8261e1329521375b2b780e854f0fd0f34d47d866df1cd31647f21b139257
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown
	-	windows version 10.0.26100.34029; amd64
	-	windows version 10.0.20348.6016; amd64

### `caddy:2-builder` - linux; amd64

```console
$ docker pull caddy@sha256:69a8293c8033dcb916b134efb57d0092ebc9f6aa1535d2dda8bda4e1f3eef003
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **84.0 MB (84028341 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:757e8489d345aed8f0f594de41ebe737bac487fff9faf5b3c5b3d7f018e71722`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:11:29 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:11:37 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:11:37 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:11:37 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:11:37 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:11:37 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:11:39 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:11:39 GMT
WORKDIR /go
# Tue, 08 Dec 2026 18:22:15 GMT
RUN apk add --no-cache 	ca-certificates 	curl 	git 	libcap # buildkit
# Tue, 08 Dec 2026 18:22:16 GMT
ENV XCADDY_VERSION=v0.4.7
# Tue, 08 Dec 2026 18:22:16 GMT
ENV CADDY_VERSION=v2.11.9
# Tue, 08 Dec 2026 18:22:16 GMT
ENV XCADDY_SKIP_CLEANUP=1
# Tue, 08 Dec 2026 18:22:16 GMT
ENV XCADDY_SETCAP=1
# Tue, 08 Dec 2026 18:22:16 GMT
RUN set -eux; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  binArch='amd64'; checksum='99fd895a7b7799b18c43ea0915777d8701aaab2a010035b23495c28b4ae429edccd70adb9a01106180f8d9333d9b5df41e74f9702ce0e1cffcf8840698a9ab93' ;; 		armhf)   binArch='armv6'; checksum='3192d057f144a226423d80444b4358006046d91ef47966880ed8f73cea2606d84bda99ea76bc340a9868f970ee7234f3fb423fb18cefa572423266baf3ef9f37' ;; 		armv7)   binArch='armv7'; checksum='adffd88ebe54574e42e652de5bc32c64e38bf002fc95216b1f29cb9ea9d3e46c7b8f78a3ea1c723f6918d124a788c3ebb21d36cb5b98cce79bf315a9019ec209' ;; 		aarch64) binArch='arm64'; checksum='b4d52ad6db4184fa5366ef225d24b8340a47fc1924d250b329d3b95f416a0b14e16d72cf71f04f57046e8a26bad2b697ac14c833fc5f5607b9e1c838b9898520' ;; 		ppc64el|ppc64le) binArch='ppc64le'; checksum='13e2f9271866246bca51a5584a3dc489d7950f0d1fecb6d48a557aba144430273f2cb63ea924e5d63a734a725eaa2c70da892637ea67f2fe26e1eef06e934767' ;; 		riscv64) binArch='riscv64'; checksum='7eda807310da91db126a078cc04a5e174ed42105fc032a162794a6fb1ce03464c5bdbe1d4f62189453e73c0ed8f3a36bc146fec63dc882775ddc50f0fea412f0' ;; 		s390x)   binArch='s390x'; checksum='1fbd02d9ffec6e244bf20668658d62fe6fc90ed77cffc3b84e70a927f6fd0d1e1b225e8c8e14faa280956b1517a333f7b7a32fad580c7ce507a1d357b6d8fb53' ;; 		*) echo >&2 "error: unsupported architecture ($apkArch)"; exit 1 ;;	esac; 	wget -O /tmp/xcaddy.tar.gz "https://github.com/caddyserver/xcaddy/releases/download/v0.4.7/xcaddy_0.4.7_linux_${binArch}.tar.gz"; 	echo "$checksum  /tmp/xcaddy.tar.gz" | sha512sum -c; 	tar x -z -f /tmp/xcaddy.tar.gz -C /usr/bin xcaddy; 	rm -f /tmp/xcaddy.tar.gz; 	chmod +x /usr/bin/xcaddy; # buildkit
# Tue, 08 Dec 2026 18:22:16 GMT
COPY caddy-builder.sh /usr/bin/caddy-builder # buildkit
# Tue, 08 Dec 2026 18:22:16 GMT
WORKDIR /usr/bin
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72f614bf3966409bd2ca80488bd492f9bf3a8f2d66f7d1b4404ded9f7ca83924`  
		Last Modified: Tue, 08 Dec 2026 18:11:53 GMT  
		Size: 244.5 KB (244488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:690722e8f1df5048295007d73ea58a54f9aa14d3b57620d0c399b4aea0e5ad19`  
		Last Modified: Tue, 08 Dec 2026 18:11:54 GMT  
		Size: 71.3 MB (71307713 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f2118ea6240aa9991ee11cc0aad94c98c666be58034065bbea453eef898e8ca`  
		Last Modified: Tue, 08 Dec 2026 18:11:53 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e87e3161b212209ee166ccd1f09c54de6b42ccdbd024d7c99ba99c1cea6ce10d`  
		Last Modified: Tue, 08 Dec 2026 18:22:24 GMT  
		Size: 6.6 MB (6612373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71ed186cff5edc8ebe670589d31201dbb8e2ba49efbc554c1a64c9d167e72359`  
		Last Modified: Tue, 08 Dec 2026 18:22:24 GMT  
		Size: 2.0 MB (2009502 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c766816bcbe352ca7a8518d98c11289186d651e54dbf221b30e002b4ac96e115`  
		Last Modified: Tue, 08 Dec 2026 18:22:24 GMT  
		Size: 402.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `caddy:2-builder` - unknown; unknown

```console
$ docker pull caddy@sha256:bcb6bac0ce22a19cc587e2309706748e96381c8dba73ea864b21dcb137ad114c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.4 KB (283370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ea64b09409f3a34ef9ce330e833874d34f6a95c91914d6587bb79db04bc9427`

```dockerfile
```

-	Layers:
	-	`sha256:94ae40e46d2093558d0c0257bbd860af16bef0c059d7455642bc1489faefcc29`  
		Last Modified: Tue, 08 Dec 2026 18:22:24 GMT  
		Size: 263.2 KB (263241 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dfb6fac91385a4a6db934926d4c49329383c3cc948a407141986bfb2c1e83a8d`  
		Last Modified: Tue, 08 Dec 2026 18:22:24 GMT  
		Size: 20.1 KB (20129 bytes)  
		MIME: application/vnd.in-toto+json

### `caddy:2-builder` - linux; arm variant v6

```console
$ docker pull caddy@sha256:5ae4e88999694f175ec95b9f118283607637ca1500f919992e5da031781e8582
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **82.0 MB (82022088 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4261a1c310f42f5eccaeea09a9cb63064fe48d9fbd02ba570145998d49236e0`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:08:55 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:09:04 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:09:04 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:09:04 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:09:04 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:09:04 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:09:07 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:09:07 GMT
WORKDIR /go
# Tue, 08 Dec 2026 18:24:10 GMT
RUN apk add --no-cache 	ca-certificates 	curl 	git 	libcap # buildkit
# Tue, 08 Dec 2026 18:24:12 GMT
ENV XCADDY_VERSION=v0.4.7
# Tue, 08 Dec 2026 18:24:12 GMT
ENV CADDY_VERSION=v2.11.9
# Tue, 08 Dec 2026 18:24:12 GMT
ENV XCADDY_SKIP_CLEANUP=1
# Tue, 08 Dec 2026 18:24:12 GMT
ENV XCADDY_SETCAP=1
# Tue, 08 Dec 2026 18:24:12 GMT
RUN set -eux; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  binArch='amd64'; checksum='99fd895a7b7799b18c43ea0915777d8701aaab2a010035b23495c28b4ae429edccd70adb9a01106180f8d9333d9b5df41e74f9702ce0e1cffcf8840698a9ab93' ;; 		armhf)   binArch='armv6'; checksum='3192d057f144a226423d80444b4358006046d91ef47966880ed8f73cea2606d84bda99ea76bc340a9868f970ee7234f3fb423fb18cefa572423266baf3ef9f37' ;; 		armv7)   binArch='armv7'; checksum='adffd88ebe54574e42e652de5bc32c64e38bf002fc95216b1f29cb9ea9d3e46c7b8f78a3ea1c723f6918d124a788c3ebb21d36cb5b98cce79bf315a9019ec209' ;; 		aarch64) binArch='arm64'; checksum='b4d52ad6db4184fa5366ef225d24b8340a47fc1924d250b329d3b95f416a0b14e16d72cf71f04f57046e8a26bad2b697ac14c833fc5f5607b9e1c838b9898520' ;; 		ppc64el|ppc64le) binArch='ppc64le'; checksum='13e2f9271866246bca51a5584a3dc489d7950f0d1fecb6d48a557aba144430273f2cb63ea924e5d63a734a725eaa2c70da892637ea67f2fe26e1eef06e934767' ;; 		riscv64) binArch='riscv64'; checksum='7eda807310da91db126a078cc04a5e174ed42105fc032a162794a6fb1ce03464c5bdbe1d4f62189453e73c0ed8f3a36bc146fec63dc882775ddc50f0fea412f0' ;; 		s390x)   binArch='s390x'; checksum='1fbd02d9ffec6e244bf20668658d62fe6fc90ed77cffc3b84e70a927f6fd0d1e1b225e8c8e14faa280956b1517a333f7b7a32fad580c7ce507a1d357b6d8fb53' ;; 		*) echo >&2 "error: unsupported architecture ($apkArch)"; exit 1 ;;	esac; 	wget -O /tmp/xcaddy.tar.gz "https://github.com/caddyserver/xcaddy/releases/download/v0.4.7/xcaddy_0.4.7_linux_${binArch}.tar.gz"; 	echo "$checksum  /tmp/xcaddy.tar.gz" | sha512sum -c; 	tar x -z -f /tmp/xcaddy.tar.gz -C /usr/bin xcaddy; 	rm -f /tmp/xcaddy.tar.gz; 	chmod +x /usr/bin/xcaddy; # buildkit
# Tue, 08 Dec 2026 18:24:12 GMT
COPY caddy-builder.sh /usr/bin/caddy-builder # buildkit
# Tue, 08 Dec 2026 18:24:12 GMT
WORKDIR /usr/bin
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd65fa8b50104c01f67257d5ae7ffefa9196d6a2f65254ac17a8fd09b73d3efa`  
		Last Modified: Tue, 08 Dec 2026 18:09:19 GMT  
		Size: 245.6 KB (245567 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f591f9ba1302048188100bde27377ace8d245edfc2c95054dddba325b85a8c9`  
		Last Modified: Tue, 08 Dec 2026 18:09:18 GMT  
		Size: 69.8 MB (69819560 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb8ea1b9c1ec560e362355d147414fe042f39c0ea83e4a43be48ceae603ebbf4`  
		Last Modified: Tue, 08 Dec 2026 18:09:19 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c803112b7eeeda83ed05a8b4eebf97d9f072ae3cd2c2b3a016407c06bcc33b5`  
		Last Modified: Tue, 08 Dec 2026 18:24:17 GMT  
		Size: 6.5 MB (6516502 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:601509f04bb31326eb4c951092e2602cc8ccad45d68dc5506f845453ed0c1101`  
		Last Modified: Tue, 08 Dec 2026 18:24:17 GMT  
		Size: 1.9 MB (1881466 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:467afdb4c8c20e1ef6469f7ce9a473f9aca77052f922d7fc9806226ba4e8f90f`  
		Last Modified: Tue, 08 Dec 2026 18:24:16 GMT  
		Size: 402.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `caddy:2-builder` - unknown; unknown

```console
$ docker pull caddy@sha256:f4a2f7be6c72e7224add2ae445f21c3934e8dfcf33ceec971ef77bbf714d2eb9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.0 KB (20039 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:beed2089ecc616af700fc9fa157ea95dccaf8821b9e5deaf962e99d0188135de`

```dockerfile
```

-	Layers:
	-	`sha256:867de3ad328c9d4d00ef4f09ad484c2b41ae2690e976ff9c4285945f2c4e0e72`  
		Last Modified: Tue, 08 Dec 2026 18:24:16 GMT  
		Size: 20.0 KB (20039 bytes)  
		MIME: application/vnd.in-toto+json

### `caddy:2-builder` - linux; arm variant v7

```console
$ docker pull caddy@sha256:423f3772f740b14b820ec5eb2e976e4c866283576f4263e916fc784bace43b70
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **81.2 MB (81181221 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8132225e892ace5fc669101f31e7d562d17368e0c4294fd89e9052cf98d4476c`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:09:07 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:09:16 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:09:16 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:09:16 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:09:16 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:09:16 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:09:19 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:09:19 GMT
WORKDIR /go
# Tue, 08 Dec 2026 18:25:23 GMT
RUN apk add --no-cache 	ca-certificates 	curl 	git 	libcap # buildkit
# Tue, 08 Dec 2026 18:25:24 GMT
ENV XCADDY_VERSION=v0.4.7
# Tue, 08 Dec 2026 18:25:24 GMT
ENV CADDY_VERSION=v2.11.9
# Tue, 08 Dec 2026 18:25:24 GMT
ENV XCADDY_SKIP_CLEANUP=1
# Tue, 08 Dec 2026 18:25:24 GMT
ENV XCADDY_SETCAP=1
# Tue, 08 Dec 2026 18:25:24 GMT
RUN set -eux; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  binArch='amd64'; checksum='99fd895a7b7799b18c43ea0915777d8701aaab2a010035b23495c28b4ae429edccd70adb9a01106180f8d9333d9b5df41e74f9702ce0e1cffcf8840698a9ab93' ;; 		armhf)   binArch='armv6'; checksum='3192d057f144a226423d80444b4358006046d91ef47966880ed8f73cea2606d84bda99ea76bc340a9868f970ee7234f3fb423fb18cefa572423266baf3ef9f37' ;; 		armv7)   binArch='armv7'; checksum='adffd88ebe54574e42e652de5bc32c64e38bf002fc95216b1f29cb9ea9d3e46c7b8f78a3ea1c723f6918d124a788c3ebb21d36cb5b98cce79bf315a9019ec209' ;; 		aarch64) binArch='arm64'; checksum='b4d52ad6db4184fa5366ef225d24b8340a47fc1924d250b329d3b95f416a0b14e16d72cf71f04f57046e8a26bad2b697ac14c833fc5f5607b9e1c838b9898520' ;; 		ppc64el|ppc64le) binArch='ppc64le'; checksum='13e2f9271866246bca51a5584a3dc489d7950f0d1fecb6d48a557aba144430273f2cb63ea924e5d63a734a725eaa2c70da892637ea67f2fe26e1eef06e934767' ;; 		riscv64) binArch='riscv64'; checksum='7eda807310da91db126a078cc04a5e174ed42105fc032a162794a6fb1ce03464c5bdbe1d4f62189453e73c0ed8f3a36bc146fec63dc882775ddc50f0fea412f0' ;; 		s390x)   binArch='s390x'; checksum='1fbd02d9ffec6e244bf20668658d62fe6fc90ed77cffc3b84e70a927f6fd0d1e1b225e8c8e14faa280956b1517a333f7b7a32fad580c7ce507a1d357b6d8fb53' ;; 		*) echo >&2 "error: unsupported architecture ($apkArch)"; exit 1 ;;	esac; 	wget -O /tmp/xcaddy.tar.gz "https://github.com/caddyserver/xcaddy/releases/download/v0.4.7/xcaddy_0.4.7_linux_${binArch}.tar.gz"; 	echo "$checksum  /tmp/xcaddy.tar.gz" | sha512sum -c; 	tar x -z -f /tmp/xcaddy.tar.gz -C /usr/bin xcaddy; 	rm -f /tmp/xcaddy.tar.gz; 	chmod +x /usr/bin/xcaddy; # buildkit
# Tue, 08 Dec 2026 18:25:24 GMT
COPY caddy-builder.sh /usr/bin/caddy-builder # buildkit
# Tue, 08 Dec 2026 18:25:24 GMT
WORKDIR /usr/bin
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10289695f3728dc4fa620030610afadda58a284d9c6bcce864b65a00df39199c`  
		Last Modified: Tue, 08 Dec 2026 18:09:34 GMT  
		Size: 244.5 KB (244523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ab1b16b7ce700d88e00cf2de6e1615fb85096a45e14844432f05fdb0d32a09a`  
		Last Modified: Tue, 08 Dec 2026 18:09:36 GMT  
		Size: 69.8 MB (69819640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4fd62fb4c0ba2eb30869ec27a76e36237dc73034aada8fc8727c81c7f739867`  
		Last Modified: Tue, 08 Dec 2026 18:09:34 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ded7442ac2bfad6b3608eb6c29b6d4629afc76eac1e8b28ac1fc2c0dcfe9aed`  
		Last Modified: Tue, 08 Dec 2026 18:25:32 GMT  
		Size: 6.0 MB (5971696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c57a5754104ca410e773d54208e6b3a49cd8136a96b672d09d68711f3ffe5120`  
		Last Modified: Tue, 08 Dec 2026 18:25:32 GMT  
		Size: 1.9 MB (1877038 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24eca71fa179ef50bb1263ecbd68e5c83e907075b267d39bc37f44b82eb06a9c`  
		Last Modified: Tue, 08 Dec 2026 18:25:31 GMT  
		Size: 401.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `caddy:2-builder` - unknown; unknown

```console
$ docker pull caddy@sha256:6ed0ac29f869d05f4b4a6ed02220796c65bc810b123ef4cb006899e531231b15
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **285.9 KB (285887 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:558ec2cc8e388ae6a7318aab338adc86cdb434c5e788d8daff07b35f61f017f8`

```dockerfile
```

-	Layers:
	-	`sha256:26576177d2e9bd383d5d1fafcb341364b045effe59f72044048a0da47127591a`  
		Last Modified: Tue, 08 Dec 2026 18:25:31 GMT  
		Size: 265.6 KB (265633 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:485db1f6f223946d9ff0f5451980b627be76dece60d236cb83696dc33a79733e`  
		Last Modified: Tue, 08 Dec 2026 18:25:32 GMT  
		Size: 20.3 KB (20254 bytes)  
		MIME: application/vnd.in-toto+json

### `caddy:2-builder` - linux; arm64 variant v8

```console
$ docker pull caddy@sha256:285540ddabbc86de04b4e4c1b44234df330b46de89b62cc5fe8661957775dfd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **80.8 MB (80843246 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:424417a40f48cc0fea075e26255187c4a78c3aac07bd64be6d88e747924f1cc7`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:12:05 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:12:13 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:12:13 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:12:13 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:12:13 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:12:13 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:12:16 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:12:16 GMT
WORKDIR /go
# Tue, 08 Dec 2026 18:24:52 GMT
RUN apk add --no-cache 	ca-certificates 	curl 	git 	libcap # buildkit
# Tue, 08 Dec 2026 18:24:53 GMT
ENV XCADDY_VERSION=v0.4.7
# Tue, 08 Dec 2026 18:24:53 GMT
ENV CADDY_VERSION=v2.11.9
# Tue, 08 Dec 2026 18:24:53 GMT
ENV XCADDY_SKIP_CLEANUP=1
# Tue, 08 Dec 2026 18:24:53 GMT
ENV XCADDY_SETCAP=1
# Tue, 08 Dec 2026 18:24:53 GMT
RUN set -eux; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  binArch='amd64'; checksum='99fd895a7b7799b18c43ea0915777d8701aaab2a010035b23495c28b4ae429edccd70adb9a01106180f8d9333d9b5df41e74f9702ce0e1cffcf8840698a9ab93' ;; 		armhf)   binArch='armv6'; checksum='3192d057f144a226423d80444b4358006046d91ef47966880ed8f73cea2606d84bda99ea76bc340a9868f970ee7234f3fb423fb18cefa572423266baf3ef9f37' ;; 		armv7)   binArch='armv7'; checksum='adffd88ebe54574e42e652de5bc32c64e38bf002fc95216b1f29cb9ea9d3e46c7b8f78a3ea1c723f6918d124a788c3ebb21d36cb5b98cce79bf315a9019ec209' ;; 		aarch64) binArch='arm64'; checksum='b4d52ad6db4184fa5366ef225d24b8340a47fc1924d250b329d3b95f416a0b14e16d72cf71f04f57046e8a26bad2b697ac14c833fc5f5607b9e1c838b9898520' ;; 		ppc64el|ppc64le) binArch='ppc64le'; checksum='13e2f9271866246bca51a5584a3dc489d7950f0d1fecb6d48a557aba144430273f2cb63ea924e5d63a734a725eaa2c70da892637ea67f2fe26e1eef06e934767' ;; 		riscv64) binArch='riscv64'; checksum='7eda807310da91db126a078cc04a5e174ed42105fc032a162794a6fb1ce03464c5bdbe1d4f62189453e73c0ed8f3a36bc146fec63dc882775ddc50f0fea412f0' ;; 		s390x)   binArch='s390x'; checksum='1fbd02d9ffec6e244bf20668658d62fe6fc90ed77cffc3b84e70a927f6fd0d1e1b225e8c8e14faa280956b1517a333f7b7a32fad580c7ce507a1d357b6d8fb53' ;; 		*) echo >&2 "error: unsupported architecture ($apkArch)"; exit 1 ;;	esac; 	wget -O /tmp/xcaddy.tar.gz "https://github.com/caddyserver/xcaddy/releases/download/v0.4.7/xcaddy_0.4.7_linux_${binArch}.tar.gz"; 	echo "$checksum  /tmp/xcaddy.tar.gz" | sha512sum -c; 	tar x -z -f /tmp/xcaddy.tar.gz -C /usr/bin xcaddy; 	rm -f /tmp/xcaddy.tar.gz; 	chmod +x /usr/bin/xcaddy; # buildkit
# Tue, 08 Dec 2026 18:24:53 GMT
COPY caddy-builder.sh /usr/bin/caddy-builder # buildkit
# Tue, 08 Dec 2026 18:24:53 GMT
WORKDIR /usr/bin
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb1634f3210703098ef6447d423f3ea13420ce478ebdfb8d0d599be8425eba76`  
		Last Modified: Tue, 08 Dec 2026 18:12:30 GMT  
		Size: 246.9 KB (246935 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aaea1a0a974c5e19d53ec377804f10ddc918cd382c52d925b3e8da583dacfdb7`  
		Last Modified: Tue, 08 Dec 2026 18:12:32 GMT  
		Size: 67.9 MB (67869450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f25bf777b8361d69cca9936babdd347ab37219fcff301adb0cd52da100599ee`  
		Last Modified: Tue, 08 Dec 2026 18:12:30 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef4c41997b4273c6399ef5667af61322e97ffc289f26d9de6218b18bd5c33563`  
		Last Modified: Tue, 08 Dec 2026 18:25:01 GMT  
		Size: 6.7 MB (6704721 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8b00129fbfcf0174c90f0051525f3ec418f39a8b34041cf548e68ee5f580060`  
		Last Modified: Tue, 08 Dec 2026 18:25:01 GMT  
		Size: 1.8 MB (1830954 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da9153f6ece4fdfbd2f5e5d3cd520ed7c229c69a33664db6127c9db8b188963d`  
		Last Modified: Tue, 08 Dec 2026 18:25:01 GMT  
		Size: 401.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `caddy:2-builder` - unknown; unknown

```console
$ docker pull caddy@sha256:e7081ad4eccfdde851d77d722c75267b503a61c01a22d51e328ccb30abf698c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.0 KB (282991 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a123616c0a8f6a19da34c32ef0af05425e77893cd6e851045a86ab7419f8eae0`

```dockerfile
```

-	Layers:
	-	`sha256:9cf21b554598582e2b86aaa592709d544a1ee3eb2154d6975652ceea289b59c7`  
		Last Modified: Tue, 08 Dec 2026 18:25:00 GMT  
		Size: 262.7 KB (262695 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c4cb3bda13b384c593c116f5cc0eaadba5d7f854894f5317a009cef470960044`  
		Last Modified: Tue, 08 Dec 2026 18:25:00 GMT  
		Size: 20.3 KB (20296 bytes)  
		MIME: application/vnd.in-toto+json

### `caddy:2-builder` - linux; ppc64le

```console
$ docker pull caddy@sha256:026f42b967a3f9a15dd134a4955f56a9230c2426c52a4b63e53c81553db4dd70
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **81.6 MB (81609113 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:666e1e1c59bf63ebcb38083fdaa63f35bd9c5dd67bf5ba2b0eae0cfc1fc69f7b`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 18:39:04 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:28:47 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:28:47 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:28:47 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:28:47 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:28:47 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:30:59 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:31:00 GMT
WORKDIR /go
# Tue, 08 Dec 2026 18:47:25 GMT
RUN apk add --no-cache 	ca-certificates 	curl 	git 	libcap # buildkit
# Tue, 08 Dec 2026 18:47:26 GMT
ENV XCADDY_VERSION=v0.4.7
# Tue, 08 Dec 2026 18:47:26 GMT
ENV CADDY_VERSION=v2.11.9
# Tue, 08 Dec 2026 18:47:26 GMT
ENV XCADDY_SKIP_CLEANUP=1
# Tue, 08 Dec 2026 18:47:26 GMT
ENV XCADDY_SETCAP=1
# Tue, 08 Dec 2026 18:47:26 GMT
RUN set -eux; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  binArch='amd64'; checksum='99fd895a7b7799b18c43ea0915777d8701aaab2a010035b23495c28b4ae429edccd70adb9a01106180f8d9333d9b5df41e74f9702ce0e1cffcf8840698a9ab93' ;; 		armhf)   binArch='armv6'; checksum='3192d057f144a226423d80444b4358006046d91ef47966880ed8f73cea2606d84bda99ea76bc340a9868f970ee7234f3fb423fb18cefa572423266baf3ef9f37' ;; 		armv7)   binArch='armv7'; checksum='adffd88ebe54574e42e652de5bc32c64e38bf002fc95216b1f29cb9ea9d3e46c7b8f78a3ea1c723f6918d124a788c3ebb21d36cb5b98cce79bf315a9019ec209' ;; 		aarch64) binArch='arm64'; checksum='b4d52ad6db4184fa5366ef225d24b8340a47fc1924d250b329d3b95f416a0b14e16d72cf71f04f57046e8a26bad2b697ac14c833fc5f5607b9e1c838b9898520' ;; 		ppc64el|ppc64le) binArch='ppc64le'; checksum='13e2f9271866246bca51a5584a3dc489d7950f0d1fecb6d48a557aba144430273f2cb63ea924e5d63a734a725eaa2c70da892637ea67f2fe26e1eef06e934767' ;; 		riscv64) binArch='riscv64'; checksum='7eda807310da91db126a078cc04a5e174ed42105fc032a162794a6fb1ce03464c5bdbe1d4f62189453e73c0ed8f3a36bc146fec63dc882775ddc50f0fea412f0' ;; 		s390x)   binArch='s390x'; checksum='1fbd02d9ffec6e244bf20668658d62fe6fc90ed77cffc3b84e70a927f6fd0d1e1b225e8c8e14faa280956b1517a333f7b7a32fad580c7ce507a1d357b6d8fb53' ;; 		*) echo >&2 "error: unsupported architecture ($apkArch)"; exit 1 ;;	esac; 	wget -O /tmp/xcaddy.tar.gz "https://github.com/caddyserver/xcaddy/releases/download/v0.4.7/xcaddy_0.4.7_linux_${binArch}.tar.gz"; 	echo "$checksum  /tmp/xcaddy.tar.gz" | sha512sum -c; 	tar x -z -f /tmp/xcaddy.tar.gz -C /usr/bin xcaddy; 	rm -f /tmp/xcaddy.tar.gz; 	chmod +x /usr/bin/xcaddy; # buildkit
# Tue, 08 Dec 2026 18:47:27 GMT
COPY caddy-builder.sh /usr/bin/caddy-builder # buildkit
# Tue, 08 Dec 2026 18:47:27 GMT
WORKDIR /usr/bin
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:115ec285a491637d1e31a044146b4815850167bed11e44813862e84e897cd31d`  
		Last Modified: Tue, 01 Dec 2026 18:39:32 GMT  
		Size: 247.4 KB (247366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79bba621edd335231d242a0d9bdc31183d4b2161e7825c9f050dabff40abc23f`  
		Last Modified: Tue, 08 Dec 2026 18:30:12 GMT  
		Size: 68.6 MB (68645037 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bccf89761f323adb129100c95c7771b6211ec355ee115bc02424e8e97286d5ed`  
		Last Modified: Tue, 08 Dec 2026 18:31:15 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c3752078184e81d1e36bcc9cb5b5dfda1a310932bd410968a4308bd9c43bf60`  
		Last Modified: Tue, 08 Dec 2026 18:47:53 GMT  
		Size: 7.0 MB (7041493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bdc37f6ea1838abcf0c803346b1022d0dc2183fe9f4aa25ca5fe8ca93f8829c`  
		Last Modified: Tue, 08 Dec 2026 18:47:53 GMT  
		Size: 1.9 MB (1852707 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95ea09c0a1189f4d1f004a07b1cab6923a7776b0877005be08f0d4870967c813`  
		Last Modified: Tue, 08 Dec 2026 18:47:52 GMT  
		Size: 400.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `caddy:2-builder` - unknown; unknown

```console
$ docker pull caddy@sha256:53d2cb8005d3bf014d0bf8bf136605ca306383282153bf9d8f5d1f08fc9dd24d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **282.9 KB (282863 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78eefbaf6b1ed6399c081dd0412fb9d0f9bbe541f0697483fd349cae47c7e5fd`

```dockerfile
```

-	Layers:
	-	`sha256:4d7948fa24386a40c541d1331bcff16167cc06f01d86204b3dd185b4d18015ae`  
		Last Modified: Tue, 08 Dec 2026 18:47:52 GMT  
		Size: 262.7 KB (262664 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:00edc9da02a6067cad051d3ceff241f9475109d0f431a9c09852444cb73d5d27`  
		Last Modified: Tue, 08 Dec 2026 18:47:52 GMT  
		Size: 20.2 KB (20199 bytes)  
		MIME: application/vnd.in-toto+json

### `caddy:2-builder` - linux; riscv64

```console
$ docker pull caddy@sha256:f72f96a08ebf89c5bd2151383943b3a0aa0c79cd29305f6d0678374c195654dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **81.8 MB (81754541 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:011f175752f8f4b8eb07d4f778c8264dffd9072e84b32f41912994eaece43503`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Wed, 11 Nov 2026 22:33:03 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 16 Nov 2026 05:22:35 GMT
ENV GOLANG_VERSION=1.27.4
# Mon, 16 Nov 2026 05:22:35 GMT
ENV GOTOOLCHAIN=local
# Mon, 16 Nov 2026 05:22:35 GMT
ENV GOPATH=/go
# Mon, 16 Nov 2026 05:22:35 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 16 Nov 2026 05:22:35 GMT
COPY /target/ / # buildkit
# Mon, 16 Nov 2026 05:34:51 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 16 Nov 2026 05:34:51 GMT
WORKDIR /go
# Mon, 23 Nov 2026 04:19:35 GMT
RUN apk add --no-cache 	ca-certificates 	curl 	git 	libcap # buildkit
# Mon, 23 Nov 2026 04:19:37 GMT
ENV XCADDY_VERSION=v0.4.7
# Mon, 23 Nov 2026 04:19:37 GMT
ENV CADDY_VERSION=v2.11.9
# Mon, 23 Nov 2026 04:19:37 GMT
ENV XCADDY_SKIP_CLEANUP=1
# Mon, 23 Nov 2026 04:19:37 GMT
ENV XCADDY_SETCAP=1
# Mon, 23 Nov 2026 04:19:37 GMT
RUN set -eux; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  binArch='amd64'; checksum='99fd895a7b7799b18c43ea0915777d8701aaab2a010035b23495c28b4ae429edccd70adb9a01106180f8d9333d9b5df41e74f9702ce0e1cffcf8840698a9ab93' ;; 		armhf)   binArch='armv6'; checksum='3192d057f144a226423d80444b4358006046d91ef47966880ed8f73cea2606d84bda99ea76bc340a9868f970ee7234f3fb423fb18cefa572423266baf3ef9f37' ;; 		armv7)   binArch='armv7'; checksum='adffd88ebe54574e42e652de5bc32c64e38bf002fc95216b1f29cb9ea9d3e46c7b8f78a3ea1c723f6918d124a788c3ebb21d36cb5b98cce79bf315a9019ec209' ;; 		aarch64) binArch='arm64'; checksum='b4d52ad6db4184fa5366ef225d24b8340a47fc1924d250b329d3b95f416a0b14e16d72cf71f04f57046e8a26bad2b697ac14c833fc5f5607b9e1c838b9898520' ;; 		ppc64el|ppc64le) binArch='ppc64le'; checksum='13e2f9271866246bca51a5584a3dc489d7950f0d1fecb6d48a557aba144430273f2cb63ea924e5d63a734a725eaa2c70da892637ea67f2fe26e1eef06e934767' ;; 		riscv64) binArch='riscv64'; checksum='7eda807310da91db126a078cc04a5e174ed42105fc032a162794a6fb1ce03464c5bdbe1d4f62189453e73c0ed8f3a36bc146fec63dc882775ddc50f0fea412f0' ;; 		s390x)   binArch='s390x'; checksum='1fbd02d9ffec6e244bf20668658d62fe6fc90ed77cffc3b84e70a927f6fd0d1e1b225e8c8e14faa280956b1517a333f7b7a32fad580c7ce507a1d357b6d8fb53' ;; 		*) echo >&2 "error: unsupported architecture ($apkArch)"; exit 1 ;;	esac; 	wget -O /tmp/xcaddy.tar.gz "https://github.com/caddyserver/xcaddy/releases/download/v0.4.7/xcaddy_0.4.7_linux_${binArch}.tar.gz"; 	echo "$checksum  /tmp/xcaddy.tar.gz" | sha512sum -c; 	tar x -z -f /tmp/xcaddy.tar.gz -C /usr/bin xcaddy; 	rm -f /tmp/xcaddy.tar.gz; 	chmod +x /usr/bin/xcaddy; # buildkit
# Mon, 23 Nov 2026 04:19:37 GMT
COPY caddy-builder.sh /usr/bin/caddy-builder # buildkit
# Mon, 23 Nov 2026 04:19:37 GMT
WORKDIR /usr/bin
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2b9985bacd767511b57ea7d2c6c1aedea8b5853379f5b9c80872fdb3ebdd5b7`  
		Last Modified: Wed, 11 Nov 2026 22:34:29 GMT  
		Size: 244.9 KB (244867 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9795cba6dd160f3c15d8025d2d30912eedffd2eb3c226c21bab4064243c1680`  
		Last Modified: Mon, 16 Nov 2026 05:31:41 GMT  
		Size: 69.2 MB (69249145 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c66b4d5b895212b85dec95f57836123879d23295b3202325e1a0c628812ef91b`  
		Last Modified: Mon, 16 Nov 2026 05:36:11 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:621aa0b8e38af59e448a88a6aa4162f28d52ccffb3b5e3bccd907b59220e630d`  
		Last Modified: Mon, 23 Nov 2026 04:21:02 GMT  
		Size: 6.8 MB (6826539 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5677c47c2f2e1eafb5d955ab4de8adcd005d9aa1f46bd7fc7ed080abe9138efa`  
		Last Modified: Mon, 23 Nov 2026 04:21:02 GMT  
		Size: 1.9 MB (1852790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5bbe65e35ba4ab3db6407379f89beb282c734b257c88759c720939e8dbd5515`  
		Last Modified: Mon, 23 Nov 2026 04:21:01 GMT  
		Size: 401.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `caddy:2-builder` - unknown; unknown

```console
$ docker pull caddy@sha256:3fd8d13ae9b6ee544031259b0348c463a10c09bf373491856f62ad1357b3f719
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **282.9 KB (282859 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:36b5cb926fb8d0160bc8bb0db7e4625f07f46be958bb12b43db69805ae969943`

```dockerfile
```

-	Layers:
	-	`sha256:cf966228bd98824b7767e5cecccafff153962044a88e361e4cfd19edbca32654`  
		Last Modified: Mon, 23 Nov 2026 04:21:01 GMT  
		Size: 262.7 KB (262660 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0873c44d61d82d07ed96b3c23cd53d323af1dad7d55c788f9f36e437e96aabb4`  
		Last Modified: Mon, 23 Nov 2026 04:21:01 GMT  
		Size: 20.2 KB (20199 bytes)  
		MIME: application/vnd.in-toto+json

### `caddy:2-builder` - linux; s390x

```console
$ docker pull caddy@sha256:acb9d2aa5422bd4dbb763bf04e5c195e7ac309919915362f46292e1ed9e457bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **83.3 MB (83264788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5625a606df68b3019b9bd13b342a44d60dab3bdecec8698c469c05c030584c4`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 18:34:15 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:15:47 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:15:47 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:15:47 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:15:47 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:15:47 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:17:17 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:17:17 GMT
WORKDIR /go
# Tue, 08 Dec 2026 18:21:54 GMT
RUN apk add --no-cache 	ca-certificates 	curl 	git 	libcap # buildkit
# Tue, 08 Dec 2026 18:21:55 GMT
ENV XCADDY_VERSION=v0.4.7
# Tue, 08 Dec 2026 18:21:55 GMT
ENV CADDY_VERSION=v2.11.9
# Tue, 08 Dec 2026 18:21:55 GMT
ENV XCADDY_SKIP_CLEANUP=1
# Tue, 08 Dec 2026 18:21:55 GMT
ENV XCADDY_SETCAP=1
# Tue, 08 Dec 2026 18:21:55 GMT
RUN set -eux; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  binArch='amd64'; checksum='99fd895a7b7799b18c43ea0915777d8701aaab2a010035b23495c28b4ae429edccd70adb9a01106180f8d9333d9b5df41e74f9702ce0e1cffcf8840698a9ab93' ;; 		armhf)   binArch='armv6'; checksum='3192d057f144a226423d80444b4358006046d91ef47966880ed8f73cea2606d84bda99ea76bc340a9868f970ee7234f3fb423fb18cefa572423266baf3ef9f37' ;; 		armv7)   binArch='armv7'; checksum='adffd88ebe54574e42e652de5bc32c64e38bf002fc95216b1f29cb9ea9d3e46c7b8f78a3ea1c723f6918d124a788c3ebb21d36cb5b98cce79bf315a9019ec209' ;; 		aarch64) binArch='arm64'; checksum='b4d52ad6db4184fa5366ef225d24b8340a47fc1924d250b329d3b95f416a0b14e16d72cf71f04f57046e8a26bad2b697ac14c833fc5f5607b9e1c838b9898520' ;; 		ppc64el|ppc64le) binArch='ppc64le'; checksum='13e2f9271866246bca51a5584a3dc489d7950f0d1fecb6d48a557aba144430273f2cb63ea924e5d63a734a725eaa2c70da892637ea67f2fe26e1eef06e934767' ;; 		riscv64) binArch='riscv64'; checksum='7eda807310da91db126a078cc04a5e174ed42105fc032a162794a6fb1ce03464c5bdbe1d4f62189453e73c0ed8f3a36bc146fec63dc882775ddc50f0fea412f0' ;; 		s390x)   binArch='s390x'; checksum='1fbd02d9ffec6e244bf20668658d62fe6fc90ed77cffc3b84e70a927f6fd0d1e1b225e8c8e14faa280956b1517a333f7b7a32fad580c7ce507a1d357b6d8fb53' ;; 		*) echo >&2 "error: unsupported architecture ($apkArch)"; exit 1 ;;	esac; 	wget -O /tmp/xcaddy.tar.gz "https://github.com/caddyserver/xcaddy/releases/download/v0.4.7/xcaddy_0.4.7_linux_${binArch}.tar.gz"; 	echo "$checksum  /tmp/xcaddy.tar.gz" | sha512sum -c; 	tar x -z -f /tmp/xcaddy.tar.gz -C /usr/bin xcaddy; 	rm -f /tmp/xcaddy.tar.gz; 	chmod +x /usr/bin/xcaddy; # buildkit
# Tue, 08 Dec 2026 18:21:55 GMT
COPY caddy-builder.sh /usr/bin/caddy-builder # buildkit
# Tue, 08 Dec 2026 18:21:55 GMT
WORKDIR /usr/bin
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08f9e872f2fab2cea6cf069b4af1d2ecaf29413676ac31e474ee39bc06437742`  
		Last Modified: Tue, 01 Dec 2026 18:34:41 GMT  
		Size: 245.6 KB (245581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4cc8796fdfe09b0348c732265bac72778fbf489510d814857d173d8ddc025de3`  
		Last Modified: Tue, 08 Dec 2026 18:16:44 GMT  
		Size: 70.4 MB (70449860 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4908be3d1878709f298beaacdb3f68fd08a9fcf9697ffd1d20d216d799323002`  
		Last Modified: Tue, 08 Dec 2026 18:17:27 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e8ee4ebf26f50c36a174d64ce31504d87eabe8cb37492e3be9967e4617167d5`  
		Last Modified: Tue, 08 Dec 2026 18:22:09 GMT  
		Size: 6.9 MB (6903989 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13337fdd90afbd3e45618b5706eb008a6e0be81fbccbc7c5ac42fd9126e53323`  
		Last Modified: Tue, 08 Dec 2026 18:22:09 GMT  
		Size: 1.9 MB (1944097 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f968eea75133481212f1a81c15472d55104e55c1fe5cd0212e3226304380700f`  
		Last Modified: Tue, 08 Dec 2026 18:22:09 GMT  
		Size: 401.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `caddy:2-builder` - unknown; unknown

```console
$ docker pull caddy@sha256:ee264d90965a11f650986ed6c3288248f75fff3c187f35ecbb4d226d25a5ac2f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.2 KB (283214 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:23a352b41fb30eca82760011de4d114cd8dc27d48a24e3ac54b2749731242132`

```dockerfile
```

-	Layers:
	-	`sha256:d69fedee2576555c8ce4ac3dc9a99a69926f57166ff3c8fe5070e9afbeecabe6`  
		Last Modified: Tue, 08 Dec 2026 18:22:09 GMT  
		Size: 263.1 KB (263086 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1911b611b7d7cc32a0c541c6caa347bfc205bd70e2c1e24b73e35b3d30bff2d1`  
		Last Modified: Tue, 08 Dec 2026 18:22:09 GMT  
		Size: 20.1 KB (20128 bytes)  
		MIME: application/vnd.in-toto+json

### `caddy:2-builder` - windows version 10.0.26100.34029; amd64

```console
$ docker pull caddy@sha256:978c9bf6f13e1e19c2ed9ad1342698fd67606602cf2578a288aa28fe721d654f
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2537680865 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e91f23dae87f651f386936fdd1bd20fbd300b28b18c5efda016700a06c9e4049`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Sat, 05 Dec 2026 21:01:55 GMT
RUN Install update 10.0.26100.34029
# Tue, 08 Dec 2026 22:11:28 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:18:58 GMT
ENV GIT_VERSION=2.56.1
# Tue, 08 Dec 2026 22:18:59 GMT
ENV GIT_TAG=v2.56.1.windows.1
# Tue, 08 Dec 2026 22:18:59 GMT
ENV GIT_DOWNLOAD_URL=https://github.com/git-for-windows/git/releases/download/v2.56.1.windows.1/MinGit-2.56.1-64-bit.zip
# Tue, 08 Dec 2026 22:19:00 GMT
ENV GIT_DOWNLOAD_SHA256=4a92850b6e917da4fd010669b614b55dccf5b0ec333a534cc4be4700dfefdafd
# Tue, 08 Dec 2026 22:19:11 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:GIT_DOWNLOAD_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:GIT_DOWNLOAD_URL -OutFile 'git.zip'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:GIT_DOWNLOAD_SHA256); 	if ((Get-FileHash git.zip -Algorithm sha256).Hash -ne $env:GIT_DOWNLOAD_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive -Path git.zip -DestinationPath C:\git\.; 		Write-Host 'Removing ...'; 	Remove-Item git.zip -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\git\cmd;C:\git\ucrt64\bin;C:\git\usr\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("git version") ...'; 	git version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:19:12 GMT
ENV GOPATH=C:\go
# Tue, 08 Dec 2026 22:19:18 GMT
RUN $newPath = ('{0}\bin;C:\Program Files\Go\bin;{1}' -f $env:GOPATH, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Tue, 08 Dec 2026 22:19:18 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 22:20:42 GMT
RUN $url = 'https://dl.google.com/go/go1.27.5.windows-amd64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'go.zip'; 		$sha256 = 'd32fac0b088b92c35df5c230fd5e8a71f3b68c5196c5c53dd349cbcb989e1847'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash go.zip -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive go.zip -DestinationPath C:\; 		Write-Host 'Moving ...'; 	Move-Item -Path C:\go -Destination 'C:\Program Files\Go'; 		Write-Host 'Removing ...'; 	Remove-Item go.zip -Force; 		Write-Host 'Verifying install ("go version") ...'; 	go version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:20:43 GMT
WORKDIR C:\go
# Tue, 08 Dec 2026 23:16:28 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 23:16:29 GMT
ENV XCADDY_VERSION=v0.4.7
# Tue, 08 Dec 2026 23:16:29 GMT
ENV CADDY_VERSION=v2.11.9
# Tue, 08 Dec 2026 23:16:31 GMT
ENV XCADDY_SKIP_CLEANUP=1
# Tue, 08 Dec 2026 23:16:41 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/caddyserver/xcaddy/releases/download/v0.4.7/xcaddy_0.4.7_windows_amd64.zip"         -OutFile "/xcaddy.zip";     if (!(Get-FileHash -Path /xcaddy.zip -Algorithm SHA512).Hash.ToLower().Equals('d39c613490286e68416285b495cbfc0cf955c6155561f9bee2d64fe9a95d46272d6123a69356c0246f8acf368b56fc6a941ffca511f170e843dca1d51192ba47')) { exit 1; };     Expand-Archive -Path "/xcaddy.zip" -DestinationPath "/" -Force;     Remove-Item "/xcaddy.zip" -Force
# Tue, 08 Dec 2026 23:16:41 GMT
WORKDIR C:\
```

-	Layers:
	-	`sha256:0938cf51b672b81c9804d1d5f0c57031c931f41b279270e84820c63642d6a3bd`  
		Last Modified: Tue, 10 Feb 2026 18:56:17 GMT  
		Size: 1.5 GB (1523059351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e16d773b740479fd6c8a2c9f30ce11d52ad7f5584944894ef1df8e0a8d978c71`  
		Last Modified: Tue, 08 Dec 2026 18:59:56 GMT  
		Size: 894.5 MB (894497090 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:187862e1f6d9ccd44305d9cd2145ba519ca971429f98c65388c6805e0509525a`  
		Last Modified: Tue, 08 Dec 2026 22:13:15 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:24159ab8ffac755b968d7c214afd7998f329a9f0a7a94bf28f766e5a489101d8`  
		Last Modified: Tue, 08 Dec 2026 22:20:58 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c3f2e26ab10a7f311030731620f992886be5548f042da42822588a2b57b6fd58`  
		Last Modified: Tue, 08 Dec 2026 22:20:56 GMT  
		Size: 1.3 KB (1285 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0eed519b6df75c9b1bdf70f5d4251645b3822ef8479016a7f6f4bcb724d91679`  
		Last Modified: Tue, 08 Dec 2026 22:20:56 GMT  
		Size: 1.3 KB (1302 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f927be50120ff5f6cb11e03a4261c6816603718387c4bcbb7af41b0aa169cd76`  
		Last Modified: Tue, 08 Dec 2026 22:20:56 GMT  
		Size: 1.3 KB (1261 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3c4f65887e115e81a330dc23ff7fa51b0934c816e8903810d48a324cddcb1f2b`  
		Last Modified: Tue, 08 Dec 2026 22:21:01 GMT  
		Size: 43.3 MB (43347155 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b3320f0a50ab436c1aa62905c70864d82dd29f48adb77de96148d5120c60638b`  
		Last Modified: Tue, 08 Dec 2026 22:20:54 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c8b9c241bc1e886a4bb39df37ba10b9533a99d0a9c686af3f9207e85b0ab4189`  
		Last Modified: Tue, 08 Dec 2026 22:20:55 GMT  
		Size: 344.1 KB (344057 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:30243414fe3dcdbdd5358974c3c7db73ffd3ca9560f6acef3c1b3ff999923b7f`  
		Last Modified: Tue, 08 Dec 2026 22:20:54 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e171e87c4dc400319783647019a11689f7d71ba7a3a69baf3020434a840e2e70`  
		Last Modified: Tue, 08 Dec 2026 22:21:05 GMT  
		Size: 74.0 MB (73961970 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6299d6d0b5549ef41dbe7042c15172522db75dbdc429a662161cd3e3cf115803`  
		Last Modified: Tue, 08 Dec 2026 22:20:54 GMT  
		Size: 1.4 KB (1413 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9299bcd248c0d24e8960ff5faad37a2b5e9032782578b817c3bfd9bb68837005`  
		Last Modified: Tue, 08 Dec 2026 23:16:47 GMT  
		Size: 1.3 KB (1310 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ddf09e42805cde563f455edccad29277a610e9e902ca7afb88bc79760fda7f3f`  
		Last Modified: Tue, 08 Dec 2026 23:16:45 GMT  
		Size: 1.3 KB (1316 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4f25f03efd8221cc719d66856b764d97515f20477c60f5592bb3bdc0b289164c`  
		Last Modified: Tue, 08 Dec 2026 23:16:45 GMT  
		Size: 1.3 KB (1304 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fc9f4a2e3e8cdb52bddc7b7a3f92e35eed04b3acaa2411f2d446b8ba6e60e80e`  
		Last Modified: Tue, 08 Dec 2026 23:16:45 GMT  
		Size: 1.3 KB (1264 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b29cca5d44f93e7eb4f1267994e88f6fc157d4b5e3a06520f3751233ef66a0a3`  
		Last Modified: Tue, 08 Dec 2026 23:16:46 GMT  
		Size: 2.5 MB (2454330 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:433aca2c71a21f4e27762903c71752a889f53ed0f2e74a5e98c5c6e813125860`  
		Last Modified: Tue, 08 Dec 2026 23:16:45 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `caddy:2-builder` - windows version 10.0.20348.6016; amd64

```console
$ docker pull caddy@sha256:ab456c8ae7d4b9239a6caf77db495b7daca81397fe4ebb5828c6ac691ca9c41e
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 GB (2381383124 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:992a4742b905c6f6fe5e877a9f64fbe7d175a0cd5f70a6d0c59149a6c91286e9`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Tue, 08 Dec 2026 22:03:41 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:20:02 GMT
ENV GIT_VERSION=2.56.1
# Tue, 08 Dec 2026 22:20:03 GMT
ENV GIT_TAG=v2.56.1.windows.1
# Tue, 08 Dec 2026 22:20:03 GMT
ENV GIT_DOWNLOAD_URL=https://github.com/git-for-windows/git/releases/download/v2.56.1.windows.1/MinGit-2.56.1-64-bit.zip
# Tue, 08 Dec 2026 22:20:04 GMT
ENV GIT_DOWNLOAD_SHA256=4a92850b6e917da4fd010669b614b55dccf5b0ec333a534cc4be4700dfefdafd
# Tue, 08 Dec 2026 22:20:17 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:GIT_DOWNLOAD_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:GIT_DOWNLOAD_URL -OutFile 'git.zip'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:GIT_DOWNLOAD_SHA256); 	if ((Get-FileHash git.zip -Algorithm sha256).Hash -ne $env:GIT_DOWNLOAD_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive -Path git.zip -DestinationPath C:\git\.; 		Write-Host 'Removing ...'; 	Remove-Item git.zip -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\git\cmd;C:\git\ucrt64\bin;C:\git\usr\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("git version") ...'; 	git version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:20:18 GMT
ENV GOPATH=C:\go
# Tue, 08 Dec 2026 22:20:24 GMT
RUN $newPath = ('{0}\bin;C:\Program Files\Go\bin;{1}' -f $env:GOPATH, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Tue, 08 Dec 2026 22:20:24 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 22:21:52 GMT
RUN $url = 'https://dl.google.com/go/go1.27.5.windows-amd64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'go.zip'; 		$sha256 = 'd32fac0b088b92c35df5c230fd5e8a71f3b68c5196c5c53dd349cbcb989e1847'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash go.zip -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive go.zip -DestinationPath C:\; 		Write-Host 'Moving ...'; 	Move-Item -Path C:\go -Destination 'C:\Program Files\Go'; 		Write-Host 'Removing ...'; 	Remove-Item go.zip -Force; 		Write-Host 'Verifying install ("go version") ...'; 	go version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:21:54 GMT
WORKDIR C:\go
# Tue, 08 Dec 2026 23:20:19 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 23:20:19 GMT
ENV XCADDY_VERSION=v0.4.7
# Tue, 08 Dec 2026 23:20:20 GMT
ENV CADDY_VERSION=v2.11.9
# Tue, 08 Dec 2026 23:20:20 GMT
ENV XCADDY_SKIP_CLEANUP=1
# Tue, 08 Dec 2026 23:20:43 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/caddyserver/xcaddy/releases/download/v0.4.7/xcaddy_0.4.7_windows_amd64.zip"         -OutFile "/xcaddy.zip";     if (!(Get-FileHash -Path /xcaddy.zip -Algorithm SHA512).Hash.ToLower().Equals('d39c613490286e68416285b495cbfc0cf955c6155561f9bee2d64fe9a95d46272d6123a69356c0246f8acf368b56fc6a941ffca511f170e843dca1d51192ba47')) { exit 1; };     Expand-Archive -Path "/xcaddy.zip" -DestinationPath "/" -Force;     Remove-Item "/xcaddy.zip" -Force
# Tue, 08 Dec 2026 23:20:44 GMT
WORKDIR C:\
```

-	Layers:
	-	`sha256:3cc21a1b754848d23f00aa65cb94ec34c9a5dc6028b3aada42039c824738d02f`  
		Last Modified: Tue, 14 Oct 2025 18:58:34 GMT  
		Size: 1.5 GB (1489019076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:59e1b28cb235d4a139933672e8845aaf1a3eb04e08fee3883654c068e747aff4`  
		Last Modified: Tue, 08 Dec 2026 18:20:08 GMT  
		Size: 772.3 MB (772258968 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:655dcf0669aa4150f9ec604aaefa8753dea5f534103c1c794ed5bf58e35ec30a`  
		Last Modified: Tue, 08 Dec 2026 22:04:41 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e7c7a67249e2e7a531fbca330108ac67ede03347e232aa47b615b5c546b9f295`  
		Last Modified: Tue, 08 Dec 2026 22:22:11 GMT  
		Size: 1.3 KB (1327 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4e58483e9fba97f29ac068f656b537d2fec5c243ed54057ae75722deb8422aef`  
		Last Modified: Tue, 08 Dec 2026 22:22:09 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a931279459dc8c44c109341da2ecdd6dc2912d07e954ad5fbc0186a40a5fa06d`  
		Last Modified: Tue, 08 Dec 2026 22:22:09 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f4198c8a0ebb1bf09bb6a2594b5db50ac75c85610c0f1f962937f773ff6360a4`  
		Last Modified: Tue, 08 Dec 2026 22:22:09 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:137f5fd82b21a170e65f154802b5da64d17d65b03ae378b6cdc3fe2a344f905c`  
		Last Modified: Tue, 08 Dec 2026 22:22:13 GMT  
		Size: 43.3 MB (43338303 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:549fac07000f385b29b6a00c700b543becf1151ffdf900a8335b2ec80df37e1b`  
		Last Modified: Tue, 08 Dec 2026 22:22:07 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:405cdaef9d79819b44fcc5ae6f1e8f1405578b70f38869d43e7e7296f9e10b72`  
		Last Modified: Tue, 08 Dec 2026 22:22:07 GMT  
		Size: 328.6 KB (328650 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:284c07de3b7bd523a581caf11cbd8cc6da3e9efead4467fe027dc85ce36300ca`  
		Last Modified: Tue, 08 Dec 2026 22:22:07 GMT  
		Size: 1.3 KB (1288 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c42bddc77cef3e83300248813b0924c1326bfb636de6df4d964aed47c22ba909`  
		Last Modified: Tue, 08 Dec 2026 22:22:17 GMT  
		Size: 73.9 MB (73941080 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:def81a7c6c6a873e84d62573326e74410451c6d85cb010cb47f113462f97c2c8`  
		Last Modified: Tue, 08 Dec 2026 22:22:07 GMT  
		Size: 1.5 KB (1472 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:711164783233cdfbd3ed1c7d72cfbb054e2a4fd40b4e32006bfc0098ea2a5fd1`  
		Last Modified: Tue, 08 Dec 2026 23:20:52 GMT  
		Size: 1.3 KB (1327 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5c40eccce2442a62926fd90191e2ae1c4e70845e8156cda6b8f8d7ccff5e8e76`  
		Last Modified: Tue, 08 Dec 2026 23:20:51 GMT  
		Size: 1.3 KB (1324 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4001099ed84ad517ca6efed6c1ecc1fe774f51bc09506d41eb0325a6705c411a`  
		Last Modified: Tue, 08 Dec 2026 23:20:51 GMT  
		Size: 1.3 KB (1313 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1a258c32148094b133cbd151b0d73d4743586cf46b27b9279bd0ae5044422c28`  
		Last Modified: Tue, 08 Dec 2026 23:20:51 GMT  
		Size: 1.3 KB (1317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d5b81deb054c6f58ecbe885c1365261abb3272d1d4670bcf34a0968e75f46fb5`  
		Last Modified: Tue, 08 Dec 2026 23:20:51 GMT  
		Size: 2.5 MB (2479876 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dfc062883a81d4f1dfaa31e063ad9682407e196a887d3f550b4de6487502ca6c`  
		Last Modified: Tue, 08 Dec 2026 23:20:51 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
