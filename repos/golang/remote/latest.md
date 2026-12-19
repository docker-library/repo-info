## `golang:latest`

```console
$ docker pull golang@sha256:6d027efad34ec364b07fab03a7e27202f8be911509c6145fd7c35cdc5f251f3c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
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
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `golang:latest` - linux; amd64

```console
$ docker pull golang@sha256:187ee4553ae5186379f8d809ee20c9d2936de4d3054a5deedc189ec6128be5f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **317.1 MB (317055827 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78748f114251b305afbb014c6977d5b411f88cdc53431f43f2aca29c6aaa093a`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:26:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:15:16 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:15:11 GMT
ENV GOLANG_VERSION=1.27.5
# Sat, 19 Dec 2026 04:15:11 GMT
ENV GOTOOLCHAIN=local
# Sat, 19 Dec 2026 04:15:11 GMT
ENV GOPATH=/go
# Sat, 19 Dec 2026 04:15:11 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 04:15:11 GMT
COPY /target/ / # buildkit
# Sat, 19 Dec 2026 04:15:17 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Sat, 19 Dec 2026 04:15:17 GMT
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
	-	`sha256:a77ffc89b04d40ee726adf82bcd567d10582fca827895f83b20bda61043c4ae7`  
		Last Modified: Sat, 19 Dec 2026 04:15:43 GMT  
		Size: 102.6 MB (102611776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:690722e8f1df5048295007d73ea58a54f9aa14d3b57620d0c399b4aea0e5ad19`  
		Last Modified: Tue, 08 Dec 2026 18:11:54 GMT  
		Size: 71.3 MB (71307713 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cdf38d627640c20e133241e66e3bf4306c202a31851311a76bad7dda55e773d`  
		Last Modified: Sat, 19 Dec 2026 04:15:40 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:latest` - unknown; unknown

```console
$ docker pull golang@sha256:6992766845112f3d6b1ee866011c67a76474f86432bf3cba4c625168b09a6cdf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.9 MB (10940849 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f31f6af883e579b7948f3c5d70c4cdd9070d4924a61783bb6dd57e8459aea226`

```dockerfile
```

-	Layers:
	-	`sha256:ba19fa6df28a058aed95dc50c366c48ec3002ebb5952faeda57e1794411e2a95`  
		Last Modified: Sat, 19 Dec 2026 04:15:41 GMT  
		Size: 10.9 MB (10912478 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9a1f69a0594d962df99b512901f4bf39060ca865eea77d3a0e9c18d8fef77582`  
		Last Modified: Sat, 19 Dec 2026 04:15:40 GMT  
		Size: 28.4 KB (28371 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:latest` - linux; arm variant v7

```console
$ docker pull golang@sha256:52ad568791e8dfba7bb2c089dc8fc8500ee800d694221e905c5934a625bee44d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **281.3 MB (281269268 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:75b81db2c4cb6605f980ffab5d1168ade3905edc29ab17c144a0fbc0ad09b7e4`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 05:16:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 06:42:10 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Tue, 08 Dec 2026 18:09:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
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
# Tue, 08 Dec 2026 18:09:22 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:09:22 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:dfa0232b027632cfcd6c75af294b9fb093493d5e9bedb208e40bbda0d946291d`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 45.8 MB (45838797 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a206e093b7d6b9756ce6436106bd63bfb623d6bd0cde12e4a8b4c232298b048d`  
		Last Modified: Tue, 24 Nov 2026 05:16:21 GMT  
		Size: 23.7 MB (23657477 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8301dea1564c32e919589729d3a99d246c0e513c2f4ce53d05c49a87fcba793e`  
		Last Modified: Tue, 24 Nov 2026 06:42:28 GMT  
		Size: 62.8 MB (62752711 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4434bc6df09ca2f00fa4cc1518abbc378394927e6713e8ca2b896778230be56`  
		Last Modified: Tue, 08 Dec 2026 18:09:46 GMT  
		Size: 79.2 MB (79200486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ab1b16b7ce700d88e00cf2de6e1615fb85096a45e14844432f05fdb0d32a09a`  
		Last Modified: Tue, 08 Dec 2026 18:09:36 GMT  
		Size: 69.8 MB (69819640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebf42dd59a82066a848fac08b17f174eacdcb9099997aaac2363bf591744dc00`  
		Last Modified: Tue, 08 Dec 2026 18:09:44 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:latest` - unknown; unknown

```console
$ docker pull golang@sha256:edac91ffb25974d79efd4220cec9b88f30f7566f499bd9a066ccc4921fd151b0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 MB (10611555 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f47b2bdf5851c355e4a52b3526db67a6daf9a44e1777be3bc166c6c5e6757ab`

```dockerfile
```

-	Layers:
	-	`sha256:6b8655ec158c8812955f730c96c9dd3f127b2f755f37b1926dbcd4527eb108a8`  
		Last Modified: Tue, 08 Dec 2026 18:09:44 GMT  
		Size: 10.6 MB (10583050 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d8f3d1ee2f8fa1eb57a45dbc6ef1285528e3f39e11072dae7711380a884433bd`  
		Last Modified: Tue, 08 Dec 2026 18:09:44 GMT  
		Size: 28.5 KB (28505 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:latest` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:18472be64fa41bf765d64a23f6e4098f52cc60f10bfb9e17fd217a08010a58ae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **309.3 MB (309349651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f727b569a2c41306beb7f7313bccdbefa3d72873b67a21404a63de5ede4cb07`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:36:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:17:17 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:17:09 GMT
ENV GOLANG_VERSION=1.27.5
# Sat, 19 Dec 2026 04:17:09 GMT
ENV GOTOOLCHAIN=local
# Sat, 19 Dec 2026 04:17:09 GMT
ENV GOPATH=/go
# Sat, 19 Dec 2026 04:17:09 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 04:17:09 GMT
COPY /target/ / # buildkit
# Sat, 19 Dec 2026 04:17:18 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Sat, 19 Dec 2026 04:17:18 GMT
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
	-	`sha256:56184114d365733f59d12d6016195c8910bffbe02a7950c50baa1d72144dcd77`  
		Last Modified: Sat, 19 Dec 2026 04:17:45 GMT  
		Size: 98.8 MB (98756192 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aaea1a0a974c5e19d53ec377804f10ddc918cd382c52d925b3e8da583dacfdb7`  
		Last Modified: Tue, 08 Dec 2026 18:12:32 GMT  
		Size: 67.9 MB (67869450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b50d832b3ee3581e6d5cd63965c39a0f68a494c507e4b0c2da057f3c6dd02e88`  
		Last Modified: Sat, 19 Dec 2026 04:17:42 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:latest` - unknown; unknown

```console
$ docker pull golang@sha256:0943e1b22047695b2524ea53e6feaba2fec238b1acedf1cff606bb5c62538f2a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.1 MB (11060149 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35e061a08d44a0424160d8bace055fc6661539ba967f657f5b6b03dc8796ea4e`

```dockerfile
```

-	Layers:
	-	`sha256:6708d778ceb036324771a274a4569862503bbadfae704b1a6e2d3c699ab8e585`  
		Last Modified: Sat, 19 Dec 2026 04:17:43 GMT  
		Size: 11.0 MB (11031600 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bd56e06c0546ddd3dacfa4f88cb4f2ab67dbfd5f870ee0dc13f12d903a76ce01`  
		Last Modified: Sat, 19 Dec 2026 04:17:43 GMT  
		Size: 28.5 KB (28549 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:latest` - linux; 386

```console
$ docker pull golang@sha256:949d9970dc354f08e00820532192d1eefe6f985066d27880d6d3851faa56962c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **318.5 MB (318450721 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ce1d3f00ad46b729918b813e82fa16809fca8c6d746430e1d7f6da6ae0dc07d`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:43:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:22:45 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:15:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:15:15 GMT
ENV GOLANG_VERSION=1.27.5
# Sat, 19 Dec 2026 04:15:15 GMT
ENV GOTOOLCHAIN=local
# Sat, 19 Dec 2026 04:15:15 GMT
ENV GOPATH=/go
# Sat, 19 Dec 2026 04:15:15 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 04:15:15 GMT
COPY /target/ / # buildkit
# Sat, 19 Dec 2026 04:15:22 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Sat, 19 Dec 2026 04:15:22 GMT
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
	-	`sha256:e16f678c02f6425136c465fc522139c95a0973f6056697f7fb2c78c16e349972`  
		Last Modified: Sat, 19 Dec 2026 04:15:50 GMT  
		Size: 101.1 MB (101051559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06608488adf0d2ad22b17ec59193ec09c2f72243b85395b530164b75dfd050a8`  
		Last Modified: Tue, 08 Dec 2026 18:09:17 GMT  
		Size: 69.5 MB (69496684 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35809b21d06f5dab868e9391b393779fe200666de768850917e4744062bac2b0`  
		Last Modified: Sat, 19 Dec 2026 04:15:48 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:latest` - unknown; unknown

```console
$ docker pull golang@sha256:fecd65730e8a42e9c910a6aae3dbe6048b46f3a583e242139dfada5b8857f6c7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.9 MB (10907083 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95f9e60d3f24b6b87846fe5f33201cfb5bc89ee7f251fe8570513b299ca376b4`

```dockerfile
```

-	Layers:
	-	`sha256:f5b8a485167ac04b12a53000e4fefec577a5ad65a552c43e051d87d7f6b2022b`  
		Last Modified: Sat, 19 Dec 2026 04:15:48 GMT  
		Size: 10.9 MB (10878768 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f9d192ef7c9e483bfdb957991b039a1d8d99cbb1b9bf46111dfda90d8fa6a815`  
		Last Modified: Sat, 19 Dec 2026 04:15:47 GMT  
		Size: 28.3 KB (28315 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:latest` - linux; ppc64le

```console
$ docker pull golang@sha256:679f53e1b43e7bea270811e647db970eec682a6ee16bdb7e7142b343c26e06da
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.7 MB (322685714 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d8bea5f2de435ffdc6503989702bd1ed1ab84484b1a37f99be8d837b10191ea`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 06:52:44 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 14:04:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Tue, 08 Dec 2026 18:29:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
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
# Tue, 08 Dec 2026 18:29:11 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:29:11 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97f511b5b325c69d6a4a96a572a778958b1386314d7c6a837c0a1d614395b62b`  
		Last Modified: Tue, 24 Nov 2026 06:53:10 GMT  
		Size: 27.0 MB (27042631 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fb0c5e858e334a1201fd045983093765bfba0cfd88b8f8f40614e0937845326`  
		Last Modified: Tue, 24 Nov 2026 14:05:39 GMT  
		Size: 73.1 MB (73087385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fb5d01ca9cc56854a862bb0359026e65160ea724c363269ac15ad84e99eab5f`  
		Last Modified: Tue, 08 Dec 2026 18:30:12 GMT  
		Size: 100.7 MB (100680658 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79bba621edd335231d242a0d9bdc31183d4b2161e7825c9f050dabff40abc23f`  
		Last Modified: Tue, 08 Dec 2026 18:30:12 GMT  
		Size: 68.6 MB (68645037 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e59a4bd5c78083ab5366d2ec448bda6146422761cc7bd4ca629252b97cde7986`  
		Last Modified: Tue, 08 Dec 2026 18:30:08 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:latest` - unknown; unknown

```console
$ docker pull golang@sha256:fe46d21c403a9497d30950dd758d1d853aa6058324192d741da70a023a6c0900
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.8 MB (10811376 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53e8d596c1b1dfa95f038f772c75506719b9aa5995acf36056240f0a7e00705b`

```dockerfile
```

-	Layers:
	-	`sha256:c5f59a7d5fb5687ac3ad09698bc8307fa386c2e510a2173fb691b2ae04d67d93`  
		Last Modified: Tue, 08 Dec 2026 18:30:09 GMT  
		Size: 10.8 MB (10782933 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7e1e700a6586365b34a39227565d82ac29ac6b10342b9926fea92e97c6c27016`  
		Last Modified: Tue, 08 Dec 2026 18:30:08 GMT  
		Size: 28.4 KB (28443 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:latest` - linux; riscv64

```console
$ docker pull golang@sha256:49bdeb008c43104d4aa1623d6aa28dcc1ddab8d5ff925324f9781a4e41e86d1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.5 MB (346522239 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a338593e84ade2677c72108165e4b510ceef96b8754c07a9610608003222b613`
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
# Fri, 11 Dec 2026 07:14:27 GMT
ENV GOLANG_VERSION=1.27.5
# Fri, 11 Dec 2026 07:14:27 GMT
ENV GOTOOLCHAIN=local
# Fri, 11 Dec 2026 07:14:27 GMT
ENV GOPATH=/go
# Fri, 11 Dec 2026 07:14:27 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 07:14:27 GMT
COPY /target/ / # buildkit
# Fri, 11 Dec 2026 07:15:06 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Fri, 11 Dec 2026 07:15:06 GMT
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
	-	`sha256:17d21ab89b72fa31374e50d4101138108c3c772f7a630663d0cd8f49615d135e`  
		Last Modified: Fri, 11 Dec 2026 07:23:28 GMT  
		Size: 69.3 MB (69332267 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6e52570f9e1ed62388b5254e868653d93b6f2dc400da5efa7ecdf0ad61d18c6`  
		Last Modified: Fri, 11 Dec 2026 07:23:06 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:latest` - unknown; unknown

```console
$ docker pull golang@sha256:0698f021a05a3c68cab647d6108d468335040e40e8052fc25c2263c268722527
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.9 MB (10885205 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b42f05f9466a2c432dd7febb2081597212b8f7fb7faef81b303d2fa91ceaa20d`

```dockerfile
```

-	Layers:
	-	`sha256:a6075bddfeb33195fc754f0769b206d17325853d812ed32b92c19e775f680105`  
		Last Modified: Fri, 11 Dec 2026 07:23:10 GMT  
		Size: 10.9 MB (10856762 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d105cd3ca892f2f4725985d9f6a1f722e8b915232e7e8ce7811300cc9a12c590`  
		Last Modified: Fri, 11 Dec 2026 07:23:05 GMT  
		Size: 28.4 KB (28443 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:latest` - linux; s390x

```console
$ docker pull golang@sha256:38284ed19b347aadb0aa7f00a2beb2b9d1fb3ffd876fc2846f0e71295dac7d04
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **297.7 MB (297708835 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f72f0d979af98fb9434a8b7570ff8835e5208aa2848d7fcdf2f9902c8072600e`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:53:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:41:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Tue, 08 Dec 2026 18:16:01 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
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
# Tue, 08 Dec 2026 18:16:04 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:16:04 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:e99295c5b1d848573a03490220a471f79f26f0d941445a1a1aafd0b9580e414f`  
		Last Modified: Tue, 24 Nov 2026 03:39:40 GMT  
		Size: 49.5 MB (49482692 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff3f4ce2bcba42a9f49e1dce7fbd9adaa01993b467a604f99739eb8a2c8ef380`  
		Last Modified: Tue, 24 Nov 2026 04:53:37 GMT  
		Size: 26.8 MB (26829608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b882c152e55bcff64f0d4b9871cc103b5a85e1de8b9ff0bc0015cf9263213ba7`  
		Last Modified: Tue, 24 Nov 2026 05:42:22 GMT  
		Size: 68.7 MB (68663169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eeff94ac52bbb76968bbc66aaa5f8f9bc3898b1fcf26c136336f97cf3ffe925c`  
		Last Modified: Tue, 08 Dec 2026 18:16:44 GMT  
		Size: 82.3 MB (82283348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4cc8796fdfe09b0348c732265bac72778fbf489510d814857d173d8ddc025de3`  
		Last Modified: Tue, 08 Dec 2026 18:16:44 GMT  
		Size: 70.4 MB (70449860 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfabdd655f7dacdc871e1ac457fa95cc02aa1178e08bddf34fa3bbc1164fc304`  
		Last Modified: Tue, 08 Dec 2026 18:16:42 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:latest` - unknown; unknown

```console
$ docker pull golang@sha256:5e3a5f66b40d23dc8c9028f3af2da73a3134050358525d7473c9692dd4258f1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 MB (10626390 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86d977651b1da48eea07be5c775c8d1a8a06a89e6aca9f15e0a27165ba707570`

```dockerfile
```

-	Layers:
	-	`sha256:8561cd4307612bd3a84b06d6a5200816183014d1a818c8811069d93cb37d158a`  
		Last Modified: Tue, 08 Dec 2026 18:16:42 GMT  
		Size: 10.6 MB (10598023 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7b553b61fe255499aaac1dc241572a2d41ce8f85929c89a4148e52fc0ad0ba97`  
		Last Modified: Tue, 08 Dec 2026 18:16:42 GMT  
		Size: 28.4 KB (28367 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:latest` - windows version 10.0.26100.34034; amd64

```console
$ docker pull golang@sha256:19d844a194966498a3054bb7c6dc57ab624a57969f105fe7e03f0b5560d0d47f
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2535534807 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35f0e2925dc4092a660fee1b1041c9a9982076e2fd22875a55d8acd24ba673aa`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 00:35:40 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:42:56 GMT
ENV GIT_VERSION=2.56.1
# Fri, 11 Dec 2026 00:42:57 GMT
ENV GIT_TAG=v2.56.1.windows.1
# Fri, 11 Dec 2026 00:42:57 GMT
ENV GIT_DOWNLOAD_URL=https://github.com/git-for-windows/git/releases/download/v2.56.1.windows.1/MinGit-2.56.1-64-bit.zip
# Fri, 11 Dec 2026 00:42:58 GMT
ENV GIT_DOWNLOAD_SHA256=4a92850b6e917da4fd010669b614b55dccf5b0ec333a534cc4be4700dfefdafd
# Fri, 11 Dec 2026 00:43:12 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:GIT_DOWNLOAD_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:GIT_DOWNLOAD_URL -OutFile 'git.zip'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:GIT_DOWNLOAD_SHA256); 	if ((Get-FileHash git.zip -Algorithm sha256).Hash -ne $env:GIT_DOWNLOAD_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive -Path git.zip -DestinationPath C:\git\.; 		Write-Host 'Removing ...'; 	Remove-Item git.zip -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\git\cmd;C:\git\ucrt64\bin;C:\git\usr\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("git version") ...'; 	git version; 		Write-Host 'Complete.';
# Fri, 11 Dec 2026 00:43:13 GMT
ENV GOPATH=C:\go
# Fri, 11 Dec 2026 00:43:18 GMT
RUN $newPath = ('{0}\bin;C:\Program Files\Go\bin;{1}' -f $env:GOPATH, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Fri, 11 Dec 2026 00:43:19 GMT
ENV GOLANG_VERSION=1.27.5
# Fri, 11 Dec 2026 00:44:44 GMT
RUN $url = 'https://dl.google.com/go/go1.27.5.windows-amd64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'go.zip'; 		$sha256 = 'd32fac0b088b92c35df5c230fd5e8a71f3b68c5196c5c53dd349cbcb989e1847'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash go.zip -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive go.zip -DestinationPath C:\; 		Write-Host 'Moving ...'; 	Move-Item -Path C:\go -Destination 'C:\Program Files\Go'; 		Write-Host 'Removing ...'; 	Remove-Item go.zip -Force; 		Write-Host 'Verifying install ("go version") ...'; 	go version; 		Write-Host 'Complete.';
# Fri, 11 Dec 2026 00:44:46 GMT
WORKDIR C:\go
```

-	Layers:
	-	`sha256:0938cf51b672b81c9804d1d5f0c57031c931f41b279270e84820c63642d6a3bd`  
		Last Modified: Tue, 10 Feb 2026 18:56:17 GMT  
		Size: 1.5 GB (1523059351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:afaa0cf733bbf0f56db97f47c2740231c9f99d7656a0032313ea07650747bc3d`  
		Last Modified: Thu, 10 Dec 2026 19:04:04 GMT  
		Size: 894.8 MB (894809857 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9fd060538f87f2f296af8725e9f64d9d356f5cab0ed42fffab29612a54e053b5`  
		Last Modified: Fri, 11 Dec 2026 00:36:50 GMT  
		Size: 1.3 KB (1318 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5dc80f612935dfd9cbf18bd87345204a3dad1f8a9ad59ba784194bd89555f5ef`  
		Last Modified: Fri, 11 Dec 2026 00:44:58 GMT  
		Size: 1.3 KB (1257 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6ca50dd77fc74fa4550f393cbfd60200b43ebcbbf0ff20b7b2b24690257ba86a`  
		Last Modified: Fri, 11 Dec 2026 00:44:57 GMT  
		Size: 1.3 KB (1310 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:519bd63e81c77372207231300b2df00abcc0c51091f0ce3ace63823d22e09bed`  
		Last Modified: Fri, 11 Dec 2026 00:44:57 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2e26303484d31708f43c756d7baf81933fe7b8b46aaa22a02e238bd2fb885f0b`  
		Last Modified: Fri, 11 Dec 2026 00:44:56 GMT  
		Size: 1.3 KB (1260 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7cc911a40a5ad66f2cf135d639a1362db83f1553ee3173aa3ee12bf20f5d2fdd`  
		Last Modified: Fri, 11 Dec 2026 00:45:01 GMT  
		Size: 43.3 MB (43348201 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6fd7312bbd7bb5f85a372b4c97bf77899b38d90b127e37dbd310c40861fc8251`  
		Last Modified: Fri, 11 Dec 2026 00:44:55 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:75dfb1105170ea43c9112c79e1c043674a83c4438aacd3eb868363d2799d8723`  
		Last Modified: Fri, 11 Dec 2026 00:44:55 GMT  
		Size: 342.6 KB (342555 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e789e962e74d9594727280ff648e967c8180c51aec1f4efff9f9daebeb5f5b07`  
		Last Modified: Fri, 11 Dec 2026 00:44:55 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d39fd6ce71c525c55eed78acf4412cc9e3884fac3e8d65696232b78e54c8393c`  
		Last Modified: Fri, 11 Dec 2026 00:45:05 GMT  
		Size: 74.0 MB (73964363 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:571a22d7af1e8ad78a71403b324128cd1ec3e08e8e7e6b22cdfe9d0fd8fc6fd0`  
		Last Modified: Fri, 11 Dec 2026 00:44:55 GMT  
		Size: 1.4 KB (1431 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `golang:latest` - windows version 10.0.20348.6019; amd64

```console
$ docker pull golang@sha256:c3a540f9a63dd6e626692d35a8b6875555f12b3546f4be191535633bd735f463
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 GB (2378983819 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2bb076b376fe6b54acaea09730328d93fe7b472995e74378213ed9c50cd93292`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 00:35:28 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:55:56 GMT
ENV GIT_VERSION=2.56.1
# Fri, 11 Dec 2026 00:55:57 GMT
ENV GIT_TAG=v2.56.1.windows.1
# Fri, 11 Dec 2026 00:55:57 GMT
ENV GIT_DOWNLOAD_URL=https://github.com/git-for-windows/git/releases/download/v2.56.1.windows.1/MinGit-2.56.1-64-bit.zip
# Fri, 11 Dec 2026 00:55:58 GMT
ENV GIT_DOWNLOAD_SHA256=4a92850b6e917da4fd010669b614b55dccf5b0ec333a534cc4be4700dfefdafd
# Fri, 11 Dec 2026 00:56:17 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:GIT_DOWNLOAD_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:GIT_DOWNLOAD_URL -OutFile 'git.zip'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:GIT_DOWNLOAD_SHA256); 	if ((Get-FileHash git.zip -Algorithm sha256).Hash -ne $env:GIT_DOWNLOAD_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive -Path git.zip -DestinationPath C:\git\.; 		Write-Host 'Removing ...'; 	Remove-Item git.zip -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\git\cmd;C:\git\ucrt64\bin;C:\git\usr\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("git version") ...'; 	git version; 		Write-Host 'Complete.';
# Fri, 11 Dec 2026 00:56:18 GMT
ENV GOPATH=C:\go
# Fri, 11 Dec 2026 00:56:24 GMT
RUN $newPath = ('{0}\bin;C:\Program Files\Go\bin;{1}' -f $env:GOPATH, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Fri, 11 Dec 2026 00:56:24 GMT
ENV GOLANG_VERSION=1.27.5
# Fri, 11 Dec 2026 00:57:48 GMT
RUN $url = 'https://dl.google.com/go/go1.27.5.windows-amd64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'go.zip'; 		$sha256 = 'd32fac0b088b92c35df5c230fd5e8a71f3b68c5196c5c53dd349cbcb989e1847'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash go.zip -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive go.zip -DestinationPath C:\; 		Write-Host 'Moving ...'; 	Move-Item -Path C:\go -Destination 'C:\Program Files\Go'; 		Write-Host 'Removing ...'; 	Remove-Item go.zip -Force; 		Write-Host 'Verifying install ("go version") ...'; 	go version; 		Write-Host 'Complete.';
# Fri, 11 Dec 2026 00:57:49 GMT
WORKDIR C:\go
```

-	Layers:
	-	`sha256:3cc21a1b754848d23f00aa65cb94ec34c9a5dc6028b3aada42039c824738d02f`  
		Last Modified: Tue, 14 Oct 2025 18:58:34 GMT  
		Size: 1.5 GB (1489019076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:781e36545d6f08e33a84789a6f358b9dfa4f7cef6f2a7b71e85cd631a86d24b6`  
		Last Modified: Thu, 10 Dec 2026 19:19:15 GMT  
		Size: 772.3 MB (772343815 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:806536c6a2c63e68dc7e8d4cb837bcee2d60479638b52e1f40fce5becf479ae3`  
		Last Modified: Fri, 11 Dec 2026 00:41:00 GMT  
		Size: 1.3 KB (1348 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:02b96b2694d8c3a9625bb67846a4a2eab590817d691a8df6e51217f1195de6bc`  
		Last Modified: Fri, 11 Dec 2026 00:58:04 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:795c42935d909802a606cc53883d7dc66bff723503ef625c94fe3100c96d9f85`  
		Last Modified: Fri, 11 Dec 2026 00:58:03 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:225d263786cde439fd0367c98265647a50dfb7d88d4fc87f1ebee0d419098a56`  
		Last Modified: Fri, 11 Dec 2026 00:58:02 GMT  
		Size: 1.3 KB (1330 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:27147c971ce01780a93e6e33108e359d3b05502b009e1629def52369b844e235`  
		Last Modified: Fri, 11 Dec 2026 00:58:02 GMT  
		Size: 1.3 KB (1331 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0f68b42b51e3f78ccd60d4cee74fd27d8475d770cd67486032b93bd7e7290d5f`  
		Last Modified: Fri, 11 Dec 2026 00:58:07 GMT  
		Size: 43.3 MB (43338279 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:11eec24470920593ab6e993b3ba77aa10f35cfbd03aa450ba805769eb9a7fa49`  
		Last Modified: Fri, 11 Dec 2026 00:58:01 GMT  
		Size: 1.3 KB (1323 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:42113d7dd1afe68c4b8f283478c6936075998091902dc66c59ad94ce16765c92`  
		Last Modified: Fri, 11 Dec 2026 00:58:01 GMT  
		Size: 328.6 KB (328616 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:75bf95c63e6f7d83abac711721dbe051ed6fc993c6cd25c47ea642cbff477b75`  
		Last Modified: Fri, 11 Dec 2026 00:58:01 GMT  
		Size: 1.3 KB (1324 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3f5544d8eb5f9e049b651f3f6a92d6c6a7dafb894c115bd12dc36f1dea45af97`  
		Last Modified: Fri, 11 Dec 2026 00:58:11 GMT  
		Size: 73.9 MB (73943325 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ee0d2f635085b7729fabc6534cfcb08b2e08b45b51b839c241f74f804287cd8d`  
		Last Modified: Fri, 11 Dec 2026 00:58:01 GMT  
		Size: 1.4 KB (1438 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
