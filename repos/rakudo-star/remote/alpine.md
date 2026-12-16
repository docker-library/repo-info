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
