## `couchdb:3-nouveau`

```console
$ docker pull couchdb@sha256:29a5692d4cb5020634ee8941f7baf7ed34711cea27b8c73a44dcbf3739e2502e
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
$ docker pull couchdb@sha256:c4a821cd27350a0c7ac02a3b33fcb4a8674a5015d975f95438bbef9cb7fed4dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.8 MB (149771026 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:832bbdc26db60ea7cec12dc7d25b393293f040755ffe3b461677e3cdd2715f14`
-	Entrypoint: `["tini","--"]`
-	Default Command: `["\/usr\/bin\/java","-server","-Djava.awt.headless=true","-Xmx2g","-jar","\/opt\/nouveau\/lib\/nouveau-1.0-SNAPSHOT.jar","server","\/opt\/nouveau\/etc\/nouveau.yaml"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 16 Dec 2026 01:17:56 GMT
ENV GPG_COUCH_KEY=390EF70BB1EA12B2773962950EE62FB37A00258D
# Wed, 16 Dec 2026 01:17:56 GMT
ENV COUCHDB_VERSION=3.5.4.2
# Wed, 16 Dec 2026 01:17:56 GMT
RUN set -eux;     groupadd -g 5984 -r nouveau;     useradd -u 5984 -d /opt/nouveau -g nouveau nouveau;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         curl         gnupg         openjdk-21-jre-headless         tini     ;     tini --version;         export GNUPGHOME="$(mktemp -d)";     curl -fsSL -o "$GNUPGHOME/keys.asc" https://couchdb.apache.org/repo/keys.asc;     gpg --batch --import "$GNUPGHOME/keys.asc";     gpg --batch --export "$GPG_COUCH_KEY" > /usr/share/keyrings/couchdb-archive-keyring.gpg;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     apt-get purge -y --auto-remove curl gnupg;         . /etc/os-release;     {         echo 'Types: deb';         echo 'URIs: https://apache.jfrog.io/artifactory/couchdb-deb/';         echo "Suites: $VERSION_CODENAME";         echo 'Components: main';         echo 'Signed-By: /usr/share/keyrings/couchdb-archive-keyring.gpg';     } > /etc/apt/sources.list.d/couchdb.sources;     apt-get update;     echo "couchdb-nouveau couchdb-nouveau/enable select false" | debconf-set-selections;     DEBIAN_FRONTEND=noninteractive COUCHDB_NOUVEAU_ENABLE=1 apt-get install -y --no-install-recommends         couchdb-nouveau="$COUCHDB_VERSION~$VERSION_CODENAME";     apt-get dist-clean # buildkit
# Wed, 16 Dec 2026 01:17:56 GMT
COPY nouveau.yaml /opt/nouveau/etc/nouveau.yaml # buildkit
# Wed, 16 Dec 2026 01:17:56 GMT
VOLUME [/opt/nouveau/data]
# Wed, 16 Dec 2026 01:17:56 GMT
EXPOSE map[5987/tcp:{} 5988/tcp:{}]
# Wed, 16 Dec 2026 01:17:56 GMT
ENTRYPOINT ["tini" "--"]
# Wed, 16 Dec 2026 01:17:56 GMT
CMD ["/usr/bin/java" "-server" "-Djava.awt.headless=true" "-Xmx2g" "-jar" "/opt/nouveau/lib/nouveau-1.0-SNAPSHOT.jar" "server" "/opt/nouveau/etc/nouveau.yaml"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19f17a442f94b3417f64211ce406eb0fa5cd94d7f0eb7b27c07dba11c703c280`  
		Last Modified: Wed, 16 Dec 2026 01:18:44 GMT  
		Size: 119.6 MB (119572572 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4398f5a2542f38c9ed4c363a94fa2f9548c86e716e0b38e3f8df73d2275d8c13`  
		Last Modified: Wed, 16 Dec 2026 01:18:41 GMT  
		Size: 420.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `couchdb:3-nouveau` - unknown; unknown

```console
$ docker pull couchdb@sha256:f513096165cc54b362151aca75383756f8814232b72fd3f50f1353b33326fbb7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (3003558 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48b21282eb35c1f93e1b525326ead0dc6283c9f04241b27ed262d0caac2b64fa`

```dockerfile
```

-	Layers:
	-	`sha256:0b09258816c600c9bf012bae396465b3045a03095cf09bc45c9e0a2df340b58a`  
		Last Modified: Wed, 16 Dec 2026 01:18:41 GMT  
		Size: 3.0 MB (2989324 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f637e574d346b4b9854a5f3ff1a0326785a92796c11ab8f0bbbe1f20675d0c1`  
		Last Modified: Wed, 16 Dec 2026 01:18:41 GMT  
		Size: 14.2 KB (14234 bytes)  
		MIME: application/vnd.in-toto+json
