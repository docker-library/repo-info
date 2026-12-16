<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `varnish`

-	[`varnish:9`](#varnish9)
-	[`varnish:9.0`](#varnish90)
-	[`varnish:9.0.5`](#varnish905)
-	[`varnish:9.0.5-2`](#varnish905-2)
-	[`varnish:9.1`](#varnish91)
-	[`varnish:9.1.1`](#varnish911)
-	[`varnish:9.1.1-1`](#varnish911-1)
-	[`varnish:fresh`](#varnishfresh)
-	[`varnish:latest`](#varnishlatest)
-	[`varnish:old`](#varnishold)
-	[`varnish:stable`](#varnishstable)

## `varnish:9`

```console
$ docker pull varnish@sha256:cc731e4a88c4b6771c2d88983965ed766c24bc4fa2e78d3160b70dd76b9e628f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `varnish:9` - linux; amd64

```console
$ docker pull varnish@sha256:1a5519adce05ff61af80f9c74a8dcc4e0bc272a916b213f8a5dbf5a87f3a6e05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.2 MB (142233158 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb824c3ac1f94ab7380bb69ff5bb63c68ef45fda532d74d50afa447698e66460`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:43:46 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Mon, 14 Dec 2026 21:43:46 GMT
ARG VARNISH_VERSION_NUMBER=9.1.1-1
# Mon, 14 Dec 2026 21:43:46 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Mon, 14 Dec 2026 21:43:46 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Mon, 14 Dec 2026 21:43:46 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Mon, 14 Dec 2026 21:43:46 GMT
ENV VARNISH_SIZE=100M
# Mon, 14 Dec 2026 21:43:46 GMT
ENV VSM_NOPID=1
# Mon, 14 Dec 2026 21:43:46 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.1.1-1 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
WORKDIR /etc/varnish
# Mon, 14 Dec 2026 21:43:46 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
COPY index.html /var/www/html/ # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Mon, 14 Dec 2026 21:43:46 GMT
USER varnish
# Mon, 14 Dec 2026 21:43:46 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Mon, 14 Dec 2026 21:43:46 GMT
CMD []
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dca8f9c1897cd24cf7f86e972bce23a5919d1aee21a05374ea2844b73b2756e5`  
		Last Modified: Mon, 14 Dec 2026 21:44:02 GMT  
		Size: 112.4 MB (112387884 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbbfd49b568b725b1b6931e51c40c0bd9526224470c41d07590fe676ad4c5650`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 701.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df7cd2a678f846c1e8e150b3d32a3058a1ddced332d1953abb2b99dcd6feab38`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 1.0 KB (1008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6dde80dd7bdbbaef18a863296429a399c861b28c1639f4d9a73a1306afa96dcc`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 1.4 KB (1351 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:9` - unknown; unknown

```console
$ docker pull varnish@sha256:40f1fe1c71cac05ab1c3a6530019aeaa390857a7346f5f70500af015115c403b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.0 KB (21044 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2728e585da69b948b3e9181c312e6407751faf20acebf157419d832ba9080a7e`

```dockerfile
```

-	Layers:
	-	`sha256:c36df82d4c55cb137d01d1d45be3df5c08ae09fb1d0c38d0ae8114c3d056edbd`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 21.0 KB (21044 bytes)  
		MIME: application/vnd.in-toto+json

### `varnish:9` - linux; arm64 variant v8

```console
$ docker pull varnish@sha256:514f5b81d42b2bd14afcdb45a196cb8f59c1962379d1a3f73cb761d02139cfcf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **135.7 MB (135717423 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fd2f42421265fc30ec8e5580d071c4bead545cc10c691e5c9b9f31fbc90e6c2`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:40:55 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Mon, 14 Dec 2026 21:40:55 GMT
ARG VARNISH_VERSION_NUMBER=9.1.1-1
# Mon, 14 Dec 2026 21:40:55 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Mon, 14 Dec 2026 21:40:55 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Mon, 14 Dec 2026 21:40:55 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Mon, 14 Dec 2026 21:40:55 GMT
ENV VARNISH_SIZE=100M
# Mon, 14 Dec 2026 21:40:55 GMT
ENV VSM_NOPID=1
# Mon, 14 Dec 2026 21:40:55 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.1.1-1 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
WORKDIR /etc/varnish
# Mon, 14 Dec 2026 21:40:55 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
COPY index.html /var/www/html/ # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Mon, 14 Dec 2026 21:40:55 GMT
USER varnish
# Mon, 14 Dec 2026 21:40:55 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Mon, 14 Dec 2026 21:40:55 GMT
CMD []
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71b1adee68c967dcd526c1c58f856959d65eb2cdde536194ec1fd4e2ff6964f3`  
		Last Modified: Mon, 14 Dec 2026 21:41:11 GMT  
		Size: 105.5 MB (105516298 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c149f57dd5d0fee471039946c45d060d28ccd10cb5b55c66f270e86cb60cbb5`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 701.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a53e2d46bf0671816377b1ad0ba18efb7531fb8d23bcd522e4465d53de48255c`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 1.0 KB (1008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70cce56e78e8402fea2a7612240c58099c0e8b9ec6ccc1e982a0a3315c01beb5`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 1.4 KB (1350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:9` - unknown; unknown

```console
$ docker pull varnish@sha256:e9ea145ad7ab23b6b967e8249d151ef2ef3ae25c7059e1705a617b06dfa1ad2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.2 KB (21184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bda18e114f6ee5843564aed7a60e7d54f6fab75a2ce5b594a379be64428f8b9f`

```dockerfile
```

-	Layers:
	-	`sha256:d4b2cd0b959f9eddd4fe9389a54f435127601f237354117f814d3dd6c7df12cf`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 21.2 KB (21184 bytes)  
		MIME: application/vnd.in-toto+json

## `varnish:9.0`

```console
$ docker pull varnish@sha256:ee435b5aa2589ee99efa235d4160b5d22251ae3a3e7f59b6285e6394093e5c3b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `varnish:9.0` - linux; amd64

```console
$ docker pull varnish@sha256:99bc34cb793fc33823430ceec67c065547eaf57592172dcc6832212c5d37cdee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **141.1 MB (141072420 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:658306a9f9fce9c11bab4652ee2b7238cdddfeb14f32234c5a2369ed87d00f12`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 15 Dec 2026 20:45:47 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Tue, 15 Dec 2026 20:45:47 GMT
ARG VARNISH_VERSION_NUMBER=9.0.5-2
# Tue, 15 Dec 2026 20:45:47 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Tue, 15 Dec 2026 20:45:47 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Tue, 15 Dec 2026 20:45:47 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Tue, 15 Dec 2026 20:45:47 GMT
ENV VARNISH_SIZE=100M
# Tue, 15 Dec 2026 20:45:47 GMT
ENV VSM_NOPID=1
# Tue, 15 Dec 2026 20:45:47 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.0.5-2 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Tue, 15 Dec 2026 20:45:47 GMT
WORKDIR /etc/varnish
# Tue, 15 Dec 2026 20:45:47 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Tue, 15 Dec 2026 20:45:47 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Tue, 15 Dec 2026 20:45:47 GMT
COPY index.html /var/www/html/ # buildkit
# Tue, 15 Dec 2026 20:45:47 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Tue, 15 Dec 2026 20:45:47 GMT
USER varnish
# Tue, 15 Dec 2026 20:45:47 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Tue, 15 Dec 2026 20:45:47 GMT
CMD []
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b548859f3c17aa86e759de83b4083a7f38ecc91c7c475a59184228a11711a265`  
		Last Modified: Tue, 15 Dec 2026 20:46:03 GMT  
		Size: 111.2 MB (111227351 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7045e965b4877217a74b0f6de4286589e0a9613c01a5558877762f15ac2fe80`  
		Last Modified: Tue, 15 Dec 2026 20:46:00 GMT  
		Size: 495.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72d91194e26aa761352951c03755c87a7292ee249e119c404db3f318bd050dd6`  
		Last Modified: Tue, 15 Dec 2026 20:46:00 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c1c35eaa145668272ea7fe64fb83acb3865e2e5ee38a4ae9ddb2e7c7618e5cc`  
		Last Modified: Tue, 15 Dec 2026 20:46:00 GMT  
		Size: 1.3 KB (1349 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:9.0` - unknown; unknown

```console
$ docker pull varnish@sha256:aedb2a593161a3a8e635c692c8839715120830da3452256c7d69c7dde43aee1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.1 KB (20144 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5af9ca6ae72c98ff3b12aff1e61b16c8316ab17e73d7b8c55634d93703f319b2`

```dockerfile
```

-	Layers:
	-	`sha256:fa073f6c23b2b5c22b40ca41d17daec36340b5f54a771dd1e62ac1387889dba7`  
		Last Modified: Tue, 15 Dec 2026 20:46:00 GMT  
		Size: 20.1 KB (20144 bytes)  
		MIME: application/vnd.in-toto+json

### `varnish:9.0` - linux; arm64 variant v8

```console
$ docker pull varnish@sha256:f5c39cf3e45642fd38f7c4b21746329682429e85a157c99004b05bbd0560c720
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.7 MB (134677651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:72b32f17c4cbe5dc372e0e428d13eaf6e36de4d208bc7ef730b692ef47a283b6`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 15 Dec 2026 20:45:53 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Tue, 15 Dec 2026 20:45:53 GMT
ARG VARNISH_VERSION_NUMBER=9.0.5-2
# Tue, 15 Dec 2026 20:45:53 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Tue, 15 Dec 2026 20:45:53 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Tue, 15 Dec 2026 20:45:53 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Tue, 15 Dec 2026 20:45:53 GMT
ENV VARNISH_SIZE=100M
# Tue, 15 Dec 2026 20:45:53 GMT
ENV VSM_NOPID=1
# Tue, 15 Dec 2026 20:45:53 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.0.5-2 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Tue, 15 Dec 2026 20:45:53 GMT
WORKDIR /etc/varnish
# Tue, 15 Dec 2026 20:45:53 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Tue, 15 Dec 2026 20:45:53 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Tue, 15 Dec 2026 20:45:53 GMT
COPY index.html /var/www/html/ # buildkit
# Tue, 15 Dec 2026 20:45:53 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Tue, 15 Dec 2026 20:45:53 GMT
USER varnish
# Tue, 15 Dec 2026 20:45:53 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Tue, 15 Dec 2026 20:45:53 GMT
CMD []
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a317b3b62225cb03f83477061d52a9296359307977347a2044a559056525e425`  
		Last Modified: Tue, 15 Dec 2026 20:46:09 GMT  
		Size: 104.5 MB (104476734 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7045e965b4877217a74b0f6de4286589e0a9613c01a5558877762f15ac2fe80`  
		Last Modified: Tue, 15 Dec 2026 20:46:00 GMT  
		Size: 495.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92a01004c4655adf05eb1b97b229f3f30b923bafd295c6bede305b5169d1c2d2`  
		Last Modified: Tue, 15 Dec 2026 20:46:07 GMT  
		Size: 1.0 KB (1006 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d08806721df506357f6302b4a7442e63e625923e8ed9262775017345b11b52a6`  
		Last Modified: Tue, 15 Dec 2026 20:46:07 GMT  
		Size: 1.4 KB (1350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:9.0` - unknown; unknown

```console
$ docker pull varnish@sha256:d3d89c270a2ed74af89ef0ec29e7c68c4069aa606b1667cd8323e858fa04a1de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.2 KB (20248 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c4c5cd335cf8b6be383562f9f7edb0f4d23882e108cb6ebf49218add36447ea9`

```dockerfile
```

-	Layers:
	-	`sha256:79340ede587b7234e146fa392288ff08a84fb7179de659dcd2a2b6119cded180`  
		Last Modified: Tue, 15 Dec 2026 20:46:07 GMT  
		Size: 20.2 KB (20248 bytes)  
		MIME: application/vnd.in-toto+json

## `varnish:9.0.5`

```console
$ docker pull varnish@sha256:ee435b5aa2589ee99efa235d4160b5d22251ae3a3e7f59b6285e6394093e5c3b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `varnish:9.0.5` - linux; amd64

```console
$ docker pull varnish@sha256:99bc34cb793fc33823430ceec67c065547eaf57592172dcc6832212c5d37cdee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **141.1 MB (141072420 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:658306a9f9fce9c11bab4652ee2b7238cdddfeb14f32234c5a2369ed87d00f12`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 15 Dec 2026 20:45:47 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Tue, 15 Dec 2026 20:45:47 GMT
ARG VARNISH_VERSION_NUMBER=9.0.5-2
# Tue, 15 Dec 2026 20:45:47 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Tue, 15 Dec 2026 20:45:47 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Tue, 15 Dec 2026 20:45:47 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Tue, 15 Dec 2026 20:45:47 GMT
ENV VARNISH_SIZE=100M
# Tue, 15 Dec 2026 20:45:47 GMT
ENV VSM_NOPID=1
# Tue, 15 Dec 2026 20:45:47 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.0.5-2 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Tue, 15 Dec 2026 20:45:47 GMT
WORKDIR /etc/varnish
# Tue, 15 Dec 2026 20:45:47 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Tue, 15 Dec 2026 20:45:47 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Tue, 15 Dec 2026 20:45:47 GMT
COPY index.html /var/www/html/ # buildkit
# Tue, 15 Dec 2026 20:45:47 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Tue, 15 Dec 2026 20:45:47 GMT
USER varnish
# Tue, 15 Dec 2026 20:45:47 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Tue, 15 Dec 2026 20:45:47 GMT
CMD []
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b548859f3c17aa86e759de83b4083a7f38ecc91c7c475a59184228a11711a265`  
		Last Modified: Tue, 15 Dec 2026 20:46:03 GMT  
		Size: 111.2 MB (111227351 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7045e965b4877217a74b0f6de4286589e0a9613c01a5558877762f15ac2fe80`  
		Last Modified: Tue, 15 Dec 2026 20:46:00 GMT  
		Size: 495.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72d91194e26aa761352951c03755c87a7292ee249e119c404db3f318bd050dd6`  
		Last Modified: Tue, 15 Dec 2026 20:46:00 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c1c35eaa145668272ea7fe64fb83acb3865e2e5ee38a4ae9ddb2e7c7618e5cc`  
		Last Modified: Tue, 15 Dec 2026 20:46:00 GMT  
		Size: 1.3 KB (1349 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:9.0.5` - unknown; unknown

```console
$ docker pull varnish@sha256:aedb2a593161a3a8e635c692c8839715120830da3452256c7d69c7dde43aee1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.1 KB (20144 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5af9ca6ae72c98ff3b12aff1e61b16c8316ab17e73d7b8c55634d93703f319b2`

```dockerfile
```

-	Layers:
	-	`sha256:fa073f6c23b2b5c22b40ca41d17daec36340b5f54a771dd1e62ac1387889dba7`  
		Last Modified: Tue, 15 Dec 2026 20:46:00 GMT  
		Size: 20.1 KB (20144 bytes)  
		MIME: application/vnd.in-toto+json

### `varnish:9.0.5` - linux; arm64 variant v8

```console
$ docker pull varnish@sha256:f5c39cf3e45642fd38f7c4b21746329682429e85a157c99004b05bbd0560c720
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.7 MB (134677651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:72b32f17c4cbe5dc372e0e428d13eaf6e36de4d208bc7ef730b692ef47a283b6`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 15 Dec 2026 20:45:53 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Tue, 15 Dec 2026 20:45:53 GMT
ARG VARNISH_VERSION_NUMBER=9.0.5-2
# Tue, 15 Dec 2026 20:45:53 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Tue, 15 Dec 2026 20:45:53 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Tue, 15 Dec 2026 20:45:53 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Tue, 15 Dec 2026 20:45:53 GMT
ENV VARNISH_SIZE=100M
# Tue, 15 Dec 2026 20:45:53 GMT
ENV VSM_NOPID=1
# Tue, 15 Dec 2026 20:45:53 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.0.5-2 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Tue, 15 Dec 2026 20:45:53 GMT
WORKDIR /etc/varnish
# Tue, 15 Dec 2026 20:45:53 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Tue, 15 Dec 2026 20:45:53 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Tue, 15 Dec 2026 20:45:53 GMT
COPY index.html /var/www/html/ # buildkit
# Tue, 15 Dec 2026 20:45:53 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Tue, 15 Dec 2026 20:45:53 GMT
USER varnish
# Tue, 15 Dec 2026 20:45:53 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Tue, 15 Dec 2026 20:45:53 GMT
CMD []
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a317b3b62225cb03f83477061d52a9296359307977347a2044a559056525e425`  
		Last Modified: Tue, 15 Dec 2026 20:46:09 GMT  
		Size: 104.5 MB (104476734 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7045e965b4877217a74b0f6de4286589e0a9613c01a5558877762f15ac2fe80`  
		Last Modified: Tue, 15 Dec 2026 20:46:00 GMT  
		Size: 495.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92a01004c4655adf05eb1b97b229f3f30b923bafd295c6bede305b5169d1c2d2`  
		Last Modified: Tue, 15 Dec 2026 20:46:07 GMT  
		Size: 1.0 KB (1006 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d08806721df506357f6302b4a7442e63e625923e8ed9262775017345b11b52a6`  
		Last Modified: Tue, 15 Dec 2026 20:46:07 GMT  
		Size: 1.4 KB (1350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:9.0.5` - unknown; unknown

```console
$ docker pull varnish@sha256:d3d89c270a2ed74af89ef0ec29e7c68c4069aa606b1667cd8323e858fa04a1de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.2 KB (20248 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c4c5cd335cf8b6be383562f9f7edb0f4d23882e108cb6ebf49218add36447ea9`

```dockerfile
```

-	Layers:
	-	`sha256:79340ede587b7234e146fa392288ff08a84fb7179de659dcd2a2b6119cded180`  
		Last Modified: Tue, 15 Dec 2026 20:46:07 GMT  
		Size: 20.2 KB (20248 bytes)  
		MIME: application/vnd.in-toto+json

## `varnish:9.0.5-2`

```console
$ docker pull varnish@sha256:ee435b5aa2589ee99efa235d4160b5d22251ae3a3e7f59b6285e6394093e5c3b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `varnish:9.0.5-2` - linux; amd64

```console
$ docker pull varnish@sha256:99bc34cb793fc33823430ceec67c065547eaf57592172dcc6832212c5d37cdee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **141.1 MB (141072420 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:658306a9f9fce9c11bab4652ee2b7238cdddfeb14f32234c5a2369ed87d00f12`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 15 Dec 2026 20:45:47 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Tue, 15 Dec 2026 20:45:47 GMT
ARG VARNISH_VERSION_NUMBER=9.0.5-2
# Tue, 15 Dec 2026 20:45:47 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Tue, 15 Dec 2026 20:45:47 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Tue, 15 Dec 2026 20:45:47 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Tue, 15 Dec 2026 20:45:47 GMT
ENV VARNISH_SIZE=100M
# Tue, 15 Dec 2026 20:45:47 GMT
ENV VSM_NOPID=1
# Tue, 15 Dec 2026 20:45:47 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.0.5-2 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Tue, 15 Dec 2026 20:45:47 GMT
WORKDIR /etc/varnish
# Tue, 15 Dec 2026 20:45:47 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Tue, 15 Dec 2026 20:45:47 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Tue, 15 Dec 2026 20:45:47 GMT
COPY index.html /var/www/html/ # buildkit
# Tue, 15 Dec 2026 20:45:47 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Tue, 15 Dec 2026 20:45:47 GMT
USER varnish
# Tue, 15 Dec 2026 20:45:47 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Tue, 15 Dec 2026 20:45:47 GMT
CMD []
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b548859f3c17aa86e759de83b4083a7f38ecc91c7c475a59184228a11711a265`  
		Last Modified: Tue, 15 Dec 2026 20:46:03 GMT  
		Size: 111.2 MB (111227351 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7045e965b4877217a74b0f6de4286589e0a9613c01a5558877762f15ac2fe80`  
		Last Modified: Tue, 15 Dec 2026 20:46:00 GMT  
		Size: 495.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72d91194e26aa761352951c03755c87a7292ee249e119c404db3f318bd050dd6`  
		Last Modified: Tue, 15 Dec 2026 20:46:00 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c1c35eaa145668272ea7fe64fb83acb3865e2e5ee38a4ae9ddb2e7c7618e5cc`  
		Last Modified: Tue, 15 Dec 2026 20:46:00 GMT  
		Size: 1.3 KB (1349 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:9.0.5-2` - unknown; unknown

```console
$ docker pull varnish@sha256:aedb2a593161a3a8e635c692c8839715120830da3452256c7d69c7dde43aee1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.1 KB (20144 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5af9ca6ae72c98ff3b12aff1e61b16c8316ab17e73d7b8c55634d93703f319b2`

```dockerfile
```

-	Layers:
	-	`sha256:fa073f6c23b2b5c22b40ca41d17daec36340b5f54a771dd1e62ac1387889dba7`  
		Last Modified: Tue, 15 Dec 2026 20:46:00 GMT  
		Size: 20.1 KB (20144 bytes)  
		MIME: application/vnd.in-toto+json

### `varnish:9.0.5-2` - linux; arm64 variant v8

```console
$ docker pull varnish@sha256:f5c39cf3e45642fd38f7c4b21746329682429e85a157c99004b05bbd0560c720
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.7 MB (134677651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:72b32f17c4cbe5dc372e0e428d13eaf6e36de4d208bc7ef730b692ef47a283b6`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 15 Dec 2026 20:45:53 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Tue, 15 Dec 2026 20:45:53 GMT
ARG VARNISH_VERSION_NUMBER=9.0.5-2
# Tue, 15 Dec 2026 20:45:53 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Tue, 15 Dec 2026 20:45:53 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Tue, 15 Dec 2026 20:45:53 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Tue, 15 Dec 2026 20:45:53 GMT
ENV VARNISH_SIZE=100M
# Tue, 15 Dec 2026 20:45:53 GMT
ENV VSM_NOPID=1
# Tue, 15 Dec 2026 20:45:53 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.0.5-2 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Tue, 15 Dec 2026 20:45:53 GMT
WORKDIR /etc/varnish
# Tue, 15 Dec 2026 20:45:53 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Tue, 15 Dec 2026 20:45:53 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Tue, 15 Dec 2026 20:45:53 GMT
COPY index.html /var/www/html/ # buildkit
# Tue, 15 Dec 2026 20:45:53 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Tue, 15 Dec 2026 20:45:53 GMT
USER varnish
# Tue, 15 Dec 2026 20:45:53 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Tue, 15 Dec 2026 20:45:53 GMT
CMD []
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a317b3b62225cb03f83477061d52a9296359307977347a2044a559056525e425`  
		Last Modified: Tue, 15 Dec 2026 20:46:09 GMT  
		Size: 104.5 MB (104476734 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7045e965b4877217a74b0f6de4286589e0a9613c01a5558877762f15ac2fe80`  
		Last Modified: Tue, 15 Dec 2026 20:46:00 GMT  
		Size: 495.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92a01004c4655adf05eb1b97b229f3f30b923bafd295c6bede305b5169d1c2d2`  
		Last Modified: Tue, 15 Dec 2026 20:46:07 GMT  
		Size: 1.0 KB (1006 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d08806721df506357f6302b4a7442e63e625923e8ed9262775017345b11b52a6`  
		Last Modified: Tue, 15 Dec 2026 20:46:07 GMT  
		Size: 1.4 KB (1350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:9.0.5-2` - unknown; unknown

```console
$ docker pull varnish@sha256:d3d89c270a2ed74af89ef0ec29e7c68c4069aa606b1667cd8323e858fa04a1de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.2 KB (20248 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c4c5cd335cf8b6be383562f9f7edb0f4d23882e108cb6ebf49218add36447ea9`

```dockerfile
```

-	Layers:
	-	`sha256:79340ede587b7234e146fa392288ff08a84fb7179de659dcd2a2b6119cded180`  
		Last Modified: Tue, 15 Dec 2026 20:46:07 GMT  
		Size: 20.2 KB (20248 bytes)  
		MIME: application/vnd.in-toto+json

## `varnish:9.1`

```console
$ docker pull varnish@sha256:cc731e4a88c4b6771c2d88983965ed766c24bc4fa2e78d3160b70dd76b9e628f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `varnish:9.1` - linux; amd64

```console
$ docker pull varnish@sha256:1a5519adce05ff61af80f9c74a8dcc4e0bc272a916b213f8a5dbf5a87f3a6e05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.2 MB (142233158 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb824c3ac1f94ab7380bb69ff5bb63c68ef45fda532d74d50afa447698e66460`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:43:46 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Mon, 14 Dec 2026 21:43:46 GMT
ARG VARNISH_VERSION_NUMBER=9.1.1-1
# Mon, 14 Dec 2026 21:43:46 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Mon, 14 Dec 2026 21:43:46 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Mon, 14 Dec 2026 21:43:46 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Mon, 14 Dec 2026 21:43:46 GMT
ENV VARNISH_SIZE=100M
# Mon, 14 Dec 2026 21:43:46 GMT
ENV VSM_NOPID=1
# Mon, 14 Dec 2026 21:43:46 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.1.1-1 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
WORKDIR /etc/varnish
# Mon, 14 Dec 2026 21:43:46 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
COPY index.html /var/www/html/ # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Mon, 14 Dec 2026 21:43:46 GMT
USER varnish
# Mon, 14 Dec 2026 21:43:46 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Mon, 14 Dec 2026 21:43:46 GMT
CMD []
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dca8f9c1897cd24cf7f86e972bce23a5919d1aee21a05374ea2844b73b2756e5`  
		Last Modified: Mon, 14 Dec 2026 21:44:02 GMT  
		Size: 112.4 MB (112387884 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbbfd49b568b725b1b6931e51c40c0bd9526224470c41d07590fe676ad4c5650`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 701.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df7cd2a678f846c1e8e150b3d32a3058a1ddced332d1953abb2b99dcd6feab38`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 1.0 KB (1008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6dde80dd7bdbbaef18a863296429a399c861b28c1639f4d9a73a1306afa96dcc`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 1.4 KB (1351 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:9.1` - unknown; unknown

```console
$ docker pull varnish@sha256:40f1fe1c71cac05ab1c3a6530019aeaa390857a7346f5f70500af015115c403b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.0 KB (21044 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2728e585da69b948b3e9181c312e6407751faf20acebf157419d832ba9080a7e`

```dockerfile
```

-	Layers:
	-	`sha256:c36df82d4c55cb137d01d1d45be3df5c08ae09fb1d0c38d0ae8114c3d056edbd`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 21.0 KB (21044 bytes)  
		MIME: application/vnd.in-toto+json

### `varnish:9.1` - linux; arm64 variant v8

```console
$ docker pull varnish@sha256:514f5b81d42b2bd14afcdb45a196cb8f59c1962379d1a3f73cb761d02139cfcf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **135.7 MB (135717423 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fd2f42421265fc30ec8e5580d071c4bead545cc10c691e5c9b9f31fbc90e6c2`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:40:55 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Mon, 14 Dec 2026 21:40:55 GMT
ARG VARNISH_VERSION_NUMBER=9.1.1-1
# Mon, 14 Dec 2026 21:40:55 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Mon, 14 Dec 2026 21:40:55 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Mon, 14 Dec 2026 21:40:55 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Mon, 14 Dec 2026 21:40:55 GMT
ENV VARNISH_SIZE=100M
# Mon, 14 Dec 2026 21:40:55 GMT
ENV VSM_NOPID=1
# Mon, 14 Dec 2026 21:40:55 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.1.1-1 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
WORKDIR /etc/varnish
# Mon, 14 Dec 2026 21:40:55 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
COPY index.html /var/www/html/ # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Mon, 14 Dec 2026 21:40:55 GMT
USER varnish
# Mon, 14 Dec 2026 21:40:55 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Mon, 14 Dec 2026 21:40:55 GMT
CMD []
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71b1adee68c967dcd526c1c58f856959d65eb2cdde536194ec1fd4e2ff6964f3`  
		Last Modified: Mon, 14 Dec 2026 21:41:11 GMT  
		Size: 105.5 MB (105516298 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c149f57dd5d0fee471039946c45d060d28ccd10cb5b55c66f270e86cb60cbb5`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 701.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a53e2d46bf0671816377b1ad0ba18efb7531fb8d23bcd522e4465d53de48255c`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 1.0 KB (1008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70cce56e78e8402fea2a7612240c58099c0e8b9ec6ccc1e982a0a3315c01beb5`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 1.4 KB (1350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:9.1` - unknown; unknown

```console
$ docker pull varnish@sha256:e9ea145ad7ab23b6b967e8249d151ef2ef3ae25c7059e1705a617b06dfa1ad2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.2 KB (21184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bda18e114f6ee5843564aed7a60e7d54f6fab75a2ce5b594a379be64428f8b9f`

```dockerfile
```

-	Layers:
	-	`sha256:d4b2cd0b959f9eddd4fe9389a54f435127601f237354117f814d3dd6c7df12cf`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 21.2 KB (21184 bytes)  
		MIME: application/vnd.in-toto+json

## `varnish:9.1.1`

```console
$ docker pull varnish@sha256:cc731e4a88c4b6771c2d88983965ed766c24bc4fa2e78d3160b70dd76b9e628f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `varnish:9.1.1` - linux; amd64

```console
$ docker pull varnish@sha256:1a5519adce05ff61af80f9c74a8dcc4e0bc272a916b213f8a5dbf5a87f3a6e05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.2 MB (142233158 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb824c3ac1f94ab7380bb69ff5bb63c68ef45fda532d74d50afa447698e66460`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:43:46 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Mon, 14 Dec 2026 21:43:46 GMT
ARG VARNISH_VERSION_NUMBER=9.1.1-1
# Mon, 14 Dec 2026 21:43:46 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Mon, 14 Dec 2026 21:43:46 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Mon, 14 Dec 2026 21:43:46 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Mon, 14 Dec 2026 21:43:46 GMT
ENV VARNISH_SIZE=100M
# Mon, 14 Dec 2026 21:43:46 GMT
ENV VSM_NOPID=1
# Mon, 14 Dec 2026 21:43:46 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.1.1-1 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
WORKDIR /etc/varnish
# Mon, 14 Dec 2026 21:43:46 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
COPY index.html /var/www/html/ # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Mon, 14 Dec 2026 21:43:46 GMT
USER varnish
# Mon, 14 Dec 2026 21:43:46 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Mon, 14 Dec 2026 21:43:46 GMT
CMD []
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dca8f9c1897cd24cf7f86e972bce23a5919d1aee21a05374ea2844b73b2756e5`  
		Last Modified: Mon, 14 Dec 2026 21:44:02 GMT  
		Size: 112.4 MB (112387884 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbbfd49b568b725b1b6931e51c40c0bd9526224470c41d07590fe676ad4c5650`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 701.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df7cd2a678f846c1e8e150b3d32a3058a1ddced332d1953abb2b99dcd6feab38`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 1.0 KB (1008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6dde80dd7bdbbaef18a863296429a399c861b28c1639f4d9a73a1306afa96dcc`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 1.4 KB (1351 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:9.1.1` - unknown; unknown

```console
$ docker pull varnish@sha256:40f1fe1c71cac05ab1c3a6530019aeaa390857a7346f5f70500af015115c403b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.0 KB (21044 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2728e585da69b948b3e9181c312e6407751faf20acebf157419d832ba9080a7e`

```dockerfile
```

-	Layers:
	-	`sha256:c36df82d4c55cb137d01d1d45be3df5c08ae09fb1d0c38d0ae8114c3d056edbd`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 21.0 KB (21044 bytes)  
		MIME: application/vnd.in-toto+json

### `varnish:9.1.1` - linux; arm64 variant v8

```console
$ docker pull varnish@sha256:514f5b81d42b2bd14afcdb45a196cb8f59c1962379d1a3f73cb761d02139cfcf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **135.7 MB (135717423 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fd2f42421265fc30ec8e5580d071c4bead545cc10c691e5c9b9f31fbc90e6c2`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:40:55 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Mon, 14 Dec 2026 21:40:55 GMT
ARG VARNISH_VERSION_NUMBER=9.1.1-1
# Mon, 14 Dec 2026 21:40:55 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Mon, 14 Dec 2026 21:40:55 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Mon, 14 Dec 2026 21:40:55 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Mon, 14 Dec 2026 21:40:55 GMT
ENV VARNISH_SIZE=100M
# Mon, 14 Dec 2026 21:40:55 GMT
ENV VSM_NOPID=1
# Mon, 14 Dec 2026 21:40:55 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.1.1-1 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
WORKDIR /etc/varnish
# Mon, 14 Dec 2026 21:40:55 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
COPY index.html /var/www/html/ # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Mon, 14 Dec 2026 21:40:55 GMT
USER varnish
# Mon, 14 Dec 2026 21:40:55 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Mon, 14 Dec 2026 21:40:55 GMT
CMD []
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71b1adee68c967dcd526c1c58f856959d65eb2cdde536194ec1fd4e2ff6964f3`  
		Last Modified: Mon, 14 Dec 2026 21:41:11 GMT  
		Size: 105.5 MB (105516298 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c149f57dd5d0fee471039946c45d060d28ccd10cb5b55c66f270e86cb60cbb5`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 701.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a53e2d46bf0671816377b1ad0ba18efb7531fb8d23bcd522e4465d53de48255c`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 1.0 KB (1008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70cce56e78e8402fea2a7612240c58099c0e8b9ec6ccc1e982a0a3315c01beb5`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 1.4 KB (1350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:9.1.1` - unknown; unknown

```console
$ docker pull varnish@sha256:e9ea145ad7ab23b6b967e8249d151ef2ef3ae25c7059e1705a617b06dfa1ad2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.2 KB (21184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bda18e114f6ee5843564aed7a60e7d54f6fab75a2ce5b594a379be64428f8b9f`

```dockerfile
```

-	Layers:
	-	`sha256:d4b2cd0b959f9eddd4fe9389a54f435127601f237354117f814d3dd6c7df12cf`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 21.2 KB (21184 bytes)  
		MIME: application/vnd.in-toto+json

## `varnish:9.1.1-1`

```console
$ docker pull varnish@sha256:cc731e4a88c4b6771c2d88983965ed766c24bc4fa2e78d3160b70dd76b9e628f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `varnish:9.1.1-1` - linux; amd64

```console
$ docker pull varnish@sha256:1a5519adce05ff61af80f9c74a8dcc4e0bc272a916b213f8a5dbf5a87f3a6e05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.2 MB (142233158 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb824c3ac1f94ab7380bb69ff5bb63c68ef45fda532d74d50afa447698e66460`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:43:46 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Mon, 14 Dec 2026 21:43:46 GMT
ARG VARNISH_VERSION_NUMBER=9.1.1-1
# Mon, 14 Dec 2026 21:43:46 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Mon, 14 Dec 2026 21:43:46 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Mon, 14 Dec 2026 21:43:46 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Mon, 14 Dec 2026 21:43:46 GMT
ENV VARNISH_SIZE=100M
# Mon, 14 Dec 2026 21:43:46 GMT
ENV VSM_NOPID=1
# Mon, 14 Dec 2026 21:43:46 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.1.1-1 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
WORKDIR /etc/varnish
# Mon, 14 Dec 2026 21:43:46 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
COPY index.html /var/www/html/ # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Mon, 14 Dec 2026 21:43:46 GMT
USER varnish
# Mon, 14 Dec 2026 21:43:46 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Mon, 14 Dec 2026 21:43:46 GMT
CMD []
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dca8f9c1897cd24cf7f86e972bce23a5919d1aee21a05374ea2844b73b2756e5`  
		Last Modified: Mon, 14 Dec 2026 21:44:02 GMT  
		Size: 112.4 MB (112387884 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbbfd49b568b725b1b6931e51c40c0bd9526224470c41d07590fe676ad4c5650`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 701.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df7cd2a678f846c1e8e150b3d32a3058a1ddced332d1953abb2b99dcd6feab38`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 1.0 KB (1008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6dde80dd7bdbbaef18a863296429a399c861b28c1639f4d9a73a1306afa96dcc`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 1.4 KB (1351 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:9.1.1-1` - unknown; unknown

```console
$ docker pull varnish@sha256:40f1fe1c71cac05ab1c3a6530019aeaa390857a7346f5f70500af015115c403b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.0 KB (21044 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2728e585da69b948b3e9181c312e6407751faf20acebf157419d832ba9080a7e`

```dockerfile
```

-	Layers:
	-	`sha256:c36df82d4c55cb137d01d1d45be3df5c08ae09fb1d0c38d0ae8114c3d056edbd`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 21.0 KB (21044 bytes)  
		MIME: application/vnd.in-toto+json

### `varnish:9.1.1-1` - linux; arm64 variant v8

```console
$ docker pull varnish@sha256:514f5b81d42b2bd14afcdb45a196cb8f59c1962379d1a3f73cb761d02139cfcf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **135.7 MB (135717423 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fd2f42421265fc30ec8e5580d071c4bead545cc10c691e5c9b9f31fbc90e6c2`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:40:55 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Mon, 14 Dec 2026 21:40:55 GMT
ARG VARNISH_VERSION_NUMBER=9.1.1-1
# Mon, 14 Dec 2026 21:40:55 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Mon, 14 Dec 2026 21:40:55 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Mon, 14 Dec 2026 21:40:55 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Mon, 14 Dec 2026 21:40:55 GMT
ENV VARNISH_SIZE=100M
# Mon, 14 Dec 2026 21:40:55 GMT
ENV VSM_NOPID=1
# Mon, 14 Dec 2026 21:40:55 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.1.1-1 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
WORKDIR /etc/varnish
# Mon, 14 Dec 2026 21:40:55 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
COPY index.html /var/www/html/ # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Mon, 14 Dec 2026 21:40:55 GMT
USER varnish
# Mon, 14 Dec 2026 21:40:55 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Mon, 14 Dec 2026 21:40:55 GMT
CMD []
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71b1adee68c967dcd526c1c58f856959d65eb2cdde536194ec1fd4e2ff6964f3`  
		Last Modified: Mon, 14 Dec 2026 21:41:11 GMT  
		Size: 105.5 MB (105516298 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c149f57dd5d0fee471039946c45d060d28ccd10cb5b55c66f270e86cb60cbb5`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 701.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a53e2d46bf0671816377b1ad0ba18efb7531fb8d23bcd522e4465d53de48255c`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 1.0 KB (1008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70cce56e78e8402fea2a7612240c58099c0e8b9ec6ccc1e982a0a3315c01beb5`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 1.4 KB (1350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:9.1.1-1` - unknown; unknown

```console
$ docker pull varnish@sha256:e9ea145ad7ab23b6b967e8249d151ef2ef3ae25c7059e1705a617b06dfa1ad2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.2 KB (21184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bda18e114f6ee5843564aed7a60e7d54f6fab75a2ce5b594a379be64428f8b9f`

```dockerfile
```

-	Layers:
	-	`sha256:d4b2cd0b959f9eddd4fe9389a54f435127601f237354117f814d3dd6c7df12cf`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 21.2 KB (21184 bytes)  
		MIME: application/vnd.in-toto+json

## `varnish:fresh`

```console
$ docker pull varnish@sha256:cc731e4a88c4b6771c2d88983965ed766c24bc4fa2e78d3160b70dd76b9e628f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `varnish:fresh` - linux; amd64

```console
$ docker pull varnish@sha256:1a5519adce05ff61af80f9c74a8dcc4e0bc272a916b213f8a5dbf5a87f3a6e05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.2 MB (142233158 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb824c3ac1f94ab7380bb69ff5bb63c68ef45fda532d74d50afa447698e66460`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:43:46 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Mon, 14 Dec 2026 21:43:46 GMT
ARG VARNISH_VERSION_NUMBER=9.1.1-1
# Mon, 14 Dec 2026 21:43:46 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Mon, 14 Dec 2026 21:43:46 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Mon, 14 Dec 2026 21:43:46 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Mon, 14 Dec 2026 21:43:46 GMT
ENV VARNISH_SIZE=100M
# Mon, 14 Dec 2026 21:43:46 GMT
ENV VSM_NOPID=1
# Mon, 14 Dec 2026 21:43:46 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.1.1-1 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
WORKDIR /etc/varnish
# Mon, 14 Dec 2026 21:43:46 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
COPY index.html /var/www/html/ # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Mon, 14 Dec 2026 21:43:46 GMT
USER varnish
# Mon, 14 Dec 2026 21:43:46 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Mon, 14 Dec 2026 21:43:46 GMT
CMD []
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dca8f9c1897cd24cf7f86e972bce23a5919d1aee21a05374ea2844b73b2756e5`  
		Last Modified: Mon, 14 Dec 2026 21:44:02 GMT  
		Size: 112.4 MB (112387884 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbbfd49b568b725b1b6931e51c40c0bd9526224470c41d07590fe676ad4c5650`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 701.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df7cd2a678f846c1e8e150b3d32a3058a1ddced332d1953abb2b99dcd6feab38`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 1.0 KB (1008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6dde80dd7bdbbaef18a863296429a399c861b28c1639f4d9a73a1306afa96dcc`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 1.4 KB (1351 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:fresh` - unknown; unknown

```console
$ docker pull varnish@sha256:40f1fe1c71cac05ab1c3a6530019aeaa390857a7346f5f70500af015115c403b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.0 KB (21044 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2728e585da69b948b3e9181c312e6407751faf20acebf157419d832ba9080a7e`

```dockerfile
```

-	Layers:
	-	`sha256:c36df82d4c55cb137d01d1d45be3df5c08ae09fb1d0c38d0ae8114c3d056edbd`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 21.0 KB (21044 bytes)  
		MIME: application/vnd.in-toto+json

### `varnish:fresh` - linux; arm64 variant v8

```console
$ docker pull varnish@sha256:514f5b81d42b2bd14afcdb45a196cb8f59c1962379d1a3f73cb761d02139cfcf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **135.7 MB (135717423 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fd2f42421265fc30ec8e5580d071c4bead545cc10c691e5c9b9f31fbc90e6c2`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:40:55 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Mon, 14 Dec 2026 21:40:55 GMT
ARG VARNISH_VERSION_NUMBER=9.1.1-1
# Mon, 14 Dec 2026 21:40:55 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Mon, 14 Dec 2026 21:40:55 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Mon, 14 Dec 2026 21:40:55 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Mon, 14 Dec 2026 21:40:55 GMT
ENV VARNISH_SIZE=100M
# Mon, 14 Dec 2026 21:40:55 GMT
ENV VSM_NOPID=1
# Mon, 14 Dec 2026 21:40:55 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.1.1-1 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
WORKDIR /etc/varnish
# Mon, 14 Dec 2026 21:40:55 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
COPY index.html /var/www/html/ # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Mon, 14 Dec 2026 21:40:55 GMT
USER varnish
# Mon, 14 Dec 2026 21:40:55 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Mon, 14 Dec 2026 21:40:55 GMT
CMD []
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71b1adee68c967dcd526c1c58f856959d65eb2cdde536194ec1fd4e2ff6964f3`  
		Last Modified: Mon, 14 Dec 2026 21:41:11 GMT  
		Size: 105.5 MB (105516298 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c149f57dd5d0fee471039946c45d060d28ccd10cb5b55c66f270e86cb60cbb5`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 701.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a53e2d46bf0671816377b1ad0ba18efb7531fb8d23bcd522e4465d53de48255c`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 1.0 KB (1008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70cce56e78e8402fea2a7612240c58099c0e8b9ec6ccc1e982a0a3315c01beb5`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 1.4 KB (1350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:fresh` - unknown; unknown

```console
$ docker pull varnish@sha256:e9ea145ad7ab23b6b967e8249d151ef2ef3ae25c7059e1705a617b06dfa1ad2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.2 KB (21184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bda18e114f6ee5843564aed7a60e7d54f6fab75a2ce5b594a379be64428f8b9f`

```dockerfile
```

-	Layers:
	-	`sha256:d4b2cd0b959f9eddd4fe9389a54f435127601f237354117f814d3dd6c7df12cf`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 21.2 KB (21184 bytes)  
		MIME: application/vnd.in-toto+json

## `varnish:latest`

```console
$ docker pull varnish@sha256:cc731e4a88c4b6771c2d88983965ed766c24bc4fa2e78d3160b70dd76b9e628f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `varnish:latest` - linux; amd64

```console
$ docker pull varnish@sha256:1a5519adce05ff61af80f9c74a8dcc4e0bc272a916b213f8a5dbf5a87f3a6e05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.2 MB (142233158 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb824c3ac1f94ab7380bb69ff5bb63c68ef45fda532d74d50afa447698e66460`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:43:46 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Mon, 14 Dec 2026 21:43:46 GMT
ARG VARNISH_VERSION_NUMBER=9.1.1-1
# Mon, 14 Dec 2026 21:43:46 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Mon, 14 Dec 2026 21:43:46 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Mon, 14 Dec 2026 21:43:46 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Mon, 14 Dec 2026 21:43:46 GMT
ENV VARNISH_SIZE=100M
# Mon, 14 Dec 2026 21:43:46 GMT
ENV VSM_NOPID=1
# Mon, 14 Dec 2026 21:43:46 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.1.1-1 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
WORKDIR /etc/varnish
# Mon, 14 Dec 2026 21:43:46 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
COPY index.html /var/www/html/ # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Mon, 14 Dec 2026 21:43:46 GMT
USER varnish
# Mon, 14 Dec 2026 21:43:46 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Mon, 14 Dec 2026 21:43:46 GMT
CMD []
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dca8f9c1897cd24cf7f86e972bce23a5919d1aee21a05374ea2844b73b2756e5`  
		Last Modified: Mon, 14 Dec 2026 21:44:02 GMT  
		Size: 112.4 MB (112387884 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbbfd49b568b725b1b6931e51c40c0bd9526224470c41d07590fe676ad4c5650`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 701.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df7cd2a678f846c1e8e150b3d32a3058a1ddced332d1953abb2b99dcd6feab38`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 1.0 KB (1008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6dde80dd7bdbbaef18a863296429a399c861b28c1639f4d9a73a1306afa96dcc`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 1.4 KB (1351 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:latest` - unknown; unknown

```console
$ docker pull varnish@sha256:40f1fe1c71cac05ab1c3a6530019aeaa390857a7346f5f70500af015115c403b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.0 KB (21044 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2728e585da69b948b3e9181c312e6407751faf20acebf157419d832ba9080a7e`

```dockerfile
```

-	Layers:
	-	`sha256:c36df82d4c55cb137d01d1d45be3df5c08ae09fb1d0c38d0ae8114c3d056edbd`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 21.0 KB (21044 bytes)  
		MIME: application/vnd.in-toto+json

### `varnish:latest` - linux; arm64 variant v8

```console
$ docker pull varnish@sha256:514f5b81d42b2bd14afcdb45a196cb8f59c1962379d1a3f73cb761d02139cfcf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **135.7 MB (135717423 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fd2f42421265fc30ec8e5580d071c4bead545cc10c691e5c9b9f31fbc90e6c2`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:40:55 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Mon, 14 Dec 2026 21:40:55 GMT
ARG VARNISH_VERSION_NUMBER=9.1.1-1
# Mon, 14 Dec 2026 21:40:55 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Mon, 14 Dec 2026 21:40:55 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Mon, 14 Dec 2026 21:40:55 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Mon, 14 Dec 2026 21:40:55 GMT
ENV VARNISH_SIZE=100M
# Mon, 14 Dec 2026 21:40:55 GMT
ENV VSM_NOPID=1
# Mon, 14 Dec 2026 21:40:55 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.1.1-1 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
WORKDIR /etc/varnish
# Mon, 14 Dec 2026 21:40:55 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
COPY index.html /var/www/html/ # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Mon, 14 Dec 2026 21:40:55 GMT
USER varnish
# Mon, 14 Dec 2026 21:40:55 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Mon, 14 Dec 2026 21:40:55 GMT
CMD []
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71b1adee68c967dcd526c1c58f856959d65eb2cdde536194ec1fd4e2ff6964f3`  
		Last Modified: Mon, 14 Dec 2026 21:41:11 GMT  
		Size: 105.5 MB (105516298 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c149f57dd5d0fee471039946c45d060d28ccd10cb5b55c66f270e86cb60cbb5`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 701.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a53e2d46bf0671816377b1ad0ba18efb7531fb8d23bcd522e4465d53de48255c`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 1.0 KB (1008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70cce56e78e8402fea2a7612240c58099c0e8b9ec6ccc1e982a0a3315c01beb5`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 1.4 KB (1350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:latest` - unknown; unknown

```console
$ docker pull varnish@sha256:e9ea145ad7ab23b6b967e8249d151ef2ef3ae25c7059e1705a617b06dfa1ad2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.2 KB (21184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bda18e114f6ee5843564aed7a60e7d54f6fab75a2ce5b594a379be64428f8b9f`

```dockerfile
```

-	Layers:
	-	`sha256:d4b2cd0b959f9eddd4fe9389a54f435127601f237354117f814d3dd6c7df12cf`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 21.2 KB (21184 bytes)  
		MIME: application/vnd.in-toto+json

## `varnish:old`

```console
$ docker pull varnish@sha256:ee435b5aa2589ee99efa235d4160b5d22251ae3a3e7f59b6285e6394093e5c3b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `varnish:old` - linux; amd64

```console
$ docker pull varnish@sha256:99bc34cb793fc33823430ceec67c065547eaf57592172dcc6832212c5d37cdee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **141.1 MB (141072420 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:658306a9f9fce9c11bab4652ee2b7238cdddfeb14f32234c5a2369ed87d00f12`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 15 Dec 2026 20:45:47 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Tue, 15 Dec 2026 20:45:47 GMT
ARG VARNISH_VERSION_NUMBER=9.0.5-2
# Tue, 15 Dec 2026 20:45:47 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Tue, 15 Dec 2026 20:45:47 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Tue, 15 Dec 2026 20:45:47 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Tue, 15 Dec 2026 20:45:47 GMT
ENV VARNISH_SIZE=100M
# Tue, 15 Dec 2026 20:45:47 GMT
ENV VSM_NOPID=1
# Tue, 15 Dec 2026 20:45:47 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.0.5-2 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Tue, 15 Dec 2026 20:45:47 GMT
WORKDIR /etc/varnish
# Tue, 15 Dec 2026 20:45:47 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Tue, 15 Dec 2026 20:45:47 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Tue, 15 Dec 2026 20:45:47 GMT
COPY index.html /var/www/html/ # buildkit
# Tue, 15 Dec 2026 20:45:47 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Tue, 15 Dec 2026 20:45:47 GMT
USER varnish
# Tue, 15 Dec 2026 20:45:47 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Tue, 15 Dec 2026 20:45:47 GMT
CMD []
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b548859f3c17aa86e759de83b4083a7f38ecc91c7c475a59184228a11711a265`  
		Last Modified: Tue, 15 Dec 2026 20:46:03 GMT  
		Size: 111.2 MB (111227351 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7045e965b4877217a74b0f6de4286589e0a9613c01a5558877762f15ac2fe80`  
		Last Modified: Tue, 15 Dec 2026 20:46:00 GMT  
		Size: 495.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72d91194e26aa761352951c03755c87a7292ee249e119c404db3f318bd050dd6`  
		Last Modified: Tue, 15 Dec 2026 20:46:00 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c1c35eaa145668272ea7fe64fb83acb3865e2e5ee38a4ae9ddb2e7c7618e5cc`  
		Last Modified: Tue, 15 Dec 2026 20:46:00 GMT  
		Size: 1.3 KB (1349 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:old` - unknown; unknown

```console
$ docker pull varnish@sha256:aedb2a593161a3a8e635c692c8839715120830da3452256c7d69c7dde43aee1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.1 KB (20144 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5af9ca6ae72c98ff3b12aff1e61b16c8316ab17e73d7b8c55634d93703f319b2`

```dockerfile
```

-	Layers:
	-	`sha256:fa073f6c23b2b5c22b40ca41d17daec36340b5f54a771dd1e62ac1387889dba7`  
		Last Modified: Tue, 15 Dec 2026 20:46:00 GMT  
		Size: 20.1 KB (20144 bytes)  
		MIME: application/vnd.in-toto+json

### `varnish:old` - linux; arm64 variant v8

```console
$ docker pull varnish@sha256:f5c39cf3e45642fd38f7c4b21746329682429e85a157c99004b05bbd0560c720
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.7 MB (134677651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:72b32f17c4cbe5dc372e0e428d13eaf6e36de4d208bc7ef730b692ef47a283b6`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 15 Dec 2026 20:45:53 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Tue, 15 Dec 2026 20:45:53 GMT
ARG VARNISH_VERSION_NUMBER=9.0.5-2
# Tue, 15 Dec 2026 20:45:53 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Tue, 15 Dec 2026 20:45:53 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Tue, 15 Dec 2026 20:45:53 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Tue, 15 Dec 2026 20:45:53 GMT
ENV VARNISH_SIZE=100M
# Tue, 15 Dec 2026 20:45:53 GMT
ENV VSM_NOPID=1
# Tue, 15 Dec 2026 20:45:53 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.0.5-2 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Tue, 15 Dec 2026 20:45:53 GMT
WORKDIR /etc/varnish
# Tue, 15 Dec 2026 20:45:53 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Tue, 15 Dec 2026 20:45:53 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Tue, 15 Dec 2026 20:45:53 GMT
COPY index.html /var/www/html/ # buildkit
# Tue, 15 Dec 2026 20:45:53 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Tue, 15 Dec 2026 20:45:53 GMT
USER varnish
# Tue, 15 Dec 2026 20:45:53 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Tue, 15 Dec 2026 20:45:53 GMT
CMD []
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a317b3b62225cb03f83477061d52a9296359307977347a2044a559056525e425`  
		Last Modified: Tue, 15 Dec 2026 20:46:09 GMT  
		Size: 104.5 MB (104476734 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7045e965b4877217a74b0f6de4286589e0a9613c01a5558877762f15ac2fe80`  
		Last Modified: Tue, 15 Dec 2026 20:46:00 GMT  
		Size: 495.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92a01004c4655adf05eb1b97b229f3f30b923bafd295c6bede305b5169d1c2d2`  
		Last Modified: Tue, 15 Dec 2026 20:46:07 GMT  
		Size: 1.0 KB (1006 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d08806721df506357f6302b4a7442e63e625923e8ed9262775017345b11b52a6`  
		Last Modified: Tue, 15 Dec 2026 20:46:07 GMT  
		Size: 1.4 KB (1350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:old` - unknown; unknown

```console
$ docker pull varnish@sha256:d3d89c270a2ed74af89ef0ec29e7c68c4069aa606b1667cd8323e858fa04a1de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.2 KB (20248 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c4c5cd335cf8b6be383562f9f7edb0f4d23882e108cb6ebf49218add36447ea9`

```dockerfile
```

-	Layers:
	-	`sha256:79340ede587b7234e146fa392288ff08a84fb7179de659dcd2a2b6119cded180`  
		Last Modified: Tue, 15 Dec 2026 20:46:07 GMT  
		Size: 20.2 KB (20248 bytes)  
		MIME: application/vnd.in-toto+json

## `varnish:stable`

```console
$ docker pull varnish@sha256:cc731e4a88c4b6771c2d88983965ed766c24bc4fa2e78d3160b70dd76b9e628f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `varnish:stable` - linux; amd64

```console
$ docker pull varnish@sha256:1a5519adce05ff61af80f9c74a8dcc4e0bc272a916b213f8a5dbf5a87f3a6e05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.2 MB (142233158 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb824c3ac1f94ab7380bb69ff5bb63c68ef45fda532d74d50afa447698e66460`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:43:46 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Mon, 14 Dec 2026 21:43:46 GMT
ARG VARNISH_VERSION_NUMBER=9.1.1-1
# Mon, 14 Dec 2026 21:43:46 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Mon, 14 Dec 2026 21:43:46 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Mon, 14 Dec 2026 21:43:46 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Mon, 14 Dec 2026 21:43:46 GMT
ENV VARNISH_SIZE=100M
# Mon, 14 Dec 2026 21:43:46 GMT
ENV VSM_NOPID=1
# Mon, 14 Dec 2026 21:43:46 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.1.1-1 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
WORKDIR /etc/varnish
# Mon, 14 Dec 2026 21:43:46 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
COPY index.html /var/www/html/ # buildkit
# Mon, 14 Dec 2026 21:43:46 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Mon, 14 Dec 2026 21:43:46 GMT
USER varnish
# Mon, 14 Dec 2026 21:43:46 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Mon, 14 Dec 2026 21:43:46 GMT
CMD []
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dca8f9c1897cd24cf7f86e972bce23a5919d1aee21a05374ea2844b73b2756e5`  
		Last Modified: Mon, 14 Dec 2026 21:44:02 GMT  
		Size: 112.4 MB (112387884 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbbfd49b568b725b1b6931e51c40c0bd9526224470c41d07590fe676ad4c5650`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 701.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df7cd2a678f846c1e8e150b3d32a3058a1ddced332d1953abb2b99dcd6feab38`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 1.0 KB (1008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6dde80dd7bdbbaef18a863296429a399c861b28c1639f4d9a73a1306afa96dcc`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 1.4 KB (1351 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:stable` - unknown; unknown

```console
$ docker pull varnish@sha256:40f1fe1c71cac05ab1c3a6530019aeaa390857a7346f5f70500af015115c403b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.0 KB (21044 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2728e585da69b948b3e9181c312e6407751faf20acebf157419d832ba9080a7e`

```dockerfile
```

-	Layers:
	-	`sha256:c36df82d4c55cb137d01d1d45be3df5c08ae09fb1d0c38d0ae8114c3d056edbd`  
		Last Modified: Mon, 14 Dec 2026 21:43:59 GMT  
		Size: 21.0 KB (21044 bytes)  
		MIME: application/vnd.in-toto+json

### `varnish:stable` - linux; arm64 variant v8

```console
$ docker pull varnish@sha256:514f5b81d42b2bd14afcdb45a196cb8f59c1962379d1a3f73cb761d02139cfcf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **135.7 MB (135717423 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fd2f42421265fc30ec8e5580d071c4bead545cc10c691e5c9b9f31fbc90e6c2`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:40:55 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Mon, 14 Dec 2026 21:40:55 GMT
ARG VARNISH_VERSION_NUMBER=9.1.1-1
# Mon, 14 Dec 2026 21:40:55 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Mon, 14 Dec 2026 21:40:55 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Mon, 14 Dec 2026 21:40:55 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Mon, 14 Dec 2026 21:40:55 GMT
ENV VARNISH_SIZE=100M
# Mon, 14 Dec 2026 21:40:55 GMT
ENV VSM_NOPID=1
# Mon, 14 Dec 2026 21:40:55 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.1.1-1 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
WORKDIR /etc/varnish
# Mon, 14 Dec 2026 21:40:55 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
COPY index.html /var/www/html/ # buildkit
# Mon, 14 Dec 2026 21:40:55 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Mon, 14 Dec 2026 21:40:55 GMT
USER varnish
# Mon, 14 Dec 2026 21:40:55 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Mon, 14 Dec 2026 21:40:55 GMT
CMD []
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71b1adee68c967dcd526c1c58f856959d65eb2cdde536194ec1fd4e2ff6964f3`  
		Last Modified: Mon, 14 Dec 2026 21:41:11 GMT  
		Size: 105.5 MB (105516298 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c149f57dd5d0fee471039946c45d060d28ccd10cb5b55c66f270e86cb60cbb5`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 701.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a53e2d46bf0671816377b1ad0ba18efb7531fb8d23bcd522e4465d53de48255c`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 1.0 KB (1008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70cce56e78e8402fea2a7612240c58099c0e8b9ec6ccc1e982a0a3315c01beb5`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 1.4 KB (1350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:stable` - unknown; unknown

```console
$ docker pull varnish@sha256:e9ea145ad7ab23b6b967e8249d151ef2ef3ae25c7059e1705a617b06dfa1ad2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.2 KB (21184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bda18e114f6ee5843564aed7a60e7d54f6fab75a2ce5b594a379be64428f8b9f`

```dockerfile
```

-	Layers:
	-	`sha256:d4b2cd0b959f9eddd4fe9389a54f435127601f237354117f814d3dd6c7df12cf`  
		Last Modified: Mon, 14 Dec 2026 21:41:08 GMT  
		Size: 21.2 KB (21184 bytes)  
		MIME: application/vnd.in-toto+json
