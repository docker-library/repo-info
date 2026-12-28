## `golang:tip-trixie`

```console
$ docker pull golang@sha256:dc183445c33a2ba08b56c59a1fa0ca943d3422739931f1e080c658a0b6a484be
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `golang:tip-trixie` - linux; amd64

```console
$ docker pull golang@sha256:da498d52fc903d5edbbd9b88417fb2781045531a9fa76214ed714441c82bff9a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **356.6 MB (356606291 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41e3c40086e742bf91a4661ef9af2702c605da48598c0f8d7dd1d2ec66059bfb`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:26:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 19:23:59 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 19:25:12 GMT
ENV GOTOOLCHAIN=local
# Mon, 28 Dec 2026 19:25:12 GMT
ENV GOPATH=/go
# Mon, 28 Dec 2026 19:25:12 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:25:12 GMT
COPY /target/ / # buildkit
# Mon, 28 Dec 2026 19:25:15 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 28 Dec 2026 19:25:15 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:698d49b613c78a19f8c2d838a0048c4fc6942f43eb91b6a85d83ed5b1696a360`  
		Last Modified: Sat, 19 Dec 2026 02:40:57 GMT  
		Size: 25.6 MB (25619242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd02494ead16a1ff24a4c73be11e5c9019b55a7e0ebf1eba25a4a363e9e48cc2`  
		Last Modified: Sat, 19 Dec 2026 03:26:42 GMT  
		Size: 68.0 MB (68012946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2bc6f51e717841813d19d3e2d2e6efd44558babbb93a8512b38598eec473311a`  
		Last Modified: Mon, 28 Dec 2026 19:25:47 GMT  
		Size: 102.6 MB (102611699 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f40e1c853e8df6641e7d8be4bd6ce5758df8650e752eb2c191105095dc8e35ec`  
		Last Modified: Mon, 28 Dec 2026 19:25:46 GMT  
		Size: 110.9 MB (110858253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33e37aab3491212fc02dd4912bb4cdd9ba9877aab9befc06356c596caada6eb4`  
		Last Modified: Mon, 28 Dec 2026 19:25:43 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:d32b78bc77741e2ccc444e940e89d4c2b14fd5638bf1d1b9a44c4ca5dd1785c7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.0 MB (10951381 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fdf8717f495b8d6dc1c988367322c8b7dcd53c3e4c7e5dffa987cc644a28bac4`

```dockerfile
```

-	Layers:
	-	`sha256:aa6d15e3d14e376c849c107d6e0f40eaa3f05de3e27d07b9505a20dc322a1254`  
		Last Modified: Mon, 28 Dec 2026 19:25:43 GMT  
		Size: 10.9 MB (10922703 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c190aa58c2854ef3905517cbe32be85fb3c45529940f07b006f87d93d9f5df34`  
		Last Modified: Mon, 28 Dec 2026 19:25:42 GMT  
		Size: 28.7 KB (28678 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-trixie` - linux; arm variant v7

```console
$ docker pull golang@sha256:fa249c535709ed8de62ea60cecb939f3d7a5f513b923f9b3f9283e536426fa65
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **312.3 MB (312262260 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fba61d37efcdaac69f60eb1782077339da97156c7c73ae3bb230263f5af1bb07`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:19 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:46:28 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 19:23:59 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 19:25:31 GMT
ENV GOTOOLCHAIN=local
# Mon, 28 Dec 2026 19:25:31 GMT
ENV GOPATH=/go
# Mon, 28 Dec 2026 19:25:31 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:25:31 GMT
COPY /target/ / # buildkit
# Mon, 28 Dec 2026 19:25:34 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 28 Dec 2026 19:25:34 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:bfb052dbbc087b43ce2db26f6b755534d2cb4d8e4f22fb868a0089e835c44bdc`  
		Last Modified: Sat, 19 Dec 2026 01:15:38 GMT  
		Size: 45.9 MB (45939620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bad013d7a23ad217b11862c624ecd47480758b2eb200a2af68dc78247309143`  
		Last Modified: Sat, 19 Dec 2026 03:19:28 GMT  
		Size: 23.6 MB (23617596 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22a07981bf765391e8ecd2d541158d255d506803a9bc057f1d0e268b1cce50b9`  
		Last Modified: Sat, 19 Dec 2026 04:46:47 GMT  
		Size: 62.9 MB (62948932 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dac4a958c36edcb5e6a4dbfb637ae12510cdfb0f8ef7742b997d40c02363d25a`  
		Last Modified: Mon, 28 Dec 2026 19:26:08 GMT  
		Size: 73.2 MB (73247213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d02aa3771c19d57d488497b6a9c2447ec36c29551406bea71711662949955a05`  
		Last Modified: Mon, 28 Dec 2026 19:26:04 GMT  
		Size: 106.5 MB (106508742 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5700795513740dd61f8f8f2b9607ab208a6cc521ef613335ce092f70a4da7df9`  
		Last Modified: Mon, 28 Dec 2026 19:26:05 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:19b5b1d29a5fe527521f6823e467e9f66a99e7ea57308b4af94b3399fcfb71c3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.7 MB (10737780 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e79dc819b6b79ad6e92655251fcefc4ce64ca6e39cc559577f66d2ae5c055022`

```dockerfile
```

-	Layers:
	-	`sha256:ea22999ec45fa21d38fa20d9e0a30e34c8ed0c835b120c8e230153a0497c357d`  
		Last Modified: Mon, 28 Dec 2026 19:26:06 GMT  
		Size: 10.7 MB (10708980 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5dceda88f6122abbcace9e913e5a2b179d6dab5958ee39482f121589721a6c10`  
		Last Modified: Mon, 28 Dec 2026 19:26:05 GMT  
		Size: 28.8 KB (28800 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-trixie` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:124142efd9f68b5972894c804ce9bdf2318059453be8b34f43697980183f51c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.4 MB (346441241 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee9cddeb4e55e2089c42cc3fe23b4b4a415619e90b1ac1b8b5a41634b98f42f1`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:36:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 19:24:09 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 19:25:04 GMT
ENV GOTOOLCHAIN=local
# Mon, 28 Dec 2026 19:25:04 GMT
ENV GOPATH=/go
# Mon, 28 Dec 2026 19:25:04 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:25:04 GMT
COPY /target/ / # buildkit
# Mon, 28 Dec 2026 19:25:07 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 28 Dec 2026 19:25:07 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e2c2db761300f1c55dbcdd255d7f1b0675889d3a1f694f96b55ebe85d5c1278`  
		Last Modified: Sat, 19 Dec 2026 02:45:12 GMT  
		Size: 25.0 MB (25008775 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:117cf2d9ddf0a3cf80855f0558d404992ce8466b932f30687c6f1c3c7bb36bad`  
		Last Modified: Sat, 19 Dec 2026 03:36:33 GMT  
		Size: 67.8 MB (67847012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0510f2a9597ef291d6818ec0b8722419d018e62df60e6621e58008c40008604f`  
		Last Modified: Mon, 28 Dec 2026 19:25:37 GMT  
		Size: 98.8 MB (98756275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58891d5f34ac3e116979a0de7bfa6ed7ed1a507e26e172c92e258f5856e6de02`  
		Last Modified: Mon, 28 Dec 2026 19:25:37 GMT  
		Size: 105.0 MB (104960956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de30d39be26e4ebbba8e5a5f4de1c34c756acd7dbe4f2538c3cb39f60303c902`  
		Last Modified: Mon, 28 Dec 2026 19:25:33 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:f52c8db6a4adceff36a3af8f08a217f9b0580594fa7481902d6577b8386b75b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.1 MB (11070610 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:24384518577cb01a2c9a566c24f0e7dcdb03b0c0af83e3ddcb6187e501edb584`

```dockerfile
```

-	Layers:
	-	`sha256:c3f8d8345f58f9355237cf6c2f5359ec2143b5ba92090f8d2ed73f324f8bc005`  
		Last Modified: Mon, 28 Dec 2026 19:25:34 GMT  
		Size: 11.0 MB (11041777 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ab7209c17ed4bc718bfb945af969bf7fcc62d95c223244b74a3595afd2988403`  
		Last Modified: Mon, 28 Dec 2026 19:25:33 GMT  
		Size: 28.8 KB (28833 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-trixie` - linux; 386

```console
$ docker pull golang@sha256:4fc147e237d84e1dc3ed804a36a71513e43d3af7eca536a717670f87815fdfb3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **357.5 MB (357530435 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fdb7455c319dad19835dd44f751b257c850bb396e0b3da28619b8d7844b0644d`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:43:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:22:45 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 19:24:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 19:25:53 GMT
ENV GOTOOLCHAIN=local
# Mon, 28 Dec 2026 19:25:53 GMT
ENV GOPATH=/go
# Mon, 28 Dec 2026 19:25:53 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:25:53 GMT
COPY /target/ / # buildkit
# Mon, 28 Dec 2026 19:25:56 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 28 Dec 2026 19:25:56 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:b5d6bc4dd9660d84d41aa36abe69b542ce5a395d0186425129a5b428b0c744f1`  
		Last Modified: Sat, 19 Dec 2026 01:16:38 GMT  
		Size: 51.0 MB (51021430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a743b25af33496813a552dc2c34c837d4c92aded9dcc24a18385679b81e44e64`  
		Last Modified: Sat, 19 Dec 2026 02:43:30 GMT  
		Size: 26.8 MB (26780356 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c0c7051ca28364f96e3f7ed12bb5bf6f42ff985fecfc07d8c082d304c3b2e1`  
		Last Modified: Sat, 19 Dec 2026 03:23:06 GMT  
		Size: 70.1 MB (70100534 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d10873ef41a6eb2d8d820ba742d26ee48b258e963e791b16338707bca88b53a`  
		Last Modified: Mon, 28 Dec 2026 19:26:26 GMT  
		Size: 101.1 MB (101051313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83ce844e1c6059426355905554cec4ccc8226b130c0c177a20cc36cd19b28fec`  
		Last Modified: Mon, 28 Dec 2026 19:26:26 GMT  
		Size: 108.6 MB (108576644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53c4858d1cb819d71dc745cba4681e07a90e7eb1bf166f18ffcedfa7c1032aa9`  
		Last Modified: Mon, 28 Dec 2026 19:26:22 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:6b1756a1e3440771f220d8372125f58f1a9ed2f8fee31e863c2e231f1b5dca4e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.9 MB (10917628 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e326e06b81916e75b8aa0ee6d431b43bb0bcc45836169c1fb1c5c3ab5fe4ee2b`

```dockerfile
```

-	Layers:
	-	`sha256:f706a928a17d5ab2d4c5e00d24dc9c29bbbbdfb2d1c15ce3e9b41436eb360578`  
		Last Modified: Mon, 28 Dec 2026 19:26:23 GMT  
		Size: 10.9 MB (10888993 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c6803e990f65040b8e627edd08313d724336b8c9e38adeaf613f76f27e25f8d7`  
		Last Modified: Mon, 28 Dec 2026 19:26:22 GMT  
		Size: 28.6 KB (28635 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-trixie` - linux; ppc64le

```console
$ docker pull golang@sha256:6a48f4951011476d32c226f97aad27a6342c0a35a38937180cabb0078edfc34d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **354.0 MB (353962054 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35c5cfd412fa1b3a7cb584cc2b88b2fb0fd91b5579a84955f98b75c3e25d576a`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 04:48:30 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 11:50:04 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 14:55:54 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 19:25:31 GMT
ENV GOTOOLCHAIN=local
# Mon, 28 Dec 2026 19:25:31 GMT
ENV GOPATH=/go
# Mon, 28 Dec 2026 19:25:31 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:25:31 GMT
COPY /target/ / # buildkit
# Mon, 28 Dec 2026 19:25:38 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 28 Dec 2026 19:25:39 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b91f841e0071f4f2ef762056db3b592084cc72120e0fa489e432107ac0cf38a`  
		Last Modified: Sat, 19 Dec 2026 04:48:53 GMT  
		Size: 27.0 MB (27004931 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5d91be04e76ff55d2063a4e5af59fcb157a6458da30c59cb1faaca8395841c3`  
		Last Modified: Sat, 19 Dec 2026 11:50:46 GMT  
		Size: 73.3 MB (73299722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45d3a8f85f62b49c7f170615a52532892015a9ed280d456afc6158fa170d2cad`  
		Last Modified: Sat, 19 Dec 2026 14:56:53 GMT  
		Size: 93.3 MB (93318047 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:421b68e938e55e60bc87e664a8eae36bce85447faff0d84e3f401a56a99cefcd`  
		Last Modified: Mon, 28 Dec 2026 19:26:39 GMT  
		Size: 107.0 MB (107026197 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1838387b9f58dc7f27f9c109f77b54c7fd15d74c459f2b870c1a39cbafb0e18b`  
		Last Modified: Mon, 28 Dec 2026 19:26:36 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:f73d8a858c228b7561a4678ac48c13b3e6394c07daf63de1840201174a5a56f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.9 MB (10944412 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc7335a4dec668b0e3982c02f1fde44080cb5be5d609e4f0ec1af0d0d100bda9`

```dockerfile
```

-	Layers:
	-	`sha256:cbc3b8a3a2159960735ea0889c15d80dc94ad0561a2deabf7d3ab679eb30b4c0`  
		Last Modified: Mon, 28 Dec 2026 19:26:36 GMT  
		Size: 10.9 MB (10915683 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:30de68876e89e10273f2217fe1ba5fe82b0fc2acd3da37bb761e8c76a8b46281`  
		Last Modified: Mon, 28 Dec 2026 19:26:36 GMT  
		Size: 28.7 KB (28729 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-trixie` - linux; riscv64

```console
$ docker pull golang@sha256:205fb829096381c7688a21cafcdfb7cb308ae32d86207e7c402f1e1ca0d7545d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **384.1 MB (384127429 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14b0f38df3792b59a8223bee738eb06915c9cb6ef9ecc010504de319e91c9343`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Fri, 27 Nov 2026 01:31:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sun, 29 Nov 2026 14:05:22 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 11 Dec 2026 07:14:49 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 05:29:48 GMT
ENV GOTOOLCHAIN=local
# Tue, 15 Dec 2026 05:29:48 GMT
ENV GOPATH=/go
# Tue, 15 Dec 2026 05:29:48 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 05:29:48 GMT
COPY /target/ / # buildkit
# Tue, 15 Dec 2026 05:30:08 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 15 Dec 2026 05:30:08 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:7e2a264f16d9da2cf2c29cfb971a35bc9c10b3f0d4b549dcc67cdd18cd01a72c`  
		Last Modified: Tue, 24 Nov 2026 03:55:41 GMT  
		Size: 47.9 MB (47895133 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb165eb7e07c013a4b9d841a7203b137b6a1f04a59aadf7c4ffec67bf25e1168`  
		Last Modified: Fri, 27 Nov 2026 01:32:46 GMT  
		Size: 25.0 MB (24980739 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d10685237f843acf6b79aac581466b2aa4b9344ab3b4974d5d4902611274f2c`  
		Last Modified: Sun, 29 Nov 2026 14:09:04 GMT  
		Size: 66.7 MB (66711939 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e6dd2c1a81e0b108dde9c0db4b406f8a95bf42917e4874c978bbe58087ece9d`  
		Last Modified: Fri, 11 Dec 2026 07:23:38 GMT  
		Size: 137.6 MB (137602002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d3d2b245949c3e8481a00ae7b8ab6134798c8b086ff0dc41cd5661b75da5026`  
		Last Modified: Tue, 15 Dec 2026 05:37:28 GMT  
		Size: 106.9 MB (106937458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae394a35f7d82bc8d50480cf265b83285edd07fab8b8004192511d8ba09d088e`  
		Last Modified: Tue, 15 Dec 2026 05:37:10 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:f6347d7b9b6549f964806333134629a3ace78099fffd0ddd209c2ab3256da328
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.9 MB (10885567 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b99c2750bbb5b6807e4040b4a08432685d2c8cf26bd2d134e5f0dd7c67f3b0b`

```dockerfile
```

-	Layers:
	-	`sha256:92008b91967d73c38717c9c55f37103b7804c6017ab97a9fdf2b230fc29d9cd0`  
		Last Modified: Tue, 15 Dec 2026 05:37:13 GMT  
		Size: 10.9 MB (10856831 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:07fb2266856070334d038813b6bbd80fa5fe98e2cb3f644d4421602a200dbfa7`  
		Last Modified: Tue, 15 Dec 2026 05:37:10 GMT  
		Size: 28.7 KB (28736 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-trixie` - linux; s390x

```console
$ docker pull golang@sha256:078095c243ca4a72d32cb75c7b5a1b381c467b45de70dc7ff11854f82a3aba19
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **331.1 MB (331146666 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:376f673658b4f4a9fea36dc0d83f591921de5183cc7b977c12ebfd2df9f9b47d`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:21:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:24:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:11:15 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 19:24:50 GMT
ENV GOTOOLCHAIN=local
# Mon, 28 Dec 2026 19:24:50 GMT
ENV GOPATH=/go
# Mon, 28 Dec 2026 19:24:50 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:24:50 GMT
COPY /target/ / # buildkit
# Mon, 28 Dec 2026 19:24:52 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 28 Dec 2026 19:24:52 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:3d0a3b938dbde42d53c7398f89cef5fd98fb2322448babf9dd2500842137b4b4`  
		Last Modified: Sat, 19 Dec 2026 01:22:08 GMT  
		Size: 49.6 MB (49571706 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d3c226d70393b27f6645bcd4415cb8fb0112c6bf87e83f479d5366bf866df94`  
		Last Modified: Sat, 19 Dec 2026 03:22:15 GMT  
		Size: 26.8 MB (26789314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afa7adef7061ab378d244e9882b0333faebc203ef41594bf8a008770c37d7fa0`  
		Last Modified: Sat, 19 Dec 2026 04:24:38 GMT  
		Size: 68.9 MB (68864385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:923aeee11ec952900a0f01009b9db0ef2ea130183c7df22dd114905f1f8ed986`  
		Last Modified: Sat, 19 Dec 2026 05:11:55 GMT  
		Size: 76.4 MB (76424150 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d635672ae16f4d34904c2febd60ec968c1a9f43b0d45a77dd053175d5bfd6c6`  
		Last Modified: Mon, 28 Dec 2026 19:25:33 GMT  
		Size: 109.5 MB (109496952 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9409371a45f0674f71c50e3c7eb9fdafbe9a0b2d4d6381d424206e5099c16005`  
		Last Modified: Mon, 28 Dec 2026 19:25:31 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:6366d55169d1b28e85c7bb58b15bdc1f5c7602534d7490cf12a55a7fede63c44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.8 MB (10753749 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:043cd0c4bdfda7d97996b205b928e1155ab9be1ade78fcdbbf99adcd9bcb56ea`

```dockerfile
```

-	Layers:
	-	`sha256:f5483e4f5ec77eef2e06d42b2c8581ed7ce1a32d01b747df8d0f3dff7969ea5f`  
		Last Modified: Mon, 28 Dec 2026 19:25:31 GMT  
		Size: 10.7 MB (10725076 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3998f273c25064b9dbad63782c951f169a18bc059cde622ded34f23a73a23dc2`  
		Last Modified: Mon, 28 Dec 2026 19:25:31 GMT  
		Size: 28.7 KB (28673 bytes)  
		MIME: application/vnd.in-toto+json
