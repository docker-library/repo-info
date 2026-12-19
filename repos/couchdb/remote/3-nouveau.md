## `couchdb:3-nouveau`

```console
$ docker pull couchdb@sha256:ffd63c90f41c6b889d4a7e63f025a18ade60a0ef33d1b7f6d39b047c88c2d54e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `couchdb:3-nouveau` - linux; amd64

```console
$ docker pull couchdb@sha256:aa21a5b549dca24b61630fc6661e785e92a1655f3eb6ab2b2a72ada9f848b91c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **147.1 MB (147136559 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65a6d36b9cf952daac307c9a4504f47bc2d10e7dc7f0ebfb4fe64b7bc15cff39`
-	Entrypoint: `["tini","--"]`
-	Default Command: `["\/usr\/bin\/java","-server","-Djava.awt.headless=true","-Xmx2g","-jar","\/opt\/nouveau\/lib\/nouveau-1.0-SNAPSHOT.jar","server","\/opt\/nouveau\/etc\/nouveau.yaml"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:41:17 GMT
ENV GPG_COUCH_KEY=390EF70BB1EA12B2773962950EE62FB37A00258D
# Sat, 19 Dec 2026 02:41:17 GMT
ENV COUCHDB_VERSION=3.5.4.2
# Sat, 19 Dec 2026 02:41:17 GMT
RUN set -eux;     groupadd -g 5984 -r nouveau;     useradd -u 5984 -d /opt/nouveau -g nouveau nouveau;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         gnupg         openjdk-21-jre-headless         tini     ;     tini --version;         export GNUPGHOME="$(mktemp -d)";     curl -fsSL -o "$GNUPGHOME/keys.asc" https://couchdb.apache.org/repo/keys.asc;     gpg --batch --import "$GNUPGHOME/keys.asc";     gpg --batch --export "$GPG_COUCH_KEY" > /usr/share/keyrings/couchdb-archive-keyring.gpg;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     apt-get purge -y --auto-remove curl gnupg;         . /etc/os-release;     {         echo 'Types: deb';         echo 'URIs: https://apache.jfrog.io/artifactory/couchdb-deb/';         echo "Suites: $VERSION_CODENAME";         echo 'Components: main';         echo 'Signed-By: /usr/share/keyrings/couchdb-archive-keyring.gpg';     } > /etc/apt/sources.list.d/couchdb.sources;     apt-get update;     echo "couchdb-nouveau couchdb-nouveau/enable select false" | debconf-set-selections;     DEBIAN_FRONTEND=noninteractive COUCHDB_NOUVEAU_ENABLE=1 apt-get install -y --no-install-recommends         couchdb-nouveau="$COUCHDB_VERSION~$VERSION_CODENAME";     apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:41:17 GMT
COPY nouveau.yaml /opt/nouveau/etc/nouveau.yaml # buildkit
# Sat, 19 Dec 2026 02:41:17 GMT
VOLUME [/opt/nouveau/data]
# Sat, 19 Dec 2026 02:41:17 GMT
EXPOSE map[5987/tcp:{} 5988/tcp:{}]
# Sat, 19 Dec 2026 02:41:17 GMT
ENTRYPOINT ["tini" "--"]
# Sat, 19 Dec 2026 02:41:17 GMT
CMD ["/usr/bin/java" "-server" "-Djava.awt.headless=true" "-Xmx2g" "-jar" "/opt/nouveau/lib/nouveau-1.0-SNAPSHOT.jar" "server" "/opt/nouveau/etc/nouveau.yaml"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2447c0c5c5bef498b902298613e627f5be7947a54f7389352b1b204da6c4290`  
		Last Modified: Sat, 19 Dec 2026 02:42:02 GMT  
		Size: 117.2 MB (117206324 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82e89b27730eb3960a8993c05a72bdfb633871042a4317a5a795c3c55e1234c2`  
		Last Modified: Sat, 19 Dec 2026 02:42:00 GMT  
		Size: 420.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `couchdb:3-nouveau` - unknown; unknown

```console
$ docker pull couchdb@sha256:545916b4e1cdb038819a3c742d091e17e7801a011dfed37c6e92ce734b4759fa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (3004919 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9fc5d1bd1ffc1f7c0ce498d4f5ef18fa91a68ff8ca6fbea11ecbf45955094e4c`

```dockerfile
```

-	Layers:
	-	`sha256:70f84a72075364ad33cfb53b33556179df8b281f16b7462db4771831b4a231eb`  
		Last Modified: Sat, 19 Dec 2026 02:42:00 GMT  
		Size: 3.0 MB (2990778 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:174b6e2b2338c761adcd9f69e2eece79989610ffc85d37b89fa7356aead3cbb1`  
		Last Modified: Sat, 19 Dec 2026 02:41:59 GMT  
		Size: 14.1 KB (14141 bytes)  
		MIME: application/vnd.in-toto+json

### `couchdb:3-nouveau` - linux; arm64 variant v8

```console
$ docker pull couchdb@sha256:ef5ec7ca44529c71b0d11d52f18799ff4001f687e404868bcbe2bbe8dfef5b04
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **146.5 MB (146484592 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:94ea23c951718a0db91efe53d0280ebb1690a4b443b2d8f3d0eb43c927d30c29`
-	Entrypoint: `["tini","--"]`
-	Default Command: `["\/usr\/bin\/java","-server","-Djava.awt.headless=true","-Xmx2g","-jar","\/opt\/nouveau\/lib\/nouveau-1.0-SNAPSHOT.jar","server","\/opt\/nouveau\/etc\/nouveau.yaml"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:35 GMT
ENV GPG_COUCH_KEY=390EF70BB1EA12B2773962950EE62FB37A00258D
# Sat, 19 Dec 2026 02:45:35 GMT
ENV COUCHDB_VERSION=3.5.4.2
# Sat, 19 Dec 2026 02:45:35 GMT
RUN set -eux;     groupadd -g 5984 -r nouveau;     useradd -u 5984 -d /opt/nouveau -g nouveau nouveau;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         gnupg         openjdk-21-jre-headless         tini     ;     tini --version;         export GNUPGHOME="$(mktemp -d)";     curl -fsSL -o "$GNUPGHOME/keys.asc" https://couchdb.apache.org/repo/keys.asc;     gpg --batch --import "$GNUPGHOME/keys.asc";     gpg --batch --export "$GPG_COUCH_KEY" > /usr/share/keyrings/couchdb-archive-keyring.gpg;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     apt-get purge -y --auto-remove curl gnupg;         . /etc/os-release;     {         echo 'Types: deb';         echo 'URIs: https://apache.jfrog.io/artifactory/couchdb-deb/';         echo "Suites: $VERSION_CODENAME";         echo 'Components: main';         echo 'Signed-By: /usr/share/keyrings/couchdb-archive-keyring.gpg';     } > /etc/apt/sources.list.d/couchdb.sources;     apt-get update;     echo "couchdb-nouveau couchdb-nouveau/enable select false" | debconf-set-selections;     DEBIAN_FRONTEND=noninteractive COUCHDB_NOUVEAU_ENABLE=1 apt-get install -y --no-install-recommends         couchdb-nouveau="$COUCHDB_VERSION~$VERSION_CODENAME";     apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:45:35 GMT
COPY nouveau.yaml /opt/nouveau/etc/nouveau.yaml # buildkit
# Sat, 19 Dec 2026 02:45:35 GMT
VOLUME [/opt/nouveau/data]
# Sat, 19 Dec 2026 02:45:35 GMT
EXPOSE map[5987/tcp:{} 5988/tcp:{}]
# Sat, 19 Dec 2026 02:45:35 GMT
ENTRYPOINT ["tini" "--"]
# Sat, 19 Dec 2026 02:45:35 GMT
CMD ["/usr/bin/java" "-server" "-Djava.awt.headless=true" "-Xmx2g" "-jar" "/opt/nouveau/lib/nouveau-1.0-SNAPSHOT.jar" "server" "/opt/nouveau/etc/nouveau.yaml"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be12b311d4bc202ce0ac9db9e4ba4a3072f9384cddc94dacab45610338b9fb90`  
		Last Modified: Sat, 19 Dec 2026 02:46:22 GMT  
		Size: 116.2 MB (116199882 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5a679097be144976c45ab06d2e80b6c80f83413977ea2a2f9cdd1a0c15cbb27`  
		Last Modified: Sat, 19 Dec 2026 02:46:19 GMT  
		Size: 419.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `couchdb:3-nouveau` - unknown; unknown

```console
$ docker pull couchdb@sha256:7c024808f9b658b8cd56b9f6cdfd8ddbf6e4344fbe5be91d78c4c3fb215b697a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (3003666 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4fe52a54441ea974e2dc61a235e7d6af1bf7baf7b647605ffe54bb2ffcec81d4`

```dockerfile
```

-	Layers:
	-	`sha256:ecfa3be2025d778f6a0b0ba6531ffe5d9cd6ecb38861504da120312b921d6c4c`  
		Last Modified: Sat, 19 Dec 2026 02:46:19 GMT  
		Size: 3.0 MB (2989432 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7a8702d4bea7510e0a47fc9765b1ced98def05faeb49c374e725a7434dff1307`  
		Last Modified: Sat, 19 Dec 2026 02:46:19 GMT  
		Size: 14.2 KB (14234 bytes)  
		MIME: application/vnd.in-toto+json
