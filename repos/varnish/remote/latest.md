## `varnish:latest`

```console
$ docker pull varnish@sha256:bf2054a9f77fd233eaefc8023523ab95fc80abbacc5040eafcc6f0cee4ba72ca
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `varnish:latest` - linux; amd64

```console
$ docker pull varnish@sha256:04023b9b2629fa602a24ce79030aa9bfec0a1d2848effb666a1cd3a8950907ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **133.4 MB (133436485 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8baf322309b99d070250b80b3bff07fb245e9ff6a2084ac19fd8e2c58c601337`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:35:01 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Sat, 19 Dec 2026 02:35:01 GMT
ARG VARNISH_VERSION_NUMBER=9.1.1-1
# Sat, 19 Dec 2026 02:35:01 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Sat, 19 Dec 2026 02:35:01 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Sat, 19 Dec 2026 02:35:01 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Sat, 19 Dec 2026 02:35:01 GMT
ENV VARNISH_SIZE=100M
# Sat, 19 Dec 2026 02:35:01 GMT
ENV VSM_NOPID=1
# Sat, 19 Dec 2026 02:35:01 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.1.1-1 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Sat, 19 Dec 2026 02:35:01 GMT
WORKDIR /etc/varnish
# Sat, 19 Dec 2026 02:35:01 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:35:01 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Sat, 19 Dec 2026 02:35:01 GMT
COPY index.html /var/www/html/ # buildkit
# Sat, 19 Dec 2026 02:35:01 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Sat, 19 Dec 2026 02:35:01 GMT
USER varnish
# Sat, 19 Dec 2026 02:35:01 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Sat, 19 Dec 2026 02:35:01 GMT
CMD []
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49d27da2d9fbed953bf0ac3e72c4749ff5428820c0f5b859fa86ac1831703278`  
		Last Modified: Sat, 19 Dec 2026 02:35:16 GMT  
		Size: 103.5 MB (103503580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e83a84974e7f4b62c8e6b7f77daf0a34dd2403d077cc9b30ecc5f3331f585cdb`  
		Last Modified: Sat, 19 Dec 2026 02:35:13 GMT  
		Size: 700.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a2252096a92a697e1e3233fef6f77980927c2d855410e267d92feea0b388812`  
		Last Modified: Sat, 19 Dec 2026 02:35:13 GMT  
		Size: 1.0 KB (1008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8bc8373b9dc4263bb9412730889351fae715b83481c4772209f0659e11f33b9`  
		Last Modified: Sat, 19 Dec 2026 02:35:13 GMT  
		Size: 1.4 KB (1350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:latest` - unknown; unknown

```console
$ docker pull varnish@sha256:28d38123d2a9837548eba88ea5c4e300dbb001fb9aa271ef1f64cc20601188c8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.0 KB (21044 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d17930a68904452fae974b38c20b562dfa728adbeb460343ce5ab340adebbd6c`

```dockerfile
```

-	Layers:
	-	`sha256:f77c86fb8245856ca4e228c9a60fea9aba3fe979ea280d483dc6f8ebd8c583c4`  
		Last Modified: Sat, 19 Dec 2026 02:35:13 GMT  
		Size: 21.0 KB (21044 bytes)  
		MIME: application/vnd.in-toto+json

### `varnish:latest` - linux; arm64 variant v8

```console
$ docker pull varnish@sha256:9250fee2b53325dfbaaedf7c3d8660e72a2896799f2bbda49b4b88cd426d28ae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.5 MB (126530750 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac41459198263de4bfea5d522b189e02148fff87eb11d1c20cb65a0b88c29dc6`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:39:23 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Sat, 19 Dec 2026 02:39:23 GMT
ARG VARNISH_VERSION_NUMBER=9.1.1-1
# Sat, 19 Dec 2026 02:39:23 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Sat, 19 Dec 2026 02:39:23 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Sat, 19 Dec 2026 02:39:23 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Sat, 19 Dec 2026 02:39:23 GMT
ENV VARNISH_SIZE=100M
# Sat, 19 Dec 2026 02:39:23 GMT
ENV VSM_NOPID=1
# Sat, 19 Dec 2026 02:39:23 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.1.1-1 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Sat, 19 Dec 2026 02:39:23 GMT
WORKDIR /etc/varnish
# Sat, 19 Dec 2026 02:39:23 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:39:23 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Sat, 19 Dec 2026 02:39:23 GMT
COPY index.html /var/www/html/ # buildkit
# Sat, 19 Dec 2026 02:39:23 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Sat, 19 Dec 2026 02:39:23 GMT
USER varnish
# Sat, 19 Dec 2026 02:39:23 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Sat, 19 Dec 2026 02:39:23 GMT
CMD []
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:133446e7d463650a7c9fa3a18e903fdfed11a154b43542ff27821152b123f04f`  
		Last Modified: Sat, 19 Dec 2026 02:39:37 GMT  
		Size: 96.2 MB (96243373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ff23d08c5328fe7fd09b6343d06b212b67d3d3eb22df7ad204d16bcae874389`  
		Last Modified: Sat, 19 Dec 2026 02:39:35 GMT  
		Size: 699.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e014c3ac018cd4bc407b25e4d0c1defbd8fe2242175b22dfef6835ddf255f31`  
		Last Modified: Sat, 19 Dec 2026 02:39:35 GMT  
		Size: 1.0 KB (1007 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8deae6c31e91e87b2ebe0c7de2ffdc4a4e694ceb8c683bcb2775ecdee9f475c5`  
		Last Modified: Sat, 19 Dec 2026 02:39:35 GMT  
		Size: 1.3 KB (1348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:latest` - unknown; unknown

```console
$ docker pull varnish@sha256:bfba2c3402f83877c217fefa6abe5731d08d8c658d10c2dc5c18514977eb8c39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.2 KB (21179 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8025cdf77a661677a413ae18a354854dd3d6e00984e7c4e1c90d7cd61564c3ad`

```dockerfile
```

-	Layers:
	-	`sha256:4d35bbf7e3ca657fb31333fe9caf9d358395fd443eddc3b516ca7eb17d9187e9`  
		Last Modified: Sat, 19 Dec 2026 02:39:35 GMT  
		Size: 21.2 KB (21179 bytes)  
		MIME: application/vnd.in-toto+json
