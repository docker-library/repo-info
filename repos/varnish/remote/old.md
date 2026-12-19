## `varnish:old`

```console
$ docker pull varnish@sha256:12fc1bf4704c8de52651a61c6e904732972054c0a9c5e9c5cf792dfb39a31a4a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `varnish:old` - linux; amd64

```console
$ docker pull varnish@sha256:1dc63e1e7b9c1ea6b24daa53ac84883400c7c1d769dd2898c9de1b1e252ef51f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **132.3 MB (132269807 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4739122a37af779a5592a4397ecea1e20a25d1dd7db2c28a01949ae2bcc8c3e`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:35:30 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Sat, 19 Dec 2026 02:35:30 GMT
ARG VARNISH_VERSION_NUMBER=9.0.5-2
# Sat, 19 Dec 2026 02:35:30 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Sat, 19 Dec 2026 02:35:30 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Sat, 19 Dec 2026 02:35:30 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Sat, 19 Dec 2026 02:35:30 GMT
ENV VARNISH_SIZE=100M
# Sat, 19 Dec 2026 02:35:30 GMT
ENV VSM_NOPID=1
# Sat, 19 Dec 2026 02:35:30 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.0.5-2 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Sat, 19 Dec 2026 02:35:30 GMT
WORKDIR /etc/varnish
# Sat, 19 Dec 2026 02:35:30 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:35:30 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Sat, 19 Dec 2026 02:35:30 GMT
COPY index.html /var/www/html/ # buildkit
# Sat, 19 Dec 2026 02:35:30 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Sat, 19 Dec 2026 02:35:30 GMT
USER varnish
# Sat, 19 Dec 2026 02:35:30 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Sat, 19 Dec 2026 02:35:30 GMT
CMD []
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c66c77b4a76fa52b59f8840285f5d197904effc200d06b7bcd319211643d09a2`  
		Last Modified: Sat, 19 Dec 2026 02:35:44 GMT  
		Size: 102.3 MB (102337107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41ecec0d7c395c98080040a4d044ff5439275b476fb2398a126417351dd5da5f`  
		Last Modified: Sat, 19 Dec 2026 02:35:41 GMT  
		Size: 495.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a4a91bb7f1c9b5dae64b790f8c232e1a7e894498dfa8e6c48ecf1be4b2700a2`  
		Last Modified: Sat, 19 Dec 2026 02:35:41 GMT  
		Size: 1.0 KB (1009 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2bb30930a4025a73e006c8b85d666d5ca17cbb21be6c93de0c40efe8e606050b`  
		Last Modified: Sat, 19 Dec 2026 02:35:42 GMT  
		Size: 1.3 KB (1349 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:old` - unknown; unknown

```console
$ docker pull varnish@sha256:058a282dadb6758fe1dc014018ada4a5024d81a08507796b497701ec42970969
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.1 KB (20144 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9f0d4ff8cddebfd003895e2f26b55b01a051b0718c90148cd0bb23156e10c0c`

```dockerfile
```

-	Layers:
	-	`sha256:49a246ae509330c1ea6d099952ed2c353eb149ba83191d0c00b2569521065852`  
		Last Modified: Sat, 19 Dec 2026 02:35:41 GMT  
		Size: 20.1 KB (20144 bytes)  
		MIME: application/vnd.in-toto+json

### `varnish:old` - linux; arm64 variant v8

```console
$ docker pull varnish@sha256:c20954c9c4152896e2f00e51058821b7a9f54c3605479e64ced616d4814447ad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.5 MB (125497415 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d5d38bdcbda0a9ae8033226fa1aa7e75dfd12c3c0dee3535ec9f180116e448e2`
-	Entrypoint: `["\/usr\/local\/bin\/docker-varnish-entrypoint"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:39:40 GMT
ARG REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344
# Sat, 19 Dec 2026 02:39:40 GMT
ARG VARNISH_VERSION_NUMBER=9.0.5-2
# Sat, 19 Dec 2026 02:39:40 GMT
ARG VARNISH_OTEL_VERSION_NUMBER=3.0.1-1
# Sat, 19 Dec 2026 02:39:40 GMT
ARG TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
# Sat, 19 Dec 2026 02:39:40 GMT
ENV VMOD_DEPS=autoconf-archive automake curl libtool make pkg-config python3-sphinx varnish-dev
# Sat, 19 Dec 2026 02:39:40 GMT
ENV VARNISH_SIZE=100M
# Sat, 19 Dec 2026 02:39:40 GMT
ENV VSM_NOPID=1
# Sat, 19 Dec 2026 02:39:40 GMT
# ARGS: REPO_FINGERPRINT=694566269779DFAC975ED9BDD0525EAE838B3344 VARNISH_VERSION_NUMBER=9.0.5-2 VARNISH_OTEL_VERSION_NUMBER=3.0.1-1 TOOLBOX_COMMIT=da1c5ce23d2ad81032bb45627d10a8dcb2c6f1d9
RUN set -ex;     . /etc/os-release;     VARNISH_VERSION=$VARNISH_VERSION_NUMBER~$VERSION_CODENAME;     VARNISH_OTEL_VERSION=$VARNISH_OTEL_VERSION_NUMBER~$VERSION_CODENAME;     BASE_PKGS="apt-utils automake git gpg libgetdns-dev libtool make pkg-config python3-docutils";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;         apt-get update;     apt-get install -y curl $BASE_PKGS;     mkdir -p /etc/apt/keyrings;     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys $REPO_FINGERPRINT;     gpg --batch --armor --export "$REPO_FINGERPRINT" > /etc/apt/keyrings/varnish.gpg;     echo "deb [signed-by=/etc/apt/keyrings/varnish.gpg] https://packages.varnish-software.com/varnish/$ID $VERSION_CODENAME main" | tee -a /etc/apt/sources.list.d/varnish.list;     apt-get update;     adduser --uid 1000 --quiet --system --no-create-home --home /nonexistent --group varnish;     adduser --uid 1001 --quiet --system --no-create-home --home /nonexistent --ingroup varnish vcache;     adduser --uid 1002 --quiet --system --no-create-home --home /nonexistent --ingroup varnish varnishlog;         apt-get update;     apt-get install -y --no-install-recommends 				varnish=${VARNISH_VERSION} 				varnish-dev=${VARNISH_VERSION} 				varnish-modules=${VARNISH_VERSION} 				vmod-cfg=${VARNISH_VERSION} 				vmod-digest=${VARNISH_VERSION} 				vmod-fileserver=${VARNISH_VERSION} 				vmod-geoip2=${VARNISH_VERSION} 				vmod-k8s-endpoint=${VARNISH_VERSION} 				vmod-jq=${VARNISH_VERSION} 				vmod-querystring=${VARNISH_VERSION} 				vmod-redis=${VARNISH_VERSION} 				vmod-reqwest=${VARNISH_VERSION} 				vmod-rers=${VARNISH_VERSION} 				varnish-otel=$VARNISH_OTEL_VERSION 				vmod-uuid=${VARNISH_VERSION};         git clone https://github.com/varnish/toolbox.git;     cd toolbox;     git checkout $TOOLBOX_COMMIT;     cp install-vmod/install-vmod /usr/local/bin/;     cp vcls/verbose_builtin/verbose_builtin.vcl vcls/hit-miss/hit-miss.vcl /etc/varnish/;         apt-mark hold varnish;     apt-get -y purge --auto-remove $BASE_PKGS varnish-dev;     rm -rf /var/lib/apt/lists/* /usr/lib/varnish/vmods/libvmod_*.la;     rm -rf ~/.gnupg;     chown varnish /var/lib/varnish;     mkdir -p -m 1777 /var/lib/varnish/varnishd # buildkit
# Sat, 19 Dec 2026 02:39:40 GMT
WORKDIR /etc/varnish
# Sat, 19 Dec 2026 02:39:40 GMT
COPY scripts/ /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:39:40 GMT
COPY default.vcl /etc/varnish/ # buildkit
# Sat, 19 Dec 2026 02:39:40 GMT
COPY index.html /var/www/html/ # buildkit
# Sat, 19 Dec 2026 02:39:40 GMT
ENTRYPOINT ["/usr/local/bin/docker-varnish-entrypoint"]
# Sat, 19 Dec 2026 02:39:40 GMT
USER varnish
# Sat, 19 Dec 2026 02:39:40 GMT
EXPOSE map[80/tcp:{} 8443/tcp:{}]
# Sat, 19 Dec 2026 02:39:40 GMT
CMD []
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90ae38de9c9c1657f50800aa7d9ea3b4dc2b366ea6101d4d33951f1fd468e243`  
		Last Modified: Sat, 19 Dec 2026 02:39:55 GMT  
		Size: 95.2 MB (95210234 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89423482e73a1e9e30b7d14fc6aa7a6143714a9a12d0ebdf417258639ffa60b3`  
		Last Modified: Sat, 19 Dec 2026 02:39:52 GMT  
		Size: 494.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9471420deef3d7b3428846de5f659ff59838d8fe506ae2d3c6daf8a1fce806bf`  
		Last Modified: Sat, 19 Dec 2026 02:39:52 GMT  
		Size: 1.0 KB (1012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6dc7aff13291eb8ee9120655ccf4d71c10aed95ab7f74f03b931db8bdec7364b`  
		Last Modified: Sat, 19 Dec 2026 02:39:52 GMT  
		Size: 1.4 KB (1352 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `varnish:old` - unknown; unknown

```console
$ docker pull varnish@sha256:5cd43f74f8f5e875b202e72327263013b095da99a2bdaebebf9752f16ffd40dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.2 KB (20243 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae1bea1bbc130e4aa9c4d9cf8c583a59bd51072ea4924bff427663f6335cf8a8`

```dockerfile
```

-	Layers:
	-	`sha256:eb8f1a36ecc0da9e1eef5e920c2806ac8361bbb8cd3d41b9422edb92bad4736e`  
		Last Modified: Sat, 19 Dec 2026 02:39:52 GMT  
		Size: 20.2 KB (20243 bytes)  
		MIME: application/vnd.in-toto+json
