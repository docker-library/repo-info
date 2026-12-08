## `golang:1-bookworm`

```console
$ docker pull golang@sha256:d4287285014a0f2664e06158c254c19ac707abbdc2120e66cf6a5b6b6d29ed8f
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

### `golang:1-bookworm` - linux; amd64

```console
$ docker pull golang@sha256:98a349c745bacbe5a9d82c4bdf1547eae9ce476a7e40a950b9b3fde86dc958f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **300.9 MB (300898150 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88f3a581c343b45188c30d424e03da2649d5b2f05122831bc75cb592391ee85d`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:20:44 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:11:37 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:11:36 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:11:36 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:11:36 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:11:36 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:11:36 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:11:38 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:11:38 GMT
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
	-	`sha256:95be4dd212a1ded53fe49393014f9458fa009370553f7a0eed4aa7df055ebc55`  
		Last Modified: Tue, 08 Dec 2026 18:12:05 GMT  
		Size: 92.8 MB (92758140 bytes)  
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

### `golang:1-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:e21cf5c3459ef77f84a8ad3b531459790d3b193937c02f983e3f9a2ab8636553
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.5 MB (10520158 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:feb9e87fba07f3282d9b1af997b5d98c2266f508a1a78ed1c850d84d02d738cc`

```dockerfile
```

-	Layers:
	-	`sha256:85dc25378219cc5dc719dcd5b784e51a60740fea31c166e1a0d0e4573c42034f`  
		Last Modified: Tue, 08 Dec 2026 18:12:03 GMT  
		Size: 10.5 MB (10492940 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:153a2e18e8fb901cce355b7b50ca2cb01ee89dc3706fc7603fb010af16c0c6bd`  
		Last Modified: Tue, 08 Dec 2026 18:12:03 GMT  
		Size: 27.2 KB (27218 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-bookworm` - linux; arm variant v7

```console
$ docker pull golang@sha256:154b9210aa74d8f635a667d7712fc9475301b58ebb92acfd602f7d1daa7cbc76
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **262.1 MB (262132038 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:96848fbfd15c6c3661b7d1f83ee93bbe85ec451c2ae50451ee025610d61145ac`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 05:15:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 06:41:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:09:15 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:09:15 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:09:15 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:09:15 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:09:15 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:09:15 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:09:17 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:09:17 GMT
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
	-	`sha256:05b458674a2632229ccd1018e724dca3193411472f1179126e9e5cc0b038f664`  
		Last Modified: Tue, 08 Dec 2026 18:09:41 GMT  
		Size: 66.6 MB (66622229 bytes)  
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

### `golang:1-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:f9bed66bae027fbe0edd7a66b78416cadb7346f0cea6127275be3a41dea27a80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.3 MB (10326977 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1a3ebfcde5549c7eba29bff08037f70b2397298f5a99f7947a2fc741b3c5e2cb`

```dockerfile
```

-	Layers:
	-	`sha256:772f87de100f61fe48b68255367474024a506da9ec7254c40be78d36f0a2171d`  
		Last Modified: Tue, 08 Dec 2026 18:09:40 GMT  
		Size: 10.3 MB (10299652 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:171a31379d0e214998782030ac8923110e2b5932c773b03201eca3d6fe2df234`  
		Last Modified: Tue, 08 Dec 2026 18:09:39 GMT  
		Size: 27.3 KB (27325 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-bookworm` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:577fa27958e99c751f628805f89d2b2082411d9a451ee3a4624dfa0972bcd1b8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **291.1 MB (291084408 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85748d6371188f0d940e4ed13d55acf79f4cc80b64c5a58cd0ad2aa316140258`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:43:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:32:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:12:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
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
# Tue, 08 Dec 2026 18:12:15 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:12:15 GMT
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
	-	`sha256:69d8f9363bda3722198ece778a57027046fd7f786ef156a1aa2e8d381fc57c5b`  
		Last Modified: Tue, 08 Dec 2026 18:12:40 GMT  
		Size: 86.8 MB (86833622 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aaea1a0a974c5e19d53ec377804f10ddc918cd382c52d925b3e8da583dacfdb7`  
		Last Modified: Tue, 08 Dec 2026 18:12:32 GMT  
		Size: 67.9 MB (67869450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91bb7b4b30d2753b05f03338fb6f04c9e947405d74e1fc7c9f865312822dcf98`  
		Last Modified: Tue, 08 Dec 2026 18:12:38 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:f339998340a3b35f44df9590faecbbe1d8531194e0ef98f179201be48e5a7858
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.5 MB (10548140 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35b11202bb17d442d001c4469a42a569bb5c619446b79b987276cad485407fc3`

```dockerfile
```

-	Layers:
	-	`sha256:45588d6b585de9c952862064ec4a11b187291bd8865e8f7109640ffcf56b94ab`  
		Last Modified: Tue, 08 Dec 2026 18:12:39 GMT  
		Size: 10.5 MB (10520788 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4d563d6592337e9f2e583501967702324604b0a0cc8c9de4ea538f0b9af7e623`  
		Last Modified: Tue, 08 Dec 2026 18:12:38 GMT  
		Size: 27.4 KB (27352 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-bookworm` - linux; 386

```console
$ docker pull golang@sha256:7e57326d1dc338c8759d84b05f44585f6f0c4790f4691b02494b9c4a9a6de285
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **300.2 MB (300174745 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:209c23f7d5c6c0b840ae1a68f1ae2d6695093c7e703ea0cc1b9a41a7ce124800`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:41:03 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:24:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:09:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:09:02 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:09:02 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:09:02 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:09:02 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:09:02 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:09:08 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:09:08 GMT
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
	-	`sha256:05c08cb50e931dcda7d496501ccd2c4f5d6906ca4ce9284444d9b62aa996da46`  
		Last Modified: Tue, 08 Dec 2026 18:09:33 GMT  
		Size: 90.2 MB (90179658 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06608488adf0d2ad22b17ec59193ec09c2f72243b85395b530164b75dfd050a8`  
		Last Modified: Tue, 08 Dec 2026 18:09:17 GMT  
		Size: 69.5 MB (69496684 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26b2336119136a00383de86e973811b796263efddff33f7d70628252fc12fd53`  
		Last Modified: Tue, 08 Dec 2026 18:09:31 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:135abeede5e78dfdc718098da8c2f013f64968df429aa8598df62bf986f3c308
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.5 MB (10499699 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab482bc58edc0438873fdb88f187418de37283a9d920602d72cf35ffbef935c3`

```dockerfile
```

-	Layers:
	-	`sha256:b570bf136a9c33aed5044c0ad3ca41aa942c1dfc94185aaf25e4460f6ce8b279`  
		Last Modified: Tue, 08 Dec 2026 18:09:31 GMT  
		Size: 10.5 MB (10472516 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a7bd9c98abe35b2063ada584005b72d9a8a12146965aa1ec152630e1974f710a`  
		Last Modified: Tue, 08 Dec 2026 18:09:31 GMT  
		Size: 27.2 KB (27183 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-bookworm` - linux; ppc64le

```console
$ docker pull golang@sha256:5d336ae591905d6d966319f1136d723effc92525158c5b19f4397aa9184071c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **314.5 MB (314466128 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:066074e2f6ea0dfa11ff58d66d7a936796fed78e903eefc5087bb38aad1897ef`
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
# Tue, 08 Dec 2026 18:29:10 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:29:11 GMT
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

### `golang:1-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:376a8b388f8050806a95ca8c34d7e0aa91a02857978944cd6d2a55e59b361bf6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.5 MB (10493325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90b711780acd1ff605c6b6b17ba8d6299aa5ac95d3561bb905bcac6107ebd2b7`

```dockerfile
```

-	Layers:
	-	`sha256:c3a4f5b4c895665c3f3f75e45c227221658eb1da30c309fdb8cedf6dd85c0574`  
		Last Modified: Tue, 08 Dec 2026 18:30:09 GMT  
		Size: 10.5 MB (10466231 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:418ddae827d5a254eb769ba439a3b403d6906317538d33c8958b70d2bc2641c5`  
		Last Modified: Tue, 08 Dec 2026 18:30:09 GMT  
		Size: 27.1 KB (27094 bytes)  
		MIME: application/vnd.in-toto+json
