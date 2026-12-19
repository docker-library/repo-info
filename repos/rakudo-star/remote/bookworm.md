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
