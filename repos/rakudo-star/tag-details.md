<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `rakudo-star`

-	[`rakudo-star:2026.09-alpine`](#rakudo-star202609-alpine)
-	[`rakudo-star:2026.09-bookworm`](#rakudo-star202609-bookworm)
-	[`rakudo-star:2026.09-trixie`](#rakudo-star202609-trixie)
-	[`rakudo-star:alpine`](#rakudo-staralpine)
-	[`rakudo-star:bookworm`](#rakudo-starbookworm)
-	[`rakudo-star:latest`](#rakudo-starlatest)
-	[`rakudo-star:trixie`](#rakudo-startrixie)

## `rakudo-star:2026.09-alpine`

```console
$ docker pull rakudo-star@sha256:71f8fc74bfd7a921388c03b961f7aa0b072d75b33a606fed675542fa7a9f0ceb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `rakudo-star:2026.09-alpine` - linux; amd64

```console
$ docker pull rakudo-star@sha256:c06f955ebf5dc376127797f886d91d265cc4b61f85b2f5150558df30697d72d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.4 MB (50435693 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ea521ae72e4175ebe2689acbb57a58b2d883410359172577a19e27ac84734fa`
-	Default Command: `["raku"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:53:37 GMT
RUN addgroup -S raku && adduser -S raku -G raku # buildkit
# Wed, 16 Dec 2026 03:12:44 GMT
ARG rakudo_version=2026.09-01
# Wed, 16 Dec 2026 03:12:44 GMT
ENV rakudo_version=2026.09-01
# Wed, 16 Dec 2026 03:12:44 GMT
# ARGS: rakudo_version=2026.09-01
RUN buildDeps='         bash         gcc         gnupg         libc-dev         make         perl     '         url="https://rakudo.org/dl/star/rakudo-star-${rakudo_version}.tar.gz"     keyfp="3E7E3C6EAF916676AC549285A2919382E961E2EE"     pubkeyurl="https://rakudo.org/keys/rakudo_github_automation-${keyfp}.asc"     tmpdir="$(mktemp -d)"     && set -eux     && export GNUPGHOME="${tmpdir}/gnupg"     && mkdir $GNUPGHOME     && apk add --no-cache --virtual .build-deps $buildDeps     && apk add --no-cache readline git     && mkdir ${tmpdir}/rakudo         && wget ${url}.asc -O ${tmpdir}/rakudo.tar.gz.asc     && wget $url -O ${tmpdir}/rakudo.tar.gz     && wget $pubkeyurl -O ${tmpdir}/key.asc         && gpg --batch --import ${tmpdir}/key.asc     && gpg --batch --export $keyfp > ${tmpdir}/${keyfp}.asc     && rm -rf $GNUPGHOME     && mkdir $GNUPGHOME     && gpg --batch --import ${tmpdir}/${keyfp}.asc     && gpg --batch --verify ${tmpdir}/rakudo.tar.gz.asc ${tmpdir}/rakudo.tar.gz         && tar xzf ${tmpdir}/rakudo.tar.gz --strip-components=1 -C ${tmpdir}/rakudo     && (         cd ${tmpdir}/rakudo         && bash bin/rstar install -p /usr     )     && rm -rf $tmpdir     && apk del --no-network .build-deps # buildkit
# Wed, 16 Dec 2026 03:12:44 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/share/perl6/core/bin:/usr/share/perl6/site/bin:/usr/share/perl6/vendor/bin
# Wed, 16 Dec 2026 03:12:44 GMT
CMD ["raku"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d3ec8a7577a245ebb75e9a32d44e6f03d7979eb4cfd628947995472c842f6f0`  
		Last Modified: Wed, 16 Dec 2026 03:12:55 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:430bfb5edb191d6692de678f89c0949989ee65084213a4b7b351c2b0f531a40b`  
		Last Modified: Wed, 16 Dec 2026 03:12:56 GMT  
		Size: 46.6 MB (46560923 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rakudo-star:2026.09-alpine` - unknown; unknown

```console
$ docker pull rakudo-star@sha256:eb78564332061698a6483b2460b6843131129f89b15f131d0844d885cd670cfb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **210.6 KB (210596 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:626a630f08bf4533548f4512898ba5fe56e9138a0c0c08821781642e3cad1cc0`

```dockerfile
```

-	Layers:
	-	`sha256:21425f79fbb5cf9907f73348bd80118f2c60da3029d0b2d479612ff7e5e48957`  
		Last Modified: Wed, 16 Dec 2026 03:12:55 GMT  
		Size: 198.9 KB (198878 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:20c20fdcabe59a79c941d88211a8a354f42bf4414cf61724d5d1e50b718edc9e`  
		Last Modified: Wed, 16 Dec 2026 03:12:55 GMT  
		Size: 11.7 KB (11718 bytes)  
		MIME: application/vnd.in-toto+json

### `rakudo-star:2026.09-alpine` - linux; arm64 variant v8

```console
$ docker pull rakudo-star@sha256:577ca77b961d6c8fb8ba6fa396ea1eb76b9a220733844aae627774872b7dd509
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.5 MB (50533269 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd161094b328bee63876aed3fe0a78cbd481861e7ba3c7b56ecf4527a0d07389`
-	Default Command: `["raku"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:02:55 GMT
RUN addgroup -S raku && adduser -S raku -G raku # buildkit
# Wed, 16 Dec 2026 03:28:12 GMT
ARG rakudo_version=2026.09-01
# Wed, 16 Dec 2026 03:28:12 GMT
ENV rakudo_version=2026.09-01
# Wed, 16 Dec 2026 03:28:12 GMT
# ARGS: rakudo_version=2026.09-01
RUN buildDeps='         bash         gcc         gnupg         libc-dev         make         perl     '         url="https://rakudo.org/dl/star/rakudo-star-${rakudo_version}.tar.gz"     keyfp="3E7E3C6EAF916676AC549285A2919382E961E2EE"     pubkeyurl="https://rakudo.org/keys/rakudo_github_automation-${keyfp}.asc"     tmpdir="$(mktemp -d)"     && set -eux     && export GNUPGHOME="${tmpdir}/gnupg"     && mkdir $GNUPGHOME     && apk add --no-cache --virtual .build-deps $buildDeps     && apk add --no-cache readline git     && mkdir ${tmpdir}/rakudo         && wget ${url}.asc -O ${tmpdir}/rakudo.tar.gz.asc     && wget $url -O ${tmpdir}/rakudo.tar.gz     && wget $pubkeyurl -O ${tmpdir}/key.asc         && gpg --batch --import ${tmpdir}/key.asc     && gpg --batch --export $keyfp > ${tmpdir}/${keyfp}.asc     && rm -rf $GNUPGHOME     && mkdir $GNUPGHOME     && gpg --batch --import ${tmpdir}/${keyfp}.asc     && gpg --batch --verify ${tmpdir}/rakudo.tar.gz.asc ${tmpdir}/rakudo.tar.gz         && tar xzf ${tmpdir}/rakudo.tar.gz --strip-components=1 -C ${tmpdir}/rakudo     && (         cd ${tmpdir}/rakudo         && bash bin/rstar install -p /usr     )     && rm -rf $tmpdir     && apk del --no-network .build-deps # buildkit
# Wed, 16 Dec 2026 03:28:12 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/share/perl6/core/bin:/usr/share/perl6/site/bin:/usr/share/perl6/vendor/bin
# Wed, 16 Dec 2026 03:28:12 GMT
CMD ["raku"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa6f95bf517ba1bf3e79240642e828b859713ff4407f5429a7a08f93f2095bc3`  
		Last Modified: Wed, 16 Dec 2026 03:28:25 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3784d7efd65d8c943205279cf596104718c7552ff19d97a49955af0c466c7f64`  
		Last Modified: Wed, 16 Dec 2026 03:28:26 GMT  
		Size: 46.3 MB (46323104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rakudo-star:2026.09-alpine` - unknown; unknown

```console
$ docker pull rakudo-star@sha256:75d112885abbe5be7215cd8e98fc135e3221c53123499b8e37a852bb41fd43e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **210.1 KB (210110 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:00c8ed6000f2594074a78b3857765c82e58567affecc768bb913a28516ad87d3`

```dockerfile
```

-	Layers:
	-	`sha256:8e59087dc29eeb9cef076bc14888c75373e7a7e10fc6f1b5d4188e3fcacd658c`  
		Last Modified: Wed, 16 Dec 2026 03:28:25 GMT  
		Size: 198.3 KB (198297 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:00f6f8da390c644680884ca4433994b1f7da35769a3a62684843ec191ee904da`  
		Last Modified: Wed, 16 Dec 2026 03:28:25 GMT  
		Size: 11.8 KB (11813 bytes)  
		MIME: application/vnd.in-toto+json

## `rakudo-star:2026.09-bookworm`

```console
$ docker pull rakudo-star@sha256:1ac0de4da67f8c3a5f5dc3be10e4810d372d16e8d4a5819345b79f6268815b29
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `rakudo-star:2026.09-bookworm` - linux; amd64

```console
$ docker pull rakudo-star@sha256:4bc3ab4ac38aa0766dec651f19645efdd6140e2ee2a52e7e0e2b6734de2831dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **176.6 MB (176587288 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61f3aa4bf0478fcf94724659b6a9b970af66aff197208bc7b0a52f8ac95c0053`
-	Default Command: `["raku"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:26:09 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:19:47 GMT
MAINTAINER Rob Hoelz
# Sat, 19 Dec 2026 04:19:47 GMT
RUN groupadd -r raku && useradd -m -r -g raku raku # buildkit
# Sat, 19 Dec 2026 04:19:47 GMT
ARG rakudo_version=2026.09-01
# Sat, 19 Dec 2026 04:19:47 GMT
ENV rakudo_version=2026.09-01
# Sat, 19 Dec 2026 04:39:03 GMT
# ARGS: rakudo_version=2026.09-01
RUN buildDeps='         gcc         libc6-dev         make     '         url="https://rakudo.org/dl/star/rakudo-star-${rakudo_version}.tar.gz"     keyfp="3E7E3C6EAF916676AC549285A2919382E961E2EE"     pubkeyurl="https://rakudo.org/keys/rakudo_github_automation-${keyfp}.asc"     tmpdir="$(mktemp -d)"     && set -eux     && export GNUPGHOME="$tmpdir/gnupg"     && mkdir $GNUPGHOME     && apt-get update     && apt-get install -y --no-install-recommends $buildDeps     && rm -rf /var/lib/apt/lists/*     && mkdir ${tmpdir}/rakudo         && curl -fsSL ${url}.asc -o ${tmpdir}/rakudo.tar.gz.asc     && curl -fsSL $url -o ${tmpdir}/rakudo.tar.gz     && curl -fsSL $pubkeyurl -o ${tmpdir}/key.asc         && gpg --batch --import ${tmpdir}/key.asc     && gpg --batch --export $keyfp > ${tmpdir}/${keyfp}.asc     && rm -rf $GNUPGHOME     && mkdir $GNUPGHOME     && gpg --batch --import ${tmpdir}/${keyfp}.asc     && gpg --batch --verify ${tmpdir}/rakudo.tar.gz.asc ${tmpdir}/rakudo.tar.gz         && tar xzf ${tmpdir}/rakudo.tar.gz --strip-components=1 -C ${tmpdir}/rakudo     && (         cd ${tmpdir}/rakudo         && bash bin/rstar install -p /usr     )     && rm -rf $tmpdir     && apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 04:39:03 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/share/perl6/core/bin:/usr/share/perl6/site/bin:/usr/share/perl6/vendor/bin
# Sat, 19 Dec 2026 04:39:03 GMT
CMD ["raku"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed3691e25b330046d75e04544f29e59b59c6b0fd531b884644deae890d083a56`  
		Last Modified: Sat, 19 Dec 2026 03:26:30 GMT  
		Size: 64.4 MB (64432519 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e59c9f2baa8ba60d48e0065b46c956f4ea0f97a97f59be879a00542c60eb7de`  
		Last Modified: Sat, 19 Dec 2026 04:39:22 GMT  
		Size: 3.2 KB (3240 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:528e3e63362c1c031337cd3b19506daf7a805d8184e815f9f49b2995a0d4a30a`  
		Last Modified: Sat, 19 Dec 2026 04:39:23 GMT  
		Size: 39.7 MB (39744439 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rakudo-star:2026.09-bookworm` - unknown; unknown

```console
$ docker pull rakudo-star@sha256:a14f6ed999151d97b4b9a3929ea2bc04d8446e502134e45895016ef50573c7a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.0 MB (8025696 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae9fed32f9dccbea9fcb68cc5d8498a14fcb53e14d59dc18ebc8797f03e1fade`

```dockerfile
```

-	Layers:
	-	`sha256:d75415c0e8c03c76311df7fef3d8c9e139b3e644b980ddcea838e55bbf80cf79`  
		Last Modified: Sat, 19 Dec 2026 04:39:22 GMT  
		Size: 8.0 MB (8012993 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2343169b743dcd69e3ea9b3b81e64238a72e2b6ccd6b0eef60c3e83cebec8865`  
		Last Modified: Sat, 19 Dec 2026 04:39:22 GMT  
		Size: 12.7 KB (12703 bytes)  
		MIME: application/vnd.in-toto+json

### `rakudo-star:2026.09-bookworm` - linux; arm64 variant v8

```console
$ docker pull rakudo-star@sha256:c99ac486a36d30a8ad9b0f2412e04d18c33d4c1705c597689b42938ba97bf46c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **175.2 MB (175216027 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f0b96e45da110070ff388febef465165737d19941fa3a0368af7c01b1b8f657c`
-	Default Command: `["raku"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:44:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:35:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:22:04 GMT
MAINTAINER Rob Hoelz
# Sat, 19 Dec 2026 04:22:04 GMT
RUN groupadd -r raku && useradd -m -r -g raku raku # buildkit
# Sat, 19 Dec 2026 04:22:04 GMT
ARG rakudo_version=2026.09-01
# Sat, 19 Dec 2026 04:22:04 GMT
ENV rakudo_version=2026.09-01
# Sat, 19 Dec 2026 04:46:30 GMT
# ARGS: rakudo_version=2026.09-01
RUN buildDeps='         gcc         libc6-dev         make     '         url="https://rakudo.org/dl/star/rakudo-star-${rakudo_version}.tar.gz"     keyfp="3E7E3C6EAF916676AC549285A2919382E961E2EE"     pubkeyurl="https://rakudo.org/keys/rakudo_github_automation-${keyfp}.asc"     tmpdir="$(mktemp -d)"     && set -eux     && export GNUPGHOME="$tmpdir/gnupg"     && mkdir $GNUPGHOME     && apt-get update     && apt-get install -y --no-install-recommends $buildDeps     && rm -rf /var/lib/apt/lists/*     && mkdir ${tmpdir}/rakudo         && curl -fsSL ${url}.asc -o ${tmpdir}/rakudo.tar.gz.asc     && curl -fsSL $url -o ${tmpdir}/rakudo.tar.gz     && curl -fsSL $pubkeyurl -o ${tmpdir}/key.asc         && gpg --batch --import ${tmpdir}/key.asc     && gpg --batch --export $keyfp > ${tmpdir}/${keyfp}.asc     && rm -rf $GNUPGHOME     && mkdir $GNUPGHOME     && gpg --batch --import ${tmpdir}/${keyfp}.asc     && gpg --batch --verify ${tmpdir}/rakudo.tar.gz.asc ${tmpdir}/rakudo.tar.gz         && tar xzf ${tmpdir}/rakudo.tar.gz --strip-components=1 -C ${tmpdir}/rakudo     && (         cd ${tmpdir}/rakudo         && bash bin/rstar install -p /usr     )     && rm -rf $tmpdir     && apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 04:46:30 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/share/perl6/core/bin:/usr/share/perl6/site/bin:/usr/share/perl6/vendor/bin
# Sat, 19 Dec 2026 04:46:30 GMT
CMD ["raku"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e2dcdbb83190b2982a74ce37cdad0665e06f439777b45bcda1ad8ded3889116`  
		Last Modified: Sat, 19 Dec 2026 02:45:05 GMT  
		Size: 23.4 MB (23440423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:462a9581d6a790fc9821b1de2d78a7300a9044759c8a2c74b4aabb0f130077e2`  
		Last Modified: Sat, 19 Dec 2026 03:36:14 GMT  
		Size: 64.5 MB (64528176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11db96037416146ca8015215f01b4fdaea8687b24b3808cb38ab99dddb839b3c`  
		Last Modified: Sat, 19 Dec 2026 04:46:49 GMT  
		Size: 3.2 KB (3239 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3b485de17109dbc3ee2d4f69505cdb77f9369bae11b41d3d453031c69738cf9`  
		Last Modified: Sat, 19 Dec 2026 04:46:50 GMT  
		Size: 38.8 MB (38812852 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rakudo-star:2026.09-bookworm` - unknown; unknown

```console
$ docker pull rakudo-star@sha256:bc11825d1c1aa6fe562d07cf9bd9805cd3fabc9d635b86bd2901f5fd4567b050
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.0 MB (8032183 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d48015464217caa2c72d9e3f10a1d0691baaca84117bdccb1235488c508207c9`

```dockerfile
```

-	Layers:
	-	`sha256:3e1e3e9a296d5295705184dd2410fefe14795f5f5df3ef75ad212acd557577d5`  
		Last Modified: Sat, 19 Dec 2026 04:46:50 GMT  
		Size: 8.0 MB (8019386 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:86ff50cb22797fd0261eb2bad44d3a64103f5c1e2eb944bea87ddeab5405ce35`  
		Last Modified: Sat, 19 Dec 2026 04:46:49 GMT  
		Size: 12.8 KB (12797 bytes)  
		MIME: application/vnd.in-toto+json

## `rakudo-star:2026.09-trixie`

```console
$ docker pull rakudo-star@sha256:862c006fe9d2de7b12acd1965cef7fe618c706eddc1cf0370dca3e8f14a3a8c5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `rakudo-star:2026.09-trixie` - linux; amd64

```console
$ docker pull rakudo-star@sha256:e5fa6551af7fb42795cdb2d65d127dbe1f1659e6e55edb5557bde976389db505
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **182.9 MB (182905791 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ecd6385ec890a17f5944a09acc5c310e2d94b7dc9313726352adcc0be86609d5`
-	Default Command: `["raku"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:26:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:18:36 GMT
MAINTAINER AntonOks
# Sat, 19 Dec 2026 04:18:36 GMT
RUN groupadd -r raku && useradd -m -r -g raku raku # buildkit
# Sat, 19 Dec 2026 04:18:36 GMT
ARG rakudo_version=2026.09-01
# Sat, 19 Dec 2026 04:18:36 GMT
ENV rakudo_version=2026.09-01
# Sat, 19 Dec 2026 04:38:21 GMT
# ARGS: rakudo_version=2026.09-01
RUN buildDeps='         gcc         libc6-dev         make     '         url="https://rakudo.org/dl/star/rakudo-star-${rakudo_version}.tar.gz"     keyfp="3E7E3C6EAF916676AC549285A2919382E961E2EE"     pubkeyurl="https://rakudo.org/keys/rakudo_github_automation-${keyfp}.asc"     tmpdir="$(mktemp -d)"     && set -eux     && export GNUPGHOME="$tmpdir/gnupg"     && mkdir $GNUPGHOME     && apt-get update     && apt-get install -y --no-install-recommends $buildDeps     && rm -rf /var/lib/apt/lists/*     && mkdir ${tmpdir}/rakudo         && curl -fsSL ${url}.asc -o ${tmpdir}/rakudo.tar.gz.asc     && curl -fsSL $url -o ${tmpdir}/rakudo.tar.gz     && curl -fsSL $pubkeyurl -o ${tmpdir}/key.asc         && gpg --batch --import ${tmpdir}/key.asc     && gpg --batch --export $keyfp > ${tmpdir}/${keyfp}.asc     && rm -rf $GNUPGHOME     && mkdir $GNUPGHOME     && gpg --batch --import ${tmpdir}/${keyfp}.asc     && gpg --batch --verify ${tmpdir}/rakudo.tar.gz.asc ${tmpdir}/rakudo.tar.gz         && tar xzf ${tmpdir}/rakudo.tar.gz --strip-components=1 -C ${tmpdir}/rakudo     && (         cd ${tmpdir}/rakudo         && bash bin/rstar install -p /usr     )     && rm -rf $tmpdir     && apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 04:38:21 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/share/perl6/core/bin:/usr/share/perl6/site/bin:/usr/share/perl6/vendor/bin
# Sat, 19 Dec 2026 04:38:21 GMT
CMD ["raku"]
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
	-	`sha256:6eb3e9b46bd5e1dd86332f053adb9e913ad2a8563ecd9b3713239ccf2d1f63ec`  
		Last Modified: Sat, 19 Dec 2026 04:38:37 GMT  
		Size: 3.2 KB (3238 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:899fab42267ce35e6d28de0142e1be97197c6f2f901d40bfd5ee36a7683c0327`  
		Last Modified: Sat, 19 Dec 2026 04:38:38 GMT  
		Size: 39.8 MB (39766373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rakudo-star:2026.09-trixie` - unknown; unknown

```console
$ docker pull rakudo-star@sha256:60a445bc75a570d88680049a75f62cb7cad07a058b82df6a26f2c4870e0bdcd0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.9 MB (7853943 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3705677d55b6f5b556c65d0c04b972b8bd95f1314c30ac7b3838e596673ff0e0`

```dockerfile
```

-	Layers:
	-	`sha256:ee36643c8b8a7d6b59b83973d7b84649309b890bfa38c0c2666a025684d6cba0`  
		Last Modified: Sat, 19 Dec 2026 04:38:38 GMT  
		Size: 7.8 MB (7840950 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:26d92426d08d4835a122de58ae9116f863f9d570911e9cb8b994b9b245a2bff7`  
		Last Modified: Sat, 19 Dec 2026 04:38:37 GMT  
		Size: 13.0 KB (12993 bytes)  
		MIME: application/vnd.in-toto+json

### `rakudo-star:2026.09-trixie` - linux; arm64 variant v8

```console
$ docker pull rakudo-star@sha256:2f5136d6ea406b292d817797aec5ab57943b0dfc680c3c123fe7364f83fbf42c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **181.6 MB (181558717 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ab6b842f217655af62937855b4711b4a49be685704c0c36a6f6cd17216e00ed`
-	Default Command: `["raku"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:36:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:22:04 GMT
MAINTAINER AntonOks
# Sat, 19 Dec 2026 04:22:04 GMT
RUN groupadd -r raku && useradd -m -r -g raku raku # buildkit
# Sat, 19 Dec 2026 04:22:04 GMT
ARG rakudo_version=2026.09-01
# Sat, 19 Dec 2026 04:22:04 GMT
ENV rakudo_version=2026.09-01
# Sat, 19 Dec 2026 04:46:42 GMT
# ARGS: rakudo_version=2026.09-01
RUN buildDeps='         gcc         libc6-dev         make     '         url="https://rakudo.org/dl/star/rakudo-star-${rakudo_version}.tar.gz"     keyfp="3E7E3C6EAF916676AC549285A2919382E961E2EE"     pubkeyurl="https://rakudo.org/keys/rakudo_github_automation-${keyfp}.asc"     tmpdir="$(mktemp -d)"     && set -eux     && export GNUPGHOME="$tmpdir/gnupg"     && mkdir $GNUPGHOME     && apt-get update     && apt-get install -y --no-install-recommends $buildDeps     && rm -rf /var/lib/apt/lists/*     && mkdir ${tmpdir}/rakudo         && curl -fsSL ${url}.asc -o ${tmpdir}/rakudo.tar.gz.asc     && curl -fsSL $url -o ${tmpdir}/rakudo.tar.gz     && curl -fsSL $pubkeyurl -o ${tmpdir}/key.asc         && gpg --batch --import ${tmpdir}/key.asc     && gpg --batch --export $keyfp > ${tmpdir}/${keyfp}.asc     && rm -rf $GNUPGHOME     && mkdir $GNUPGHOME     && gpg --batch --import ${tmpdir}/${keyfp}.asc     && gpg --batch --verify ${tmpdir}/rakudo.tar.gz.asc ${tmpdir}/rakudo.tar.gz         && tar xzf ${tmpdir}/rakudo.tar.gz --strip-components=1 -C ${tmpdir}/rakudo     && (         cd ${tmpdir}/rakudo         && bash bin/rstar install -p /usr     )     && rm -rf $tmpdir     && apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 04:46:42 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/share/perl6/core/bin:/usr/share/perl6/site/bin:/usr/share/perl6/vendor/bin
# Sat, 19 Dec 2026 04:46:42 GMT
CMD ["raku"]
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
	-	`sha256:6e931cd2cdfe8b2bdb1df2ab8a23cfff7ae4be7703b21ad1d5b17bea2b899b63`  
		Last Modified: Sat, 19 Dec 2026 04:47:02 GMT  
		Size: 3.2 KB (3240 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b995e8c9a422a26a6a88acfc82ac4595625f822a58d031303a0e6f958b98dc72`  
		Last Modified: Sat, 19 Dec 2026 04:47:03 GMT  
		Size: 38.8 MB (38831625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rakudo-star:2026.09-trixie` - unknown; unknown

```console
$ docker pull rakudo-star@sha256:2675c424785eae5d9b8f6d0a1a8ad191a274cae98fbdddc4e98840ca4f89a455
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.9 MB (7861117 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df4803ed967635bd0b18d10487528fe9c7eefcb7cabb91e9d9ba38ce638fcd1e`

```dockerfile
```

-	Layers:
	-	`sha256:7c9f7ad8bb3c2aefbd3c489c0996a11be0976dd7f8f5215f5bb14167f038e9b1`  
		Last Modified: Sat, 19 Dec 2026 04:47:02 GMT  
		Size: 7.8 MB (7848018 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aae770b1c1ede797bf3bcc869836a8308624f783380e410fb786404561bc8294`  
		Last Modified: Sat, 19 Dec 2026 04:47:02 GMT  
		Size: 13.1 KB (13099 bytes)  
		MIME: application/vnd.in-toto+json

## `rakudo-star:alpine`

```console
$ docker pull rakudo-star@sha256:71f8fc74bfd7a921388c03b961f7aa0b072d75b33a606fed675542fa7a9f0ceb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `rakudo-star:alpine` - linux; amd64

```console
$ docker pull rakudo-star@sha256:c06f955ebf5dc376127797f886d91d265cc4b61f85b2f5150558df30697d72d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.4 MB (50435693 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ea521ae72e4175ebe2689acbb57a58b2d883410359172577a19e27ac84734fa`
-	Default Command: `["raku"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:53:37 GMT
RUN addgroup -S raku && adduser -S raku -G raku # buildkit
# Wed, 16 Dec 2026 03:12:44 GMT
ARG rakudo_version=2026.09-01
# Wed, 16 Dec 2026 03:12:44 GMT
ENV rakudo_version=2026.09-01
# Wed, 16 Dec 2026 03:12:44 GMT
# ARGS: rakudo_version=2026.09-01
RUN buildDeps='         bash         gcc         gnupg         libc-dev         make         perl     '         url="https://rakudo.org/dl/star/rakudo-star-${rakudo_version}.tar.gz"     keyfp="3E7E3C6EAF916676AC549285A2919382E961E2EE"     pubkeyurl="https://rakudo.org/keys/rakudo_github_automation-${keyfp}.asc"     tmpdir="$(mktemp -d)"     && set -eux     && export GNUPGHOME="${tmpdir}/gnupg"     && mkdir $GNUPGHOME     && apk add --no-cache --virtual .build-deps $buildDeps     && apk add --no-cache readline git     && mkdir ${tmpdir}/rakudo         && wget ${url}.asc -O ${tmpdir}/rakudo.tar.gz.asc     && wget $url -O ${tmpdir}/rakudo.tar.gz     && wget $pubkeyurl -O ${tmpdir}/key.asc         && gpg --batch --import ${tmpdir}/key.asc     && gpg --batch --export $keyfp > ${tmpdir}/${keyfp}.asc     && rm -rf $GNUPGHOME     && mkdir $GNUPGHOME     && gpg --batch --import ${tmpdir}/${keyfp}.asc     && gpg --batch --verify ${tmpdir}/rakudo.tar.gz.asc ${tmpdir}/rakudo.tar.gz         && tar xzf ${tmpdir}/rakudo.tar.gz --strip-components=1 -C ${tmpdir}/rakudo     && (         cd ${tmpdir}/rakudo         && bash bin/rstar install -p /usr     )     && rm -rf $tmpdir     && apk del --no-network .build-deps # buildkit
# Wed, 16 Dec 2026 03:12:44 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/share/perl6/core/bin:/usr/share/perl6/site/bin:/usr/share/perl6/vendor/bin
# Wed, 16 Dec 2026 03:12:44 GMT
CMD ["raku"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d3ec8a7577a245ebb75e9a32d44e6f03d7979eb4cfd628947995472c842f6f0`  
		Last Modified: Wed, 16 Dec 2026 03:12:55 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:430bfb5edb191d6692de678f89c0949989ee65084213a4b7b351c2b0f531a40b`  
		Last Modified: Wed, 16 Dec 2026 03:12:56 GMT  
		Size: 46.6 MB (46560923 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rakudo-star:alpine` - unknown; unknown

```console
$ docker pull rakudo-star@sha256:eb78564332061698a6483b2460b6843131129f89b15f131d0844d885cd670cfb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **210.6 KB (210596 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:626a630f08bf4533548f4512898ba5fe56e9138a0c0c08821781642e3cad1cc0`

```dockerfile
```

-	Layers:
	-	`sha256:21425f79fbb5cf9907f73348bd80118f2c60da3029d0b2d479612ff7e5e48957`  
		Last Modified: Wed, 16 Dec 2026 03:12:55 GMT  
		Size: 198.9 KB (198878 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:20c20fdcabe59a79c941d88211a8a354f42bf4414cf61724d5d1e50b718edc9e`  
		Last Modified: Wed, 16 Dec 2026 03:12:55 GMT  
		Size: 11.7 KB (11718 bytes)  
		MIME: application/vnd.in-toto+json

### `rakudo-star:alpine` - linux; arm64 variant v8

```console
$ docker pull rakudo-star@sha256:577ca77b961d6c8fb8ba6fa396ea1eb76b9a220733844aae627774872b7dd509
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.5 MB (50533269 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd161094b328bee63876aed3fe0a78cbd481861e7ba3c7b56ecf4527a0d07389`
-	Default Command: `["raku"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:02:55 GMT
RUN addgroup -S raku && adduser -S raku -G raku # buildkit
# Wed, 16 Dec 2026 03:28:12 GMT
ARG rakudo_version=2026.09-01
# Wed, 16 Dec 2026 03:28:12 GMT
ENV rakudo_version=2026.09-01
# Wed, 16 Dec 2026 03:28:12 GMT
# ARGS: rakudo_version=2026.09-01
RUN buildDeps='         bash         gcc         gnupg         libc-dev         make         perl     '         url="https://rakudo.org/dl/star/rakudo-star-${rakudo_version}.tar.gz"     keyfp="3E7E3C6EAF916676AC549285A2919382E961E2EE"     pubkeyurl="https://rakudo.org/keys/rakudo_github_automation-${keyfp}.asc"     tmpdir="$(mktemp -d)"     && set -eux     && export GNUPGHOME="${tmpdir}/gnupg"     && mkdir $GNUPGHOME     && apk add --no-cache --virtual .build-deps $buildDeps     && apk add --no-cache readline git     && mkdir ${tmpdir}/rakudo         && wget ${url}.asc -O ${tmpdir}/rakudo.tar.gz.asc     && wget $url -O ${tmpdir}/rakudo.tar.gz     && wget $pubkeyurl -O ${tmpdir}/key.asc         && gpg --batch --import ${tmpdir}/key.asc     && gpg --batch --export $keyfp > ${tmpdir}/${keyfp}.asc     && rm -rf $GNUPGHOME     && mkdir $GNUPGHOME     && gpg --batch --import ${tmpdir}/${keyfp}.asc     && gpg --batch --verify ${tmpdir}/rakudo.tar.gz.asc ${tmpdir}/rakudo.tar.gz         && tar xzf ${tmpdir}/rakudo.tar.gz --strip-components=1 -C ${tmpdir}/rakudo     && (         cd ${tmpdir}/rakudo         && bash bin/rstar install -p /usr     )     && rm -rf $tmpdir     && apk del --no-network .build-deps # buildkit
# Wed, 16 Dec 2026 03:28:12 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/share/perl6/core/bin:/usr/share/perl6/site/bin:/usr/share/perl6/vendor/bin
# Wed, 16 Dec 2026 03:28:12 GMT
CMD ["raku"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa6f95bf517ba1bf3e79240642e828b859713ff4407f5429a7a08f93f2095bc3`  
		Last Modified: Wed, 16 Dec 2026 03:28:25 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3784d7efd65d8c943205279cf596104718c7552ff19d97a49955af0c466c7f64`  
		Last Modified: Wed, 16 Dec 2026 03:28:26 GMT  
		Size: 46.3 MB (46323104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rakudo-star:alpine` - unknown; unknown

```console
$ docker pull rakudo-star@sha256:75d112885abbe5be7215cd8e98fc135e3221c53123499b8e37a852bb41fd43e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **210.1 KB (210110 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:00c8ed6000f2594074a78b3857765c82e58567affecc768bb913a28516ad87d3`

```dockerfile
```

-	Layers:
	-	`sha256:8e59087dc29eeb9cef076bc14888c75373e7a7e10fc6f1b5d4188e3fcacd658c`  
		Last Modified: Wed, 16 Dec 2026 03:28:25 GMT  
		Size: 198.3 KB (198297 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:00f6f8da390c644680884ca4433994b1f7da35769a3a62684843ec191ee904da`  
		Last Modified: Wed, 16 Dec 2026 03:28:25 GMT  
		Size: 11.8 KB (11813 bytes)  
		MIME: application/vnd.in-toto+json

## `rakudo-star:bookworm`

```console
$ docker pull rakudo-star@sha256:1ac0de4da67f8c3a5f5dc3be10e4810d372d16e8d4a5819345b79f6268815b29
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `rakudo-star:bookworm` - linux; amd64

```console
$ docker pull rakudo-star@sha256:4bc3ab4ac38aa0766dec651f19645efdd6140e2ee2a52e7e0e2b6734de2831dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **176.6 MB (176587288 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61f3aa4bf0478fcf94724659b6a9b970af66aff197208bc7b0a52f8ac95c0053`
-	Default Command: `["raku"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:26:09 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:19:47 GMT
MAINTAINER Rob Hoelz
# Sat, 19 Dec 2026 04:19:47 GMT
RUN groupadd -r raku && useradd -m -r -g raku raku # buildkit
# Sat, 19 Dec 2026 04:19:47 GMT
ARG rakudo_version=2026.09-01
# Sat, 19 Dec 2026 04:19:47 GMT
ENV rakudo_version=2026.09-01
# Sat, 19 Dec 2026 04:39:03 GMT
# ARGS: rakudo_version=2026.09-01
RUN buildDeps='         gcc         libc6-dev         make     '         url="https://rakudo.org/dl/star/rakudo-star-${rakudo_version}.tar.gz"     keyfp="3E7E3C6EAF916676AC549285A2919382E961E2EE"     pubkeyurl="https://rakudo.org/keys/rakudo_github_automation-${keyfp}.asc"     tmpdir="$(mktemp -d)"     && set -eux     && export GNUPGHOME="$tmpdir/gnupg"     && mkdir $GNUPGHOME     && apt-get update     && apt-get install -y --no-install-recommends $buildDeps     && rm -rf /var/lib/apt/lists/*     && mkdir ${tmpdir}/rakudo         && curl -fsSL ${url}.asc -o ${tmpdir}/rakudo.tar.gz.asc     && curl -fsSL $url -o ${tmpdir}/rakudo.tar.gz     && curl -fsSL $pubkeyurl -o ${tmpdir}/key.asc         && gpg --batch --import ${tmpdir}/key.asc     && gpg --batch --export $keyfp > ${tmpdir}/${keyfp}.asc     && rm -rf $GNUPGHOME     && mkdir $GNUPGHOME     && gpg --batch --import ${tmpdir}/${keyfp}.asc     && gpg --batch --verify ${tmpdir}/rakudo.tar.gz.asc ${tmpdir}/rakudo.tar.gz         && tar xzf ${tmpdir}/rakudo.tar.gz --strip-components=1 -C ${tmpdir}/rakudo     && (         cd ${tmpdir}/rakudo         && bash bin/rstar install -p /usr     )     && rm -rf $tmpdir     && apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 04:39:03 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/share/perl6/core/bin:/usr/share/perl6/site/bin:/usr/share/perl6/vendor/bin
# Sat, 19 Dec 2026 04:39:03 GMT
CMD ["raku"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed3691e25b330046d75e04544f29e59b59c6b0fd531b884644deae890d083a56`  
		Last Modified: Sat, 19 Dec 2026 03:26:30 GMT  
		Size: 64.4 MB (64432519 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e59c9f2baa8ba60d48e0065b46c956f4ea0f97a97f59be879a00542c60eb7de`  
		Last Modified: Sat, 19 Dec 2026 04:39:22 GMT  
		Size: 3.2 KB (3240 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:528e3e63362c1c031337cd3b19506daf7a805d8184e815f9f49b2995a0d4a30a`  
		Last Modified: Sat, 19 Dec 2026 04:39:23 GMT  
		Size: 39.7 MB (39744439 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rakudo-star:bookworm` - unknown; unknown

```console
$ docker pull rakudo-star@sha256:a14f6ed999151d97b4b9a3929ea2bc04d8446e502134e45895016ef50573c7a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.0 MB (8025696 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae9fed32f9dccbea9fcb68cc5d8498a14fcb53e14d59dc18ebc8797f03e1fade`

```dockerfile
```

-	Layers:
	-	`sha256:d75415c0e8c03c76311df7fef3d8c9e139b3e644b980ddcea838e55bbf80cf79`  
		Last Modified: Sat, 19 Dec 2026 04:39:22 GMT  
		Size: 8.0 MB (8012993 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2343169b743dcd69e3ea9b3b81e64238a72e2b6ccd6b0eef60c3e83cebec8865`  
		Last Modified: Sat, 19 Dec 2026 04:39:22 GMT  
		Size: 12.7 KB (12703 bytes)  
		MIME: application/vnd.in-toto+json

### `rakudo-star:bookworm` - linux; arm64 variant v8

```console
$ docker pull rakudo-star@sha256:c99ac486a36d30a8ad9b0f2412e04d18c33d4c1705c597689b42938ba97bf46c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **175.2 MB (175216027 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f0b96e45da110070ff388febef465165737d19941fa3a0368af7c01b1b8f657c`
-	Default Command: `["raku"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:44:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:35:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:22:04 GMT
MAINTAINER Rob Hoelz
# Sat, 19 Dec 2026 04:22:04 GMT
RUN groupadd -r raku && useradd -m -r -g raku raku # buildkit
# Sat, 19 Dec 2026 04:22:04 GMT
ARG rakudo_version=2026.09-01
# Sat, 19 Dec 2026 04:22:04 GMT
ENV rakudo_version=2026.09-01
# Sat, 19 Dec 2026 04:46:30 GMT
# ARGS: rakudo_version=2026.09-01
RUN buildDeps='         gcc         libc6-dev         make     '         url="https://rakudo.org/dl/star/rakudo-star-${rakudo_version}.tar.gz"     keyfp="3E7E3C6EAF916676AC549285A2919382E961E2EE"     pubkeyurl="https://rakudo.org/keys/rakudo_github_automation-${keyfp}.asc"     tmpdir="$(mktemp -d)"     && set -eux     && export GNUPGHOME="$tmpdir/gnupg"     && mkdir $GNUPGHOME     && apt-get update     && apt-get install -y --no-install-recommends $buildDeps     && rm -rf /var/lib/apt/lists/*     && mkdir ${tmpdir}/rakudo         && curl -fsSL ${url}.asc -o ${tmpdir}/rakudo.tar.gz.asc     && curl -fsSL $url -o ${tmpdir}/rakudo.tar.gz     && curl -fsSL $pubkeyurl -o ${tmpdir}/key.asc         && gpg --batch --import ${tmpdir}/key.asc     && gpg --batch --export $keyfp > ${tmpdir}/${keyfp}.asc     && rm -rf $GNUPGHOME     && mkdir $GNUPGHOME     && gpg --batch --import ${tmpdir}/${keyfp}.asc     && gpg --batch --verify ${tmpdir}/rakudo.tar.gz.asc ${tmpdir}/rakudo.tar.gz         && tar xzf ${tmpdir}/rakudo.tar.gz --strip-components=1 -C ${tmpdir}/rakudo     && (         cd ${tmpdir}/rakudo         && bash bin/rstar install -p /usr     )     && rm -rf $tmpdir     && apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 04:46:30 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/share/perl6/core/bin:/usr/share/perl6/site/bin:/usr/share/perl6/vendor/bin
# Sat, 19 Dec 2026 04:46:30 GMT
CMD ["raku"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e2dcdbb83190b2982a74ce37cdad0665e06f439777b45bcda1ad8ded3889116`  
		Last Modified: Sat, 19 Dec 2026 02:45:05 GMT  
		Size: 23.4 MB (23440423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:462a9581d6a790fc9821b1de2d78a7300a9044759c8a2c74b4aabb0f130077e2`  
		Last Modified: Sat, 19 Dec 2026 03:36:14 GMT  
		Size: 64.5 MB (64528176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11db96037416146ca8015215f01b4fdaea8687b24b3808cb38ab99dddb839b3c`  
		Last Modified: Sat, 19 Dec 2026 04:46:49 GMT  
		Size: 3.2 KB (3239 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3b485de17109dbc3ee2d4f69505cdb77f9369bae11b41d3d453031c69738cf9`  
		Last Modified: Sat, 19 Dec 2026 04:46:50 GMT  
		Size: 38.8 MB (38812852 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rakudo-star:bookworm` - unknown; unknown

```console
$ docker pull rakudo-star@sha256:bc11825d1c1aa6fe562d07cf9bd9805cd3fabc9d635b86bd2901f5fd4567b050
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.0 MB (8032183 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d48015464217caa2c72d9e3f10a1d0691baaca84117bdccb1235488c508207c9`

```dockerfile
```

-	Layers:
	-	`sha256:3e1e3e9a296d5295705184dd2410fefe14795f5f5df3ef75ad212acd557577d5`  
		Last Modified: Sat, 19 Dec 2026 04:46:50 GMT  
		Size: 8.0 MB (8019386 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:86ff50cb22797fd0261eb2bad44d3a64103f5c1e2eb944bea87ddeab5405ce35`  
		Last Modified: Sat, 19 Dec 2026 04:46:49 GMT  
		Size: 12.8 KB (12797 bytes)  
		MIME: application/vnd.in-toto+json

## `rakudo-star:latest`

```console
$ docker pull rakudo-star@sha256:862c006fe9d2de7b12acd1965cef7fe618c706eddc1cf0370dca3e8f14a3a8c5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `rakudo-star:latest` - linux; amd64

```console
$ docker pull rakudo-star@sha256:e5fa6551af7fb42795cdb2d65d127dbe1f1659e6e55edb5557bde976389db505
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **182.9 MB (182905791 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ecd6385ec890a17f5944a09acc5c310e2d94b7dc9313726352adcc0be86609d5`
-	Default Command: `["raku"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:26:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:18:36 GMT
MAINTAINER AntonOks
# Sat, 19 Dec 2026 04:18:36 GMT
RUN groupadd -r raku && useradd -m -r -g raku raku # buildkit
# Sat, 19 Dec 2026 04:18:36 GMT
ARG rakudo_version=2026.09-01
# Sat, 19 Dec 2026 04:18:36 GMT
ENV rakudo_version=2026.09-01
# Sat, 19 Dec 2026 04:38:21 GMT
# ARGS: rakudo_version=2026.09-01
RUN buildDeps='         gcc         libc6-dev         make     '         url="https://rakudo.org/dl/star/rakudo-star-${rakudo_version}.tar.gz"     keyfp="3E7E3C6EAF916676AC549285A2919382E961E2EE"     pubkeyurl="https://rakudo.org/keys/rakudo_github_automation-${keyfp}.asc"     tmpdir="$(mktemp -d)"     && set -eux     && export GNUPGHOME="$tmpdir/gnupg"     && mkdir $GNUPGHOME     && apt-get update     && apt-get install -y --no-install-recommends $buildDeps     && rm -rf /var/lib/apt/lists/*     && mkdir ${tmpdir}/rakudo         && curl -fsSL ${url}.asc -o ${tmpdir}/rakudo.tar.gz.asc     && curl -fsSL $url -o ${tmpdir}/rakudo.tar.gz     && curl -fsSL $pubkeyurl -o ${tmpdir}/key.asc         && gpg --batch --import ${tmpdir}/key.asc     && gpg --batch --export $keyfp > ${tmpdir}/${keyfp}.asc     && rm -rf $GNUPGHOME     && mkdir $GNUPGHOME     && gpg --batch --import ${tmpdir}/${keyfp}.asc     && gpg --batch --verify ${tmpdir}/rakudo.tar.gz.asc ${tmpdir}/rakudo.tar.gz         && tar xzf ${tmpdir}/rakudo.tar.gz --strip-components=1 -C ${tmpdir}/rakudo     && (         cd ${tmpdir}/rakudo         && bash bin/rstar install -p /usr     )     && rm -rf $tmpdir     && apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 04:38:21 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/share/perl6/core/bin:/usr/share/perl6/site/bin:/usr/share/perl6/vendor/bin
# Sat, 19 Dec 2026 04:38:21 GMT
CMD ["raku"]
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
	-	`sha256:6eb3e9b46bd5e1dd86332f053adb9e913ad2a8563ecd9b3713239ccf2d1f63ec`  
		Last Modified: Sat, 19 Dec 2026 04:38:37 GMT  
		Size: 3.2 KB (3238 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:899fab42267ce35e6d28de0142e1be97197c6f2f901d40bfd5ee36a7683c0327`  
		Last Modified: Sat, 19 Dec 2026 04:38:38 GMT  
		Size: 39.8 MB (39766373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rakudo-star:latest` - unknown; unknown

```console
$ docker pull rakudo-star@sha256:60a445bc75a570d88680049a75f62cb7cad07a058b82df6a26f2c4870e0bdcd0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.9 MB (7853943 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3705677d55b6f5b556c65d0c04b972b8bd95f1314c30ac7b3838e596673ff0e0`

```dockerfile
```

-	Layers:
	-	`sha256:ee36643c8b8a7d6b59b83973d7b84649309b890bfa38c0c2666a025684d6cba0`  
		Last Modified: Sat, 19 Dec 2026 04:38:38 GMT  
		Size: 7.8 MB (7840950 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:26d92426d08d4835a122de58ae9116f863f9d570911e9cb8b994b9b245a2bff7`  
		Last Modified: Sat, 19 Dec 2026 04:38:37 GMT  
		Size: 13.0 KB (12993 bytes)  
		MIME: application/vnd.in-toto+json

### `rakudo-star:latest` - linux; arm64 variant v8

```console
$ docker pull rakudo-star@sha256:2f5136d6ea406b292d817797aec5ab57943b0dfc680c3c123fe7364f83fbf42c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **181.6 MB (181558717 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ab6b842f217655af62937855b4711b4a49be685704c0c36a6f6cd17216e00ed`
-	Default Command: `["raku"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:36:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:22:04 GMT
MAINTAINER AntonOks
# Sat, 19 Dec 2026 04:22:04 GMT
RUN groupadd -r raku && useradd -m -r -g raku raku # buildkit
# Sat, 19 Dec 2026 04:22:04 GMT
ARG rakudo_version=2026.09-01
# Sat, 19 Dec 2026 04:22:04 GMT
ENV rakudo_version=2026.09-01
# Sat, 19 Dec 2026 04:46:42 GMT
# ARGS: rakudo_version=2026.09-01
RUN buildDeps='         gcc         libc6-dev         make     '         url="https://rakudo.org/dl/star/rakudo-star-${rakudo_version}.tar.gz"     keyfp="3E7E3C6EAF916676AC549285A2919382E961E2EE"     pubkeyurl="https://rakudo.org/keys/rakudo_github_automation-${keyfp}.asc"     tmpdir="$(mktemp -d)"     && set -eux     && export GNUPGHOME="$tmpdir/gnupg"     && mkdir $GNUPGHOME     && apt-get update     && apt-get install -y --no-install-recommends $buildDeps     && rm -rf /var/lib/apt/lists/*     && mkdir ${tmpdir}/rakudo         && curl -fsSL ${url}.asc -o ${tmpdir}/rakudo.tar.gz.asc     && curl -fsSL $url -o ${tmpdir}/rakudo.tar.gz     && curl -fsSL $pubkeyurl -o ${tmpdir}/key.asc         && gpg --batch --import ${tmpdir}/key.asc     && gpg --batch --export $keyfp > ${tmpdir}/${keyfp}.asc     && rm -rf $GNUPGHOME     && mkdir $GNUPGHOME     && gpg --batch --import ${tmpdir}/${keyfp}.asc     && gpg --batch --verify ${tmpdir}/rakudo.tar.gz.asc ${tmpdir}/rakudo.tar.gz         && tar xzf ${tmpdir}/rakudo.tar.gz --strip-components=1 -C ${tmpdir}/rakudo     && (         cd ${tmpdir}/rakudo         && bash bin/rstar install -p /usr     )     && rm -rf $tmpdir     && apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 04:46:42 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/share/perl6/core/bin:/usr/share/perl6/site/bin:/usr/share/perl6/vendor/bin
# Sat, 19 Dec 2026 04:46:42 GMT
CMD ["raku"]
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
	-	`sha256:6e931cd2cdfe8b2bdb1df2ab8a23cfff7ae4be7703b21ad1d5b17bea2b899b63`  
		Last Modified: Sat, 19 Dec 2026 04:47:02 GMT  
		Size: 3.2 KB (3240 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b995e8c9a422a26a6a88acfc82ac4595625f822a58d031303a0e6f958b98dc72`  
		Last Modified: Sat, 19 Dec 2026 04:47:03 GMT  
		Size: 38.8 MB (38831625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rakudo-star:latest` - unknown; unknown

```console
$ docker pull rakudo-star@sha256:2675c424785eae5d9b8f6d0a1a8ad191a274cae98fbdddc4e98840ca4f89a455
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.9 MB (7861117 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df4803ed967635bd0b18d10487528fe9c7eefcb7cabb91e9d9ba38ce638fcd1e`

```dockerfile
```

-	Layers:
	-	`sha256:7c9f7ad8bb3c2aefbd3c489c0996a11be0976dd7f8f5215f5bb14167f038e9b1`  
		Last Modified: Sat, 19 Dec 2026 04:47:02 GMT  
		Size: 7.8 MB (7848018 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aae770b1c1ede797bf3bcc869836a8308624f783380e410fb786404561bc8294`  
		Last Modified: Sat, 19 Dec 2026 04:47:02 GMT  
		Size: 13.1 KB (13099 bytes)  
		MIME: application/vnd.in-toto+json

## `rakudo-star:trixie`

```console
$ docker pull rakudo-star@sha256:862c006fe9d2de7b12acd1965cef7fe618c706eddc1cf0370dca3e8f14a3a8c5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `rakudo-star:trixie` - linux; amd64

```console
$ docker pull rakudo-star@sha256:e5fa6551af7fb42795cdb2d65d127dbe1f1659e6e55edb5557bde976389db505
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **182.9 MB (182905791 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ecd6385ec890a17f5944a09acc5c310e2d94b7dc9313726352adcc0be86609d5`
-	Default Command: `["raku"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:26:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:18:36 GMT
MAINTAINER AntonOks
# Sat, 19 Dec 2026 04:18:36 GMT
RUN groupadd -r raku && useradd -m -r -g raku raku # buildkit
# Sat, 19 Dec 2026 04:18:36 GMT
ARG rakudo_version=2026.09-01
# Sat, 19 Dec 2026 04:18:36 GMT
ENV rakudo_version=2026.09-01
# Sat, 19 Dec 2026 04:38:21 GMT
# ARGS: rakudo_version=2026.09-01
RUN buildDeps='         gcc         libc6-dev         make     '         url="https://rakudo.org/dl/star/rakudo-star-${rakudo_version}.tar.gz"     keyfp="3E7E3C6EAF916676AC549285A2919382E961E2EE"     pubkeyurl="https://rakudo.org/keys/rakudo_github_automation-${keyfp}.asc"     tmpdir="$(mktemp -d)"     && set -eux     && export GNUPGHOME="$tmpdir/gnupg"     && mkdir $GNUPGHOME     && apt-get update     && apt-get install -y --no-install-recommends $buildDeps     && rm -rf /var/lib/apt/lists/*     && mkdir ${tmpdir}/rakudo         && curl -fsSL ${url}.asc -o ${tmpdir}/rakudo.tar.gz.asc     && curl -fsSL $url -o ${tmpdir}/rakudo.tar.gz     && curl -fsSL $pubkeyurl -o ${tmpdir}/key.asc         && gpg --batch --import ${tmpdir}/key.asc     && gpg --batch --export $keyfp > ${tmpdir}/${keyfp}.asc     && rm -rf $GNUPGHOME     && mkdir $GNUPGHOME     && gpg --batch --import ${tmpdir}/${keyfp}.asc     && gpg --batch --verify ${tmpdir}/rakudo.tar.gz.asc ${tmpdir}/rakudo.tar.gz         && tar xzf ${tmpdir}/rakudo.tar.gz --strip-components=1 -C ${tmpdir}/rakudo     && (         cd ${tmpdir}/rakudo         && bash bin/rstar install -p /usr     )     && rm -rf $tmpdir     && apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 04:38:21 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/share/perl6/core/bin:/usr/share/perl6/site/bin:/usr/share/perl6/vendor/bin
# Sat, 19 Dec 2026 04:38:21 GMT
CMD ["raku"]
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
	-	`sha256:6eb3e9b46bd5e1dd86332f053adb9e913ad2a8563ecd9b3713239ccf2d1f63ec`  
		Last Modified: Sat, 19 Dec 2026 04:38:37 GMT  
		Size: 3.2 KB (3238 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:899fab42267ce35e6d28de0142e1be97197c6f2f901d40bfd5ee36a7683c0327`  
		Last Modified: Sat, 19 Dec 2026 04:38:38 GMT  
		Size: 39.8 MB (39766373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rakudo-star:trixie` - unknown; unknown

```console
$ docker pull rakudo-star@sha256:60a445bc75a570d88680049a75f62cb7cad07a058b82df6a26f2c4870e0bdcd0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.9 MB (7853943 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3705677d55b6f5b556c65d0c04b972b8bd95f1314c30ac7b3838e596673ff0e0`

```dockerfile
```

-	Layers:
	-	`sha256:ee36643c8b8a7d6b59b83973d7b84649309b890bfa38c0c2666a025684d6cba0`  
		Last Modified: Sat, 19 Dec 2026 04:38:38 GMT  
		Size: 7.8 MB (7840950 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:26d92426d08d4835a122de58ae9116f863f9d570911e9cb8b994b9b245a2bff7`  
		Last Modified: Sat, 19 Dec 2026 04:38:37 GMT  
		Size: 13.0 KB (12993 bytes)  
		MIME: application/vnd.in-toto+json

### `rakudo-star:trixie` - linux; arm64 variant v8

```console
$ docker pull rakudo-star@sha256:2f5136d6ea406b292d817797aec5ab57943b0dfc680c3c123fe7364f83fbf42c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **181.6 MB (181558717 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ab6b842f217655af62937855b4711b4a49be685704c0c36a6f6cd17216e00ed`
-	Default Command: `["raku"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:36:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:22:04 GMT
MAINTAINER AntonOks
# Sat, 19 Dec 2026 04:22:04 GMT
RUN groupadd -r raku && useradd -m -r -g raku raku # buildkit
# Sat, 19 Dec 2026 04:22:04 GMT
ARG rakudo_version=2026.09-01
# Sat, 19 Dec 2026 04:22:04 GMT
ENV rakudo_version=2026.09-01
# Sat, 19 Dec 2026 04:46:42 GMT
# ARGS: rakudo_version=2026.09-01
RUN buildDeps='         gcc         libc6-dev         make     '         url="https://rakudo.org/dl/star/rakudo-star-${rakudo_version}.tar.gz"     keyfp="3E7E3C6EAF916676AC549285A2919382E961E2EE"     pubkeyurl="https://rakudo.org/keys/rakudo_github_automation-${keyfp}.asc"     tmpdir="$(mktemp -d)"     && set -eux     && export GNUPGHOME="$tmpdir/gnupg"     && mkdir $GNUPGHOME     && apt-get update     && apt-get install -y --no-install-recommends $buildDeps     && rm -rf /var/lib/apt/lists/*     && mkdir ${tmpdir}/rakudo         && curl -fsSL ${url}.asc -o ${tmpdir}/rakudo.tar.gz.asc     && curl -fsSL $url -o ${tmpdir}/rakudo.tar.gz     && curl -fsSL $pubkeyurl -o ${tmpdir}/key.asc         && gpg --batch --import ${tmpdir}/key.asc     && gpg --batch --export $keyfp > ${tmpdir}/${keyfp}.asc     && rm -rf $GNUPGHOME     && mkdir $GNUPGHOME     && gpg --batch --import ${tmpdir}/${keyfp}.asc     && gpg --batch --verify ${tmpdir}/rakudo.tar.gz.asc ${tmpdir}/rakudo.tar.gz         && tar xzf ${tmpdir}/rakudo.tar.gz --strip-components=1 -C ${tmpdir}/rakudo     && (         cd ${tmpdir}/rakudo         && bash bin/rstar install -p /usr     )     && rm -rf $tmpdir     && apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 04:46:42 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/share/perl6/core/bin:/usr/share/perl6/site/bin:/usr/share/perl6/vendor/bin
# Sat, 19 Dec 2026 04:46:42 GMT
CMD ["raku"]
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
	-	`sha256:6e931cd2cdfe8b2bdb1df2ab8a23cfff7ae4be7703b21ad1d5b17bea2b899b63`  
		Last Modified: Sat, 19 Dec 2026 04:47:02 GMT  
		Size: 3.2 KB (3240 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b995e8c9a422a26a6a88acfc82ac4595625f822a58d031303a0e6f958b98dc72`  
		Last Modified: Sat, 19 Dec 2026 04:47:03 GMT  
		Size: 38.8 MB (38831625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rakudo-star:trixie` - unknown; unknown

```console
$ docker pull rakudo-star@sha256:2675c424785eae5d9b8f6d0a1a8ad191a274cae98fbdddc4e98840ca4f89a455
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.9 MB (7861117 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df4803ed967635bd0b18d10487528fe9c7eefcb7cabb91e9d9ba38ce638fcd1e`

```dockerfile
```

-	Layers:
	-	`sha256:7c9f7ad8bb3c2aefbd3c489c0996a11be0976dd7f8f5215f5bb14167f038e9b1`  
		Last Modified: Sat, 19 Dec 2026 04:47:02 GMT  
		Size: 7.8 MB (7848018 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aae770b1c1ede797bf3bcc869836a8308624f783380e410fb786404561bc8294`  
		Last Modified: Sat, 19 Dec 2026 04:47:02 GMT  
		Size: 13.1 KB (13099 bytes)  
		MIME: application/vnd.in-toto+json
