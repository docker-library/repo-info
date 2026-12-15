## `golang:tip-20261212-trixie`

```console
$ docker pull golang@sha256:52b53021ec37cbfea2b9d5cf2500e99dd29d95903c64386b63e15bd3a36b00e1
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

### `golang:tip-20261212-trixie` - linux; amd64

```console
$ docker pull golang@sha256:23f4295a2fcf11df23c395d3e3f2454feaf2c0ff72382b2f01aee47b59a61690
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **362.8 MB (362812437 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c52cca785b473155e73b79156c4fa7046c155a1b2956b71c3e17957912d4e782`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:39:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:21:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Mon, 14 Dec 2026 21:44:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:44:59 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:44:59 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:44:59 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:44:59 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:45:02 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:45:02 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0be6780dc18eb58a60fabb4c8bedb0c3ea852f4f3c7d199d0dd2ca073068d3c`  
		Last Modified: Tue, 24 Nov 2026 04:39:30 GMT  
		Size: 25.7 MB (25650878 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2acb1a7e2440113768de2c5a81ca8c6c89281a433d4e9f05eecc3082aac2c04`  
		Last Modified: Tue, 24 Nov 2026 05:21:36 GMT  
		Size: 67.8 MB (67818732 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ad04b09eebcca187c2313554cc0192d11466798ebc0c45ca30c8f45d40c2f52`  
		Last Modified: Mon, 14 Dec 2026 21:45:28 GMT  
		Size: 109.2 MB (109170654 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef7da820a8c4969b9aa4da360a6ec5c841d429a7f3d1f627f3a65b53cc77d69c`  
		Last Modified: Mon, 14 Dec 2026 21:45:15 GMT  
		Size: 110.8 MB (110762727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:407464abf6df96fad251519107b9f89a0f7a39f65969958ff415750acfc219ac`  
		Last Modified: Mon, 14 Dec 2026 21:45:25 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:689a391e42e15c490a4b9d90aedba1ea29f73099afc21c79f1017ba7004da964
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.8 MB (10815897 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7f1b4f999e9dd88d5b0ff300c06dc6c6823932f79776fe5836af7e792a0d6935`

```dockerfile
```

-	Layers:
	-	`sha256:f7ec58418cee0184f31ddc6fcd244685a39afb6854121640988f9b0f4a0e30e2`  
		Last Modified: Mon, 14 Dec 2026 21:45:25 GMT  
		Size: 10.8 MB (10787219 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c4ab00513012dbd99a23dc810d509f1006102a7b8f2bf346eed5a01507646785`  
		Last Modified: Mon, 14 Dec 2026 21:45:25 GMT  
		Size: 28.7 KB (28678 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-trixie` - linux; arm variant v7

```console
$ docker pull golang@sha256:3f94c1b3ea8ead8e3e973c267cd1c2c97ddd59ae017d3aace18296048b327d4c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **317.9 MB (317879131 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e9d8f15a1cbf035bc36375aba4d84240b01f823b85c92e4608c9988e258bf70`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 05:16:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 06:42:10 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Mon, 14 Dec 2026 21:39:46 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:41:15 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:41:15 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:41:15 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:41:15 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:41:18 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:41:18 GMT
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
	-	`sha256:b750e94af31477a7deba33405b5923741604732f17c597dfc94728529d887271`  
		Last Modified: Mon, 14 Dec 2026 21:41:45 GMT  
		Size: 79.2 MB (79200426 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20cbf3ae4de849389f650b7bee100389529ca543bce788608b500a5588a0b334`  
		Last Modified: Mon, 14 Dec 2026 21:41:46 GMT  
		Size: 106.4 MB (106429562 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3bbbdf499cb2c112348db0abecb5eb5f5d8e3a334f2796da4877568fa7fb1162`  
		Last Modified: Mon, 14 Dec 2026 21:41:42 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:a6d4c36bc650cca9bd342ca54983f10f6a87a146ad092e42365dec3c8aabe376
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 MB (10611908 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d123512d576acfc2e706a070b55f9332f2e4ff0b1c0e1b532b78b91fabc49d28`

```dockerfile
```

-	Layers:
	-	`sha256:e86b0869bdc61af968122976987ec6ddb703b61eb5543d6974f8863a6a5be957`  
		Last Modified: Mon, 14 Dec 2026 21:41:43 GMT  
		Size: 10.6 MB (10583107 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3faa2cb85c060f03cbc83725ea1a778085113d64efdf68d41db880665ce32178`  
		Last Modified: Mon, 14 Dec 2026 21:41:42 GMT  
		Size: 28.8 KB (28801 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-trixie` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:8c1a19f942563c87d9f1e851ca8746637caa34bd39a465351e99619573c72fa2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **352.7 MB (352684574 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98863ef6f454c29e742b70ddbd27bdc5a4fa1a7199e9413b36ae8715d7973c19`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:43:37 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:33:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Mon, 14 Dec 2026 21:43:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:44:04 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:44:04 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:44:04 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:44:04 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:44:07 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:44:07 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dacf7f1531c38a9330958dd49f965097481ac7feb033dbc834cab26a8120fa0`  
		Last Modified: Tue, 24 Nov 2026 04:43:47 GMT  
		Size: 25.0 MB (25045881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:873295aab70feef1201ca10ab9b403b459ce2e560c88640595466a3bb0b2c5ed`  
		Last Modified: Tue, 24 Nov 2026 05:33:30 GMT  
		Size: 67.6 MB (67633993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f48a8d2df1b861ffb00aea7ced0765284cc21d1235ca1ef94d79709e4ef624b2`  
		Last Modified: Mon, 14 Dec 2026 21:44:36 GMT  
		Size: 105.4 MB (105352261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23afecfa939275c24c6c0978c088515e7e38c82e1f8a4367b41866de4eeab84b`  
		Last Modified: Mon, 14 Dec 2026 21:44:36 GMT  
		Size: 104.9 MB (104882195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e915d7f4f19f01f0cee677d1b063c60f289b12112ef796f55301d67dbf7a92a0`  
		Last Modified: Mon, 14 Dec 2026 21:44:32 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:552ad1871ab95c1cc750f2985faeb8e159eb651fe94f31b8ebc564fa9e638b09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.9 MB (10935876 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1d23d0f60957d0c6e5ca0ce96a6b05ade478a0a7e9e34e4a53ac53a5450e24b`

```dockerfile
```

-	Layers:
	-	`sha256:377bd69fae4d66a6842f08212e48292e0f36a160d426d76c4eacb5e7921abe88`  
		Last Modified: Mon, 14 Dec 2026 21:44:33 GMT  
		Size: 10.9 MB (10907038 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4cc87bdd0884930b5e845e5cba1b3493e11d79ca3aed18e33b8d161cd673dcbe`  
		Last Modified: Mon, 14 Dec 2026 21:44:32 GMT  
		Size: 28.8 KB (28838 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-trixie` - linux; 386

```console
$ docker pull golang@sha256:b140661ecfd7313eafaca2e38655a83d067c1f0ed7d883bf271fd9f135e4153c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **363.3 MB (363299051 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3fed5dcef45def2bed63a9fefec0e87c9445b81fb55796bf979871a37d8b12de`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:41:30 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:25:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Mon, 14 Dec 2026 21:37:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:38:43 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:38:43 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:38:43 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:38:43 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:38:46 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:38:46 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:9af4383b67e6d57ef0b9b950c7fd66e6f3be9666b3ba1dfd64327e86ab4a7c8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 50.9 MB (50925445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ad941d6d2e360c11be5bab67f076a725561b77784d7d2677f094938e20cc0c5`  
		Last Modified: Tue, 24 Nov 2026 04:41:39 GMT  
		Size: 26.8 MB (26810342 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e57f569e4512c64e1bfa4a948ff7d606bc67eb9529e900abeea67665fe98f04b`  
		Last Modified: Tue, 24 Nov 2026 05:25:20 GMT  
		Size: 69.9 MB (69857338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d83f077bad432f1c57d3a8ba1ff809fc9e7cf8ef94b40d69885919881af159f`  
		Last Modified: Mon, 14 Dec 2026 21:39:16 GMT  
		Size: 107.2 MB (107225915 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb81fc3810fc67f05a8e2408a8472016e281d8c5d13f75cbd4bc6a98798e609c`  
		Last Modified: Mon, 14 Dec 2026 21:39:16 GMT  
		Size: 108.5 MB (108479853 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5465ffb0db326ed3d9f114baaaee48182a84c5ae014b587a3688824bc4b99a64`  
		Last Modified: Mon, 14 Dec 2026 21:38:59 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:09a182f8eefc174da9373d4fdfbb95700366dd45aaef90295ff00961afaa6180
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.8 MB (10787121 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad11636854328e3d7d49839bdb180ca5794aa7f51fa244b18d4bdd6aee47cfec`

```dockerfile
```

-	Layers:
	-	`sha256:328b83fbd0bfb72f89d5d5b89770ec7c8a86ba8047f9fe62990f552c99a76286`  
		Last Modified: Mon, 14 Dec 2026 21:39:11 GMT  
		Size: 10.8 MB (10758486 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:93cd98edf6f679f08f12ff8b50949c71eed56cfbbee653a43314102683217175`  
		Last Modified: Mon, 14 Dec 2026 21:39:10 GMT  
		Size: 28.6 KB (28635 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-trixie` - linux; ppc64le

```console
$ docker pull golang@sha256:b582de60c4a2bf296312efc0363ee502b4167881388c6633edada7a02398e206
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **361.0 MB (360968261 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc2fd75585aa9149668764afa4d2273e66f04254c6ee6e6b35717e8b1f6d2967`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 06:52:44 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 14:04:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Mon, 14 Dec 2026 21:50:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:52:03 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:52:03 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:52:03 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:52:03 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:52:09 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:52:10 GMT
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
	-	`sha256:323110355849aac8c3d0eb48f45ae5aa5fb17e66fed7a68bbf83e3b51b556b97`  
		Last Modified: Mon, 14 Dec 2026 21:53:07 GMT  
		Size: 100.7 MB (100680618 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f06d968b1a2c8554dceb0ac8f1d333057d1f6eda8a156d5ed95a4083cc3cea77`  
		Last Modified: Mon, 14 Dec 2026 21:53:08 GMT  
		Size: 106.9 MB (106927624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcadb9fd71b14f7f6ee4132819fac2ca1ac1726d6ee468d598eb37c6ef038a14`  
		Last Modified: Mon, 14 Dec 2026 21:53:03 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:914e04b007321a13e5d4b21261ca9134dccc5deff481957ef5bd28df1fb68de8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.8 MB (10811738 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab00548bbb9c21eea95d33d42290092996ef7aaed13b74007b79f1094ef68a4e`

```dockerfile
```

-	Layers:
	-	`sha256:72ba129d09a5d50a46fe951ee7e425c461d9db134c6c22a008f405303e0251ad`  
		Last Modified: Mon, 14 Dec 2026 21:53:03 GMT  
		Size: 10.8 MB (10783002 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:901bf60f48a696dfa173dc57eec007fc56965d0a5610799fce09b09a4d93fa01`  
		Last Modified: Mon, 14 Dec 2026 21:53:03 GMT  
		Size: 28.7 KB (28736 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-trixie` - linux; riscv64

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

### `golang:tip-20261212-trixie` - unknown; unknown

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

### `golang:tip-20261212-trixie` - linux; s390x

```console
$ docker pull golang@sha256:a46e16ae53e46eba2fae3f35d2c0090ac335c7650c1bb0d6babf44cffbcce9d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **336.7 MB (336665563 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f810d25a3bce03f5b8af8b427fcf0ddfb2c55ec44847e7b9a375db51ac3d8bd`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:53:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:41:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Mon, 14 Dec 2026 21:42:31 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:42:21 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:42:21 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:42:21 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:42:21 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:42:33 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:42:33 GMT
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
	-	`sha256:e117e9b83a6243632199b4cf7d55adc18087a4bf23092bc64f8706e92eef7c31`  
		Last Modified: Mon, 14 Dec 2026 21:43:10 GMT  
		Size: 82.3 MB (82283389 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f4ed11b5e43a32ea35f8cdb7bdb6c9958f33e23d073a314edf86ebeccd6d285`  
		Last Modified: Mon, 14 Dec 2026 21:43:10 GMT  
		Size: 109.4 MB (109406547 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:355ac9e3ebac168373852e3556440e41b37aa0aba82be06f38d49d0b75e28ce7`  
		Last Modified: Mon, 14 Dec 2026 21:43:07 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:0796b62304f297a0b330ea6cb683150619931f2e27d028a927e444ae1042fcd1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 MB (10626291 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5de32ea6e8875bc403446dc1ab0cc6cd1ef9a3f8e6fd6da501f7ae852136db6d`

```dockerfile
```

-	Layers:
	-	`sha256:a85d47e42b6bbaa315fc9870b95d577d0bd548dbc14d0cab43f466adb47039cc`  
		Last Modified: Mon, 14 Dec 2026 21:43:08 GMT  
		Size: 10.6 MB (10597618 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c800f60604aee2141cbe845058cf7a36718cf6af18a6b5f0cd6a8490929a2f37`  
		Last Modified: Mon, 14 Dec 2026 21:43:07 GMT  
		Size: 28.7 KB (28673 bytes)  
		MIME: application/vnd.in-toto+json
