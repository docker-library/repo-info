## `rakudo-star:alpine`

```console
$ docker pull rakudo-star@sha256:5c2103f90c428e2d809aceac7cd0b15070de9ea02f409ed5dcc5be84f5541381
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `rakudo-star:alpine` - linux; amd64

```console
$ docker pull rakudo-star@sha256:16f9c49cb1e07b5e67b835ebb55286ef207ca2eb14897d04235a353b85ea5570
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.4 MB (50406429 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e1e8ce58cf485f4da8e813cf1783785ee7774148b00e54296afaea673dfbccd`
-	Default Command: `["raku"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 02:08:56 GMT
RUN addgroup -S raku && adduser -S raku -G raku # buildkit
# Fri, 04 Dec 2026 02:29:43 GMT
ARG rakudo_version=2026.09-01
# Fri, 04 Dec 2026 02:29:43 GMT
ENV rakudo_version=2026.09-01
# Fri, 04 Dec 2026 02:29:43 GMT
# ARGS: rakudo_version=2026.09-01
RUN buildDeps='         bash         gcc         gnupg         libc-dev         make         perl     '         url="https://rakudo.org/dl/star/rakudo-star-${rakudo_version}.tar.gz"     keyfp="3E7E3C6EAF916676AC549285A2919382E961E2EE"     pubkeyurl="https://rakudo.org/keys/rakudo_github_automation-${keyfp}.asc"     tmpdir="$(mktemp -d)"     && set -eux     && export GNUPGHOME="${tmpdir}/gnupg"     && mkdir $GNUPGHOME     && apk add --no-cache --virtual .build-deps $buildDeps     && apk add --no-cache readline git     && mkdir ${tmpdir}/rakudo         && wget ${url}.asc -O ${tmpdir}/rakudo.tar.gz.asc     && wget $url -O ${tmpdir}/rakudo.tar.gz     && wget $pubkeyurl -O ${tmpdir}/key.asc         && gpg --batch --import ${tmpdir}/key.asc     && gpg --batch --export $keyfp > ${tmpdir}/${keyfp}.asc     && rm -rf $GNUPGHOME     && mkdir $GNUPGHOME     && gpg --batch --import ${tmpdir}/${keyfp}.asc     && gpg --batch --verify ${tmpdir}/rakudo.tar.gz.asc ${tmpdir}/rakudo.tar.gz         && tar xzf ${tmpdir}/rakudo.tar.gz --strip-components=1 -C ${tmpdir}/rakudo     && (         cd ${tmpdir}/rakudo         && bash bin/rstar install -p /usr     )     && rm -rf $tmpdir     && apk del --no-network .build-deps # buildkit
# Fri, 04 Dec 2026 02:29:43 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/share/perl6/core/bin:/usr/share/perl6/site/bin:/usr/share/perl6/vendor/bin
# Fri, 04 Dec 2026 02:29:43 GMT
CMD ["raku"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:011c8ab4807cca93dc0e0c098eeefb172f46ee2d98a275cec47fa6b1b306b151`  
		Last Modified: Fri, 04 Dec 2026 02:29:54 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73eed380c734d622950c2cc6dd4d7a69546ca91269034937c2965c142b0f9075`  
		Last Modified: Fri, 04 Dec 2026 02:29:56 GMT  
		Size: 46.5 MB (46535392 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rakudo-star:alpine` - unknown; unknown

```console
$ docker pull rakudo-star@sha256:f732945892fd9c3ed159bc68d1287fa99a7ad2573ef4edf98c3ed5260ab42b97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **197.9 KB (197864 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a731c6c232f418fd60a2a2164df7253f295ed44a6948659a22db3c02c8d9a784`

```dockerfile
```

-	Layers:
	-	`sha256:67acf92ef9260080a37eb5a12f763dca4be60bf4c356348596149c20afba132d`  
		Last Modified: Fri, 04 Dec 2026 02:29:54 GMT  
		Size: 186.1 KB (186146 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e573d8cda7283bd91bb18982f0147b8dd3142b7cf82d8aeeaa7af6e05abde513`  
		Last Modified: Fri, 04 Dec 2026 02:29:54 GMT  
		Size: 11.7 KB (11718 bytes)  
		MIME: application/vnd.in-toto+json

### `rakudo-star:alpine` - linux; arm64 variant v8

```console
$ docker pull rakudo-star@sha256:af5aa4ce927c81d0634cb2a26915585cab3d6c6836a41024d158857acf4daecd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.5 MB (50515891 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3f7a56080f99201a06e120754e531dd93670c1f89b4d3b624b87a14ea67de325`
-	Default Command: `["raku"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 02:08:51 GMT
RUN addgroup -S raku && adduser -S raku -G raku # buildkit
# Fri, 04 Dec 2026 02:34:06 GMT
ARG rakudo_version=2026.09-01
# Fri, 04 Dec 2026 02:34:06 GMT
ENV rakudo_version=2026.09-01
# Fri, 04 Dec 2026 02:34:06 GMT
# ARGS: rakudo_version=2026.09-01
RUN buildDeps='         bash         gcc         gnupg         libc-dev         make         perl     '         url="https://rakudo.org/dl/star/rakudo-star-${rakudo_version}.tar.gz"     keyfp="3E7E3C6EAF916676AC549285A2919382E961E2EE"     pubkeyurl="https://rakudo.org/keys/rakudo_github_automation-${keyfp}.asc"     tmpdir="$(mktemp -d)"     && set -eux     && export GNUPGHOME="${tmpdir}/gnupg"     && mkdir $GNUPGHOME     && apk add --no-cache --virtual .build-deps $buildDeps     && apk add --no-cache readline git     && mkdir ${tmpdir}/rakudo         && wget ${url}.asc -O ${tmpdir}/rakudo.tar.gz.asc     && wget $url -O ${tmpdir}/rakudo.tar.gz     && wget $pubkeyurl -O ${tmpdir}/key.asc         && gpg --batch --import ${tmpdir}/key.asc     && gpg --batch --export $keyfp > ${tmpdir}/${keyfp}.asc     && rm -rf $GNUPGHOME     && mkdir $GNUPGHOME     && gpg --batch --import ${tmpdir}/${keyfp}.asc     && gpg --batch --verify ${tmpdir}/rakudo.tar.gz.asc ${tmpdir}/rakudo.tar.gz         && tar xzf ${tmpdir}/rakudo.tar.gz --strip-components=1 -C ${tmpdir}/rakudo     && (         cd ${tmpdir}/rakudo         && bash bin/rstar install -p /usr     )     && rm -rf $tmpdir     && apk del --no-network .build-deps # buildkit
# Fri, 04 Dec 2026 02:34:06 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/share/perl6/core/bin:/usr/share/perl6/site/bin:/usr/share/perl6/vendor/bin
# Fri, 04 Dec 2026 02:34:06 GMT
CMD ["raku"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70b986a3abd4bf0c2fc6b69b96ae107aa556bf9c075c1d2afb00ae8ffc47bb06`  
		Last Modified: Fri, 04 Dec 2026 02:34:17 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7dee13a17def95445dd97d64d28257d650942cd54af156cbf5377d61470fd7ef`  
		Last Modified: Fri, 04 Dec 2026 02:34:19 GMT  
		Size: 46.3 MB (46309619 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rakudo-star:alpine` - unknown; unknown

```console
$ docker pull rakudo-star@sha256:8d78e920d564b735c3b4abb804a83d85d3b5009b685e44ee3659aa503d66371b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **197.3 KB (197340 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6add8e80555eb641ba12d6e7f923ee4678eb2409b033b6a83ae23f5df861a58`

```dockerfile
```

-	Layers:
	-	`sha256:75e4e43ac697e1ad7e9ae8f8ae6bd8c4a1cf735c3ddc9e999984f53d13bdc3e7`  
		Last Modified: Fri, 04 Dec 2026 02:34:17 GMT  
		Size: 185.5 KB (185528 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1de240d1b4afeed618103e2186c659613f4cbd656dd404d6907196f406bedb28`  
		Last Modified: Fri, 04 Dec 2026 02:34:17 GMT  
		Size: 11.8 KB (11812 bytes)  
		MIME: application/vnd.in-toto+json
