## `couchdb:3-nouveau`

```console
$ docker pull couchdb@sha256:25b2668987b9f9c7b9a2ad8604347a3b625b786446f6a286e5461aeb2da54579
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `couchdb:3-nouveau` - linux; amd64

```console
$ docker pull couchdb@sha256:2915f6ce720ae91ca7a9ec7f62eab65861b5724eb0632f9a5a9105e851534213
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **150.1 MB (150065626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc87d56680e8e3063e4995096f7aea2fa88e347709e2f1d329c36b273a4813cd`
-	Entrypoint: `["tini","--"]`
-	Default Command: `["\/usr\/bin\/java","-server","-Djava.awt.headless=true","-Xmx2g","-jar","\/opt\/nouveau\/lib\/nouveau-1.0-SNAPSHOT.jar","server","\/opt\/nouveau\/etc\/nouveau.yaml"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 16 Dec 2026 01:15:39 GMT
ENV GPG_COUCH_KEY=390EF70BB1EA12B2773962950EE62FB37A00258D
# Wed, 16 Dec 2026 01:15:39 GMT
ENV COUCHDB_VERSION=3.5.4.2
# Wed, 16 Dec 2026 01:15:39 GMT
RUN set -eux;     groupadd -g 5984 -r nouveau;     useradd -u 5984 -d /opt/nouveau -g nouveau nouveau;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         gnupg         openjdk-21-jre-headless         tini     ;     tini --version;         export GNUPGHOME="$(mktemp -d)";     curl -fsSL -o "$GNUPGHOME/keys.asc" https://couchdb.apache.org/repo/keys.asc;     gpg --batch --import "$GNUPGHOME/keys.asc";     gpg --batch --export "$GPG_COUCH_KEY" > /usr/share/keyrings/couchdb-archive-keyring.gpg;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     apt-get purge -y --auto-remove curl gnupg;         . /etc/os-release;     {         echo 'Types: deb';         echo 'URIs: https://apache.jfrog.io/artifactory/couchdb-deb/';         echo "Suites: $VERSION_CODENAME";         echo 'Components: main';         echo 'Signed-By: /usr/share/keyrings/couchdb-archive-keyring.gpg';     } > /etc/apt/sources.list.d/couchdb.sources;     apt-get update;     echo "couchdb-nouveau couchdb-nouveau/enable select false" | debconf-set-selections;     DEBIAN_FRONTEND=noninteractive COUCHDB_NOUVEAU_ENABLE=1 apt-get install -y --no-install-recommends         couchdb-nouveau="$COUCHDB_VERSION~$VERSION_CODENAME";     apt-get dist-clean # buildkit
# Wed, 16 Dec 2026 01:15:39 GMT
COPY nouveau.yaml /opt/nouveau/etc/nouveau.yaml # buildkit
# Wed, 16 Dec 2026 01:15:39 GMT
VOLUME [/opt/nouveau/data]
# Wed, 16 Dec 2026 01:15:39 GMT
EXPOSE map[5987/tcp:{} 5988/tcp:{}]
# Wed, 16 Dec 2026 01:15:39 GMT
ENTRYPOINT ["tini" "--"]
# Wed, 16 Dec 2026 01:15:39 GMT
CMD ["/usr/bin/java" "-server" "-Djava.awt.headless=true" "-Xmx2g" "-jar" "/opt/nouveau/lib/nouveau-1.0-SNAPSHOT.jar" "server" "/opt/nouveau/etc/nouveau.yaml"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b13f1ecbe521c9ed31f70b45c03c4b0d707c1c8e39c9f20b779dbf209577ed3`  
		Last Modified: Wed, 16 Dec 2026 01:16:41 GMT  
		Size: 120.2 MB (120223026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03b2f4d741984e098647f702f9b1bfeb78715ce191a4c7b862f8b4cbbd903c36`  
		Last Modified: Wed, 16 Dec 2026 01:16:38 GMT  
		Size: 418.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `couchdb:3-nouveau` - unknown; unknown

```console
$ docker pull couchdb@sha256:1fcfe1b0ca57e34a231d40752bad37661d7da36077aed527f89f4ed821e6d125
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (3004812 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5cdb163f32f7d20fadb20da1af9450fb4b78c5cbfa2b0ca4414709da8bc5cac`

```dockerfile
```

-	Layers:
	-	`sha256:42c94d52464798c468367fee3dd961ea5c3ca35c57d58b8368efd9125b069344`  
		Last Modified: Wed, 16 Dec 2026 01:16:38 GMT  
		Size: 3.0 MB (2990670 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ad4bdd23f7221cb6cdd20cea0d64b84a07be70c8318a3c6dad7689c0e5e0c0f`  
		Last Modified: Wed, 16 Dec 2026 01:16:38 GMT  
		Size: 14.1 KB (14142 bytes)  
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
