## `golang:tip-20261206-bookworm`

```console
$ docker pull golang@sha256:72ff9239c5082223e56905c06174953743fb5d089d17c169920bcf4a49707951
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 10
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

### `golang:tip-20261206-bookworm` - linux; amd64

```console
$ docker pull golang@sha256:35baa8917f8fe6460e2b49a7ac6804c50e9b5312c3b27c88df0e37026e66c226
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **339.2 MB (339168831 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee44f72c31ab6af79b7e3b8563aa33554957efb72ee57a2fe887740553b493c8`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:20:44 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:22:23 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:23:39 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:23:39 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:23:39 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:23:39 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:23:42 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:23:42 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdae095a5e1967682906bd4de72089b39695c9f840e0639c2cae2c959288ec67`  
		Last Modified: Tue, 24 Nov 2026 04:39:23 GMT  
		Size: 23.9 MB (23873253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db1d5603818e4025d8c8e4b5578914535e7e3466d860768e69f957f49fc5fac8`  
		Last Modified: Tue, 24 Nov 2026 05:21:02 GMT  
		Size: 64.4 MB (64432507 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9524498db881043bd27bb82f12b44542e4bc8290d8232a8b978aa30a326062f`  
		Last Modified: Tue, 08 Dec 2026 18:24:09 GMT  
		Size: 92.8 MB (92758153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e502abc33173d628bbf8c2a0616b0e31eb64ee22c0fafd67e6de7a14a2f96d7`  
		Last Modified: Tue, 08 Dec 2026 18:23:47 GMT  
		Size: 109.6 MB (109578381 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e75fde8addea34f24036f8830aab120462703aca08e58b4d75cb702d784bc42`  
		Last Modified: Tue, 08 Dec 2026 18:24:07 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261206-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:6edfed91fd9259cfdab96f7f0f50d6746f90cf19daccfbf21a4ef5ef97f089e8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.5 MB (10521694 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1894cebaf99de3dae2248216050031079dc8681ddf0b4638e95e37f09d42096c`

```dockerfile
```

-	Layers:
	-	`sha256:e4bca07c881cbaa938cab5a8e7e0502dd7c4e1f40f2755f89c226ea44d4d044b`  
		Last Modified: Tue, 08 Dec 2026 18:24:08 GMT  
		Size: 10.5 MB (10493599 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bf69a207bed9a612c935ac8b9ab463bb5a7749639c5b67efe1cdca0a50f76e27`  
		Last Modified: Tue, 08 Dec 2026 18:24:07 GMT  
		Size: 28.1 KB (28095 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261206-bookworm` - linux; arm variant v7

```console
$ docker pull golang@sha256:1d3025323e8422d03dbd61bea44b9294f66b710034644d680427585790571690
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **297.6 MB (297646621 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2a5537172072ba673137b998afeb4a6592b3e00bfa933dc7bca32284db969337`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 05:15:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 06:41:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:24:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:25:59 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:25:59 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:25:59 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:25:59 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:26:02 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:26:02 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:bf46e8a44ab51f3c808ab48aaf11399ad2da7d0966cd41620337234ab118fa7f`  
		Last Modified: Tue, 24 Nov 2026 03:39:44 GMT  
		Size: 44.2 MB (44223203 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfd6ac0d814892f590af7533060e7d411f4b069b41846d6b77643c1ec671212d`  
		Last Modified: Tue, 24 Nov 2026 05:16:06 GMT  
		Size: 21.8 MB (21769445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22aecb817db0f9e40c6e19edcff5610744501481756bfd0fbc3b3cfe54d407ef`  
		Last Modified: Tue, 24 Nov 2026 06:42:14 GMT  
		Size: 59.7 MB (59697363 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57761846581ab98a67b5a3db9740d844a6136ad9b09dd147daad74afadae4443`  
		Last Modified: Tue, 08 Dec 2026 18:26:27 GMT  
		Size: 66.6 MB (66622114 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82eb6dc378be74fb3ee31838745f6c9effc3c6ff851a9dc75b0cfba0b5e38ed3`  
		Last Modified: Tue, 08 Dec 2026 18:25:13 GMT  
		Size: 105.3 MB (105334338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5fbdbad7a002b0bb7796f540c5d71e96fc6d4c3de50bd9cea362b4d10a8cc936`  
		Last Modified: Tue, 08 Dec 2026 18:26:25 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261206-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:0700e54b6d85235eed3fccf2fe3ef221f4fea4530b9dbbf23d3173ffc1672f09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.3 MB (10328500 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a81609926e58cfcb5ab538b6c5bd158388bd9db65ec2471d11fc15a54461e584`

```dockerfile
```

-	Layers:
	-	`sha256:e5da5bd73d3e94e83d5ae0c6b7d6d03a1744cd59c0faaa69f0a7868740690778`  
		Last Modified: Tue, 08 Dec 2026 18:26:25 GMT  
		Size: 10.3 MB (10300293 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:318f72d86dedc9d30310f4307cf57c0f8fc12f7d8e0cd2e5c632cdba97b3bcf6`  
		Last Modified: Tue, 08 Dec 2026 18:26:25 GMT  
		Size: 28.2 KB (28207 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261206-bookworm` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:c7140b59459d5b5c011c5866b8f1836299047aad7c0087de911e16a396ecc450
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **333.5 MB (333481408 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c37a97390c4df0f07192ce97552bb4c4487612aa5ca7e16caba55678c328ec56`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:43:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:32:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:24:59 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:25:58 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:25:58 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:25:58 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:25:58 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:26:02 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:26:02 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41e80db409d5b905f3c0d8228a2f82637b923bf2af30b11e87cb3b42e5e070d7`  
		Last Modified: Tue, 24 Nov 2026 04:43:36 GMT  
		Size: 23.4 MB (23440379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c4d528de4b5383d96c1d03b858675d089f6dffcb1103cda3766265f17482fda`  
		Last Modified: Tue, 24 Nov 2026 05:32:20 GMT  
		Size: 64.5 MB (64528539 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb17b9dd89a4973f93785b80cb89db2216860c1c26d654ec0e48663da847201a`  
		Last Modified: Tue, 08 Dec 2026 18:26:29 GMT  
		Size: 93.2 MB (93242063 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7d7e95d5f7c69b145d1ad48ec4385e5c7c407e1e0ffa277715804db8ad9b897`  
		Last Modified: Tue, 08 Dec 2026 18:26:16 GMT  
		Size: 103.9 MB (103858008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5fbdbad7a002b0bb7796f540c5d71e96fc6d4c3de50bd9cea362b4d10a8cc936`  
		Last Modified: Tue, 08 Dec 2026 18:26:25 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261206-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:83437023e8d5a19dd8221bc9fe34e1bb3b1e0257eda373e903a8b9da63f6ab86
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 MB (10550452 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09270c7d5e483b8ba1cabfd15c2277c92c27c61475978a75c6e8d9a85c8a097a`

```dockerfile
```

-	Layers:
	-	`sha256:e7818faf4707eb8610e25725c7dcbf2bb8ee35b059353908170a8eff6a88d561`  
		Last Modified: Tue, 08 Dec 2026 18:26:27 GMT  
		Size: 10.5 MB (10522221 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca3a6686dd9010868b7574df4d83879aafaf31b5c1bd44b2dad1466bfbbc5699`  
		Last Modified: Tue, 08 Dec 2026 18:26:27 GMT  
		Size: 28.2 KB (28231 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261206-bookworm` - linux; 386

```console
$ docker pull golang@sha256:e90fb16382129b477281ad9ce895349006bee676fc0c3e781a87e7386b9b9e9d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **338.0 MB (337991762 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:29e9ea89daebc154249da8e639b672d6e5a16eb9ed6c11d94b4a5f249acf24ca`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:41:03 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:24:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:23:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:25:19 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:25:19 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:25:19 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:25:19 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:25:21 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:25:21 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:09060430fb43c1c139cc1889a4b8e7bb0d465c2c692e898e363029cce671f6ce`  
		Last Modified: Tue, 24 Nov 2026 03:39:50 GMT  
		Size: 49.5 MB (49515532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88783f32aad09b5608dad8e3ae3a279d819927fdfd70306f643bde0f0d4fee0c`  
		Last Modified: Tue, 24 Nov 2026 04:41:12 GMT  
		Size: 24.7 MB (24703788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76dab45eed6abc8d2bffa7ecbd77476aa63bebb9085d90a9465823b63c72419c`  
		Last Modified: Tue, 24 Nov 2026 05:24:37 GMT  
		Size: 66.3 MB (66278926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b83e8084860e457acdccaa0578a7cf7c682a1d4bdffd8d60b7061083dce13137`  
		Last Modified: Tue, 08 Dec 2026 18:25:46 GMT  
		Size: 90.2 MB (90179743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e498f448ba586635732ffd10c458b228a762814dbf5b74186b524f45bc53ea9`  
		Last Modified: Tue, 08 Dec 2026 18:25:11 GMT  
		Size: 107.3 MB (107313615 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48917e7916199a173973454229ed7f377677de2b0d1ea588e3113e01000b758d`  
		Last Modified: Tue, 08 Dec 2026 18:25:44 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261206-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:e5c1bc4fd513fb10ad0f54fb9906e201c89eef486a20a0625356070594a39b7f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.5 MB (10501245 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:24a1ef262bf60014465459f15c044def7045810eb19b6f342b9c7b865e90e66e`

```dockerfile
```

-	Layers:
	-	`sha256:e48d2f40083cd53ea786bcddeb23ba693a1070b5f4cea291f47e7c1a3046723b`  
		Last Modified: Tue, 08 Dec 2026 18:25:44 GMT  
		Size: 10.5 MB (10473183 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:11c382671ec1dc5d5c083eb73f8761682772b956b2a8d405205244dd459c313a`  
		Last Modified: Tue, 08 Dec 2026 18:25:44 GMT  
		Size: 28.1 KB (28062 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261206-bookworm` - linux; ppc64le

```console
$ docker pull golang@sha256:3c16ed08af61adca63fd1879498fb36c10e6a31e6f16e42ff5ec34999f97452b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **351.7 MB (351725593 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:23c389a8e4793e61787be4426e59553bcd646e035d828341e85803c4c34852cb`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 06:50:38 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 14:03:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:29:05 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:42:34 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:42:34 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:42:34 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:42:34 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:42:41 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:42:41 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b7ed8c49f58d7cef751e5a8d933be1e5cbede20189d3feec192fcca8c63783a`  
		Last Modified: Tue, 24 Nov 2026 06:51:01 GMT  
		Size: 25.5 MB (25515180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f8a075a611c950b5418ef5c183f5c32939050bc2f1b43d9f568986900fa9b4b`  
		Last Modified: Tue, 24 Nov 2026 14:03:43 GMT  
		Size: 69.9 MB (69899368 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:913a7ae642c2af185428f3382c18f505293dbd298a8002a5053dd4fc2235e248`  
		Last Modified: Tue, 08 Dec 2026 18:30:13 GMT  
		Size: 98.0 MB (98037881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05167dbe0af359c3a8fa793379c0b003bae957caa864f34a53ae4506f783bcd2`  
		Last Modified: Tue, 08 Dec 2026 18:43:40 GMT  
		Size: 105.9 MB (105904502 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6b3cfb330cb668c15db95440508e4c47cf032d589be604ac201e0413ae48a2a`  
		Last Modified: Tue, 08 Dec 2026 18:43:37 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261206-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:88545283c73b4c88f6af5ed180e5b2a674c0eaa00d837f8a62df7b69cca3f391
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.5 MB (10494847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3261926d114642032fe5b421d7c1006f9107ee1298fc765dd675e818cc39f1bc`

```dockerfile
```

-	Layers:
	-	`sha256:61adadd4e82bf9199865d1ed69612d70115bed6bd3ca1533ec735227e83a41ae`  
		Last Modified: Tue, 08 Dec 2026 18:43:37 GMT  
		Size: 10.5 MB (10466880 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d42e247599a11aead4fae6dcb115e6cdfabc99b98fec087b0ed9aea3fe70daa4`  
		Last Modified: Tue, 08 Dec 2026 18:43:37 GMT  
		Size: 28.0 KB (27967 bytes)  
		MIME: application/vnd.in-toto+json
