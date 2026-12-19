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
