## `golang:tip-20261206-trixie`

```console
$ docker pull golang@sha256:7a0cac652f40c109dd2714281527dee4fbc40018f4d7fe602f76804ec930ba71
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

### `golang:tip-20261206-trixie` - linux; amd64

```console
$ docker pull golang@sha256:0a535062f267fa2ee69fe4dda3238fdf8da153587f1ff46bdf2450a08abd640a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **361.6 MB (361627718 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34768345c78f172642624f154f47595af49484d85dda3eed85e68168f28101ed`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:39:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:21:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Tue, 08 Dec 2026 18:22:26 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:23:37 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:23:37 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:23:37 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:23:37 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:23:40 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:23:40 GMT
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
	-	`sha256:f211ee2fef03028286e23ae4253bf0a24dbd8f3f79fb962d08fab6f8edf13f69`  
		Last Modified: Tue, 08 Dec 2026 18:24:08 GMT  
		Size: 109.2 MB (109170281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e502abc33173d628bbf8c2a0616b0e31eb64ee22c0fafd67e6de7a14a2f96d7`  
		Last Modified: Tue, 08 Dec 2026 18:23:47 GMT  
		Size: 109.6 MB (109578381 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71092ac48778f0cc08d8ea7bd25344e8c78185464b9ff6b4891dec293469bddf`  
		Last Modified: Tue, 08 Dec 2026 18:23:56 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261206-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:f0487d0a6da7776abb2d86dc040763896724146c37d1fe9a88cdb98ad12fdb4d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.8 MB (10815895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8011331088c0b47736cd40bf91f86bade05ae837f6ce8dd07865f1c4f27ce955`

```dockerfile
```

-	Layers:
	-	`sha256:6810b6f0e5714c1ccbf1c295aaa56e7786813c2d9177dcf2593f433467c26f48`  
		Last Modified: Tue, 08 Dec 2026 18:24:06 GMT  
		Size: 10.8 MB (10787219 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:926e5c5d10fde9990e20a8b0981eb51d0ff3b921ee19724708f8c3b348bb50ab`  
		Last Modified: Tue, 08 Dec 2026 18:24:05 GMT  
		Size: 28.7 KB (28676 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261206-trixie` - linux; arm variant v7

```console
$ docker pull golang@sha256:2429bca1bb2dbd00df1582bc4ca97b55dee1a966d71027935a7393eb84b493da
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **316.8 MB (316783986 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:902198af08b7d5a73bcd408e0ba3c3c95690ba17e9673930892ccb2fcd1ab0b6`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 05:16:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 06:42:10 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Tue, 08 Dec 2026 18:23:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:24:41 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:24:41 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:24:41 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:24:41 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:24:45 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:24:45 GMT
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
	-	`sha256:7bc5ab1cb61b8c210d4072f4e125ae4c35129bad2b952417a0f1a03576fb92d8`  
		Last Modified: Tue, 08 Dec 2026 18:25:12 GMT  
		Size: 79.2 MB (79200505 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82eb6dc378be74fb3ee31838745f6c9effc3c6ff851a9dc75b0cfba0b5e38ed3`  
		Last Modified: Tue, 08 Dec 2026 18:25:13 GMT  
		Size: 105.3 MB (105334338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e32706cd2c411b31bbb246baf5b7d46403252a7a91b05b8aa89fced5e8d751f`  
		Last Modified: Tue, 08 Dec 2026 18:25:09 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261206-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:1d8f3fc00aeb2a484db6acdae20b0a31ace6f51f7f2eec34b06f9e295fa5663d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 MB (10611908 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ae7cda70e965fed9a080327ce3c0a70da7add06c756a41219b1c2e0427e6c13`

```dockerfile
```

-	Layers:
	-	`sha256:ee843fbadb6eaf601492b26f91bb045387e46e2378c3e8207de96af3483c1941`  
		Last Modified: Tue, 08 Dec 2026 18:25:09 GMT  
		Size: 10.6 MB (10583107 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dd4cbe9063257aaacd017a98b74794c8e1f50211e0e8528d309b34c607b695c2`  
		Last Modified: Tue, 08 Dec 2026 18:25:09 GMT  
		Size: 28.8 KB (28801 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261206-trixie` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:d0c8ac439716e425b7a875912c73dd97594b4bba074177252e296990947ecde0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **351.7 MB (351660370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:27b7634bdd7d766bcf97f35126811d0c8f46a85b3d8df8d27ba75e53f330de56`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:43:37 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:33:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Tue, 08 Dec 2026 18:25:02 GMT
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
	-	`sha256:fa6683de786346aec099b9ca91f6f298efa33806f83a2426e79a1aca1eff9311`  
		Last Modified: Tue, 08 Dec 2026 18:26:30 GMT  
		Size: 105.4 MB (105352244 bytes)  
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

### `golang:tip-20261206-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:2e9bfe6925a3e551697eea8a6c302e18d6bf1075033534b97fa88b464fc03481
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.9 MB (10935876 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3dd4304cb2a8893e2bae700bcb8c24d11a61b32cc3b79232d1308ac579c2d70`

```dockerfile
```

-	Layers:
	-	`sha256:4e9ce695ab0165c8e235891eac1df174c8d0463684e9c3a15a36712460cea3ca`  
		Last Modified: Tue, 08 Dec 2026 18:26:27 GMT  
		Size: 10.9 MB (10907038 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:68ffe9647b1e53f3a8b769cdd53f6f8f5c54be956d9b9a7bfd70942135d42849`  
		Last Modified: Tue, 08 Dec 2026 18:26:27 GMT  
		Size: 28.8 KB (28838 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261206-trixie` - linux; 386

```console
$ docker pull golang@sha256:e8738f3542868eca841420a94d11be181c20c705e1bc250c55ab02e2f4d0ec86
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **362.1 MB (362133115 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9e98002f155d3cbb8729aec57618e60d3dff9e4bb76ebc1494f939d1740344c3`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:41:30 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:25:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Tue, 08 Dec 2026 18:23:23 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:24:38 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:24:38 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:24:38 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:24:38 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:24:41 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:24:41 GMT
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
	-	`sha256:63503f596d449551e6402f2912f625e7ef90a4cfbb9af0137cd2acddfc51dcf4`  
		Last Modified: Tue, 08 Dec 2026 18:25:10 GMT  
		Size: 107.2 MB (107226217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e498f448ba586635732ffd10c458b228a762814dbf5b74186b524f45bc53ea9`  
		Last Modified: Tue, 08 Dec 2026 18:25:11 GMT  
		Size: 107.3 MB (107313615 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8e8e99ca7ff1594131c8d22bacb181dfb61188dff72bd37ac4e23461882c58b`  
		Last Modified: Tue, 08 Dec 2026 18:25:06 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261206-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:3cdb5b7c4ece8d529df300c8d1e471857edaf64ef7d5e687ca56c73f68269997
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.8 MB (10787121 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c0ce5ec2f4f603a49d2ba6bda487912a4d81f1536f55fbc3eb672783594beaa`

```dockerfile
```

-	Layers:
	-	`sha256:4240383e40a84c0b209b644f299604bd60baf1ec12a1bb4e75e6c103236f3ef1`  
		Last Modified: Tue, 08 Dec 2026 18:25:07 GMT  
		Size: 10.8 MB (10758486 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f387af9c06be66f8503de0239ce391a5715fe741a53a05f29b52d4b7cec1898f`  
		Last Modified: Tue, 08 Dec 2026 18:25:06 GMT  
		Size: 28.6 KB (28635 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261206-trixie` - linux; ppc64le

```console
$ docker pull golang@sha256:8af0963815a2f3f30ede119add29629159a7745cb1edd2b63d1cf3e2145aca17
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **359.9 MB (359945179 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69fdec824fbdcdb569ff827e835fd9c41662105daead92ad8cf50ec630559dd9`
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

### `golang:tip-20261206-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:b2ecf8941d42948d9ca783fccb621a096d3966edba3cf9a6790a041c79d65615
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.8 MB (10811737 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9d14fc7934ed699e50f86c42c8ed23d81fee1c93f7e689d37e56557ec3219cd`

```dockerfile
```

-	Layers:
	-	`sha256:7032da0aed20b95f04fab71691f6cf6efac0f483f2513830079fe0fe58082494`  
		Last Modified: Tue, 08 Dec 2026 18:43:37 GMT  
		Size: 10.8 MB (10783002 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:86fbcbb1221d0e93fb999b63df64df7806987155a8abf825fb8d4fc0376a1d4c`  
		Last Modified: Tue, 08 Dec 2026 18:43:37 GMT  
		Size: 28.7 KB (28735 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261206-trixie` - linux; riscv64

```console
$ docker pull golang@sha256:c07ff33169837e3ded9d7da002fc59030ff540de5971b30e3edfaca82715130a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **383.0 MB (382992475 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b1140875bd366aaa84f56d7513f746bad5062ac14549b7b475eb56ae4447c07`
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
# Sat, 12 Dec 2026 18:16:47 GMT
ENV GOTOOLCHAIN=local
# Sat, 12 Dec 2026 18:16:47 GMT
ENV GOPATH=/go
# Sat, 12 Dec 2026 18:16:47 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 18:16:47 GMT
COPY /target/ / # buildkit
# Sat, 12 Dec 2026 18:17:07 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Sat, 12 Dec 2026 18:17:07 GMT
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
	-	`sha256:d54f94c67e9c8336b12b530d18b88424540ac68a088ead843e7525ef33425191`  
		Last Modified: Sat, 12 Dec 2026 18:24:19 GMT  
		Size: 105.8 MB (105802504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c64b4d3d2c934736f4a8e1da1235308292ad57dad1b720b181a923d7982f7a78`  
		Last Modified: Sat, 12 Dec 2026 18:24:02 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261206-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:df02fd665a4506fdaf4cd33f849318e6afbcebf757858066a998e5bccb1ac282
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.9 MB (10885567 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3f0175b12026f2c297939c4c50020ead5515f499264e62004f5d163ec1c91ef`

```dockerfile
```

-	Layers:
	-	`sha256:261a4047dee24b1faa287fd2a48913f9c26ed742f6e4ce1967ba935f5b0159ee`  
		Last Modified: Sat, 12 Dec 2026 18:24:05 GMT  
		Size: 10.9 MB (10856831 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ae713e4def5edf491b78554edb4943df11763ab1465513368b38616cc25542c4`  
		Last Modified: Sat, 12 Dec 2026 18:24:02 GMT  
		Size: 28.7 KB (28736 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261206-trixie` - linux; s390x

```console
$ docker pull golang@sha256:444505355082adab0035844ec292adfaaf93e0fbd192af56df90ff55d8286be2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **335.5 MB (335510774 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:416ef3137afcd9c51a40cfa955bd88b5dc00a563e8e7360a58b44a043da0dffe`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:53:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:41:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Tue, 08 Dec 2026 18:17:13 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:23:30 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:23:30 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:23:30 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:23:30 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:23:33 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:23:33 GMT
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
	-	`sha256:cf9b0e9d6bf5e6c4b39daa50bd27694c27c12916f0c061640632d6889c6231b1`  
		Last Modified: Tue, 08 Dec 2026 18:17:47 GMT  
		Size: 82.3 MB (82283413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:100f9ba9adad1029b8d7b3d596ec87c6855f11cac80be11cef1833122fc897b0`  
		Last Modified: Tue, 08 Dec 2026 18:24:10 GMT  
		Size: 108.3 MB (108251734 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c0eb2dbba8ffb10d679eaf0b9e4d18cb1b3326565eeb18d0490304de798024`  
		Last Modified: Tue, 08 Dec 2026 18:24:07 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261206-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:1b667fa585b95043ffa90a40ee26e74ddd84fcaaed19bc230296f1285fee935f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 MB (10626291 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8dbc1b15a8949fa18822c6d017acce78b2a69440991135f187fb471e138013e`

```dockerfile
```

-	Layers:
	-	`sha256:9e947eb821028dc22f9e2977fac0ff8c6d3ec85c411122b4c8a6d80d3f06d581`  
		Last Modified: Tue, 08 Dec 2026 18:24:07 GMT  
		Size: 10.6 MB (10597618 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e42d8f7217af8df9ad7948517aa9aa760d5aa9d4b26ea323bd7c0ae20c31cd15`  
		Last Modified: Tue, 08 Dec 2026 18:24:07 GMT  
		Size: 28.7 KB (28673 bytes)  
		MIME: application/vnd.in-toto+json
