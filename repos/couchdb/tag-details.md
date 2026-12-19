<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `couchdb`

-	[`couchdb:3`](#couchdb3)
-	[`couchdb:3-nouveau`](#couchdb3-nouveau)
-	[`couchdb:3.5`](#couchdb35)
-	[`couchdb:3.5-nouveau`](#couchdb35-nouveau)
-	[`couchdb:3.5.4`](#couchdb354)
-	[`couchdb:3.5.4-nouveau`](#couchdb354-nouveau)
-	[`couchdb:latest`](#couchdblatest)

## `couchdb:3`

```console
$ docker pull couchdb@sha256:7a230ebf27b5889f263108ea3d3bb37ae3337302c4a40520ded6571690425214
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `couchdb:3` - linux; amd64

```console
$ docker pull couchdb@sha256:9200e623878bf4036fdf449355e83bd274a27d28384448cb0d52be7028be7e44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.8 MB (114812500 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7712d6e4e8133784279e012ec50284c8a6b879942bb4a195e2a9057e09264af`
-	Entrypoint: `["tini","--","\/docker-entrypoint.sh"]`
-	Default Command: `["\/opt\/couchdb\/bin\/couchdb"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 16 Dec 2026 01:15:35 GMT
ENV GPG_COUCH_KEY=390EF70BB1EA12B2773962950EE62FB37A00258D
# Wed, 16 Dec 2026 01:15:35 GMT
ENV COUCHDB_VERSION=3.5.4.2
# Wed, 16 Dec 2026 01:15:35 GMT
RUN set -eux;     groupadd -g 5984 -r couchdb;     useradd -u 5984 -d /opt/couchdb -g couchdb couchdb;         apt-get update;     apt-get install -y --no-install-recommends ca-certificates curl gnupg tini;     tini --version;         export GNUPGHOME="$(mktemp -d)";     curl -fsSL -o "$GNUPGHOME/keys.asc" https://couchdb.apache.org/repo/keys.asc;     gpg --batch --import "$GNUPGHOME/keys.asc";     gpg --batch --export "$GPG_COUCH_KEY" > /usr/share/keyrings/couchdb-archive-keyring.gpg;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     apt-get purge -y --auto-remove gnupg;         . /etc/os-release;     {         echo 'Types: deb';         echo 'URIs: https://apache.jfrog.io/artifactory/couchdb-deb/';         echo "Suites: $VERSION_CODENAME";         echo 'Components: main';         echo 'Signed-By: /usr/share/keyrings/couchdb-archive-keyring.gpg';     } > /etc/apt/sources.list.d/couchdb.sources;     apt-get update;     echo "couchdb couchdb/mode select none" | debconf-set-selections;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         couchdb="$COUCHDB_VERSION~$VERSION_CODENAME";     apt-get dist-clean;         rm -rf /opt/couchdb/nouveau /opt/couchdb/etc/nouveau.yaml;     rmdir /var/lib/couchdb /var/log/couchdb;     rm /opt/couchdb/data /opt/couchdb/var/log;     mkdir -p /opt/couchdb/data /opt/couchdb/var/log;     chown couchdb:couchdb /opt/couchdb/data /opt/couchdb/var/log;     chmod 777 /opt/couchdb/data /opt/couchdb/var/log;     rm /opt/couchdb/etc/default.d/10-filelog.ini;     find /opt/couchdb         \( -path /opt/couchdb/bin -o -path '/opt/couchdb/erts-*' -o -path /opt/couchdb/lib             -o -path /opt/couchdb/releases -o -path /opt/couchdb/share \) -prune         -o \! \( -user couchdb -group couchdb \) -exec chown -f couchdb:couchdb '{}' +;     find /opt/couchdb/etc -type d ! -perm 0755 -exec chmod -f 0755 '{}' +;     find /opt/couchdb/etc -type f ! -perm 0644 -exec chmod -f 0644 '{}' +;     chmod -f 0777 /opt/couchdb/etc/local.d;     ln -s usr/local/bin/docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 01:15:35 GMT
COPY --chown=couchdb:couchdb 10-docker-default.ini /opt/couchdb/etc/default.d/ # buildkit
# Wed, 16 Dec 2026 01:15:35 GMT
COPY --chown=couchdb:couchdb vm.args /opt/couchdb/etc/ # buildkit
# Wed, 16 Dec 2026 01:15:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:15:35 GMT
ENTRYPOINT ["tini" "--" "/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:15:35 GMT
VOLUME [/opt/couchdb/data]
# Wed, 16 Dec 2026 01:15:35 GMT
EXPOSE map[4369/tcp:{} 5984/tcp:{} 9100/tcp:{}]
# Wed, 16 Dec 2026 01:15:35 GMT
CMD ["/opt/couchdb/bin/couchdb"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbd39e52efbe378398b937abdf747183b106fe8f4e3375994f759d0f887b80f6`  
		Last Modified: Wed, 16 Dec 2026 01:15:53 GMT  
		Size: 85.0 MB (84966554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8b77172b559405bfed6284ad6c58e08d0a3b54515729009d8abfab01d1ea948`  
		Last Modified: Wed, 16 Dec 2026 01:15:51 GMT  
		Size: 376.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:572c1885982f6131171aed5821d51d4bbd8c4b81fd764c22b7ff982ad21f984d`  
		Last Modified: Wed, 16 Dec 2026 01:15:51 GMT  
		Size: 1.2 KB (1245 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25d58b407bcfeb46dabf3d45917e29b9f4399e3cee04370249b2b58adb4ec0ad`  
		Last Modified: Wed, 16 Dec 2026 01:15:51 GMT  
		Size: 2.1 KB (2143 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `couchdb:3` - unknown; unknown

```console
$ docker pull couchdb@sha256:664c5007bbe13acde8d0a9b6150571724786dba510198ec4af6c077c680b994c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3593528 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4d5f4f3244473fcd3ba1422e417cc42e0d3248a160f304834da98f472a923863`

```dockerfile
```

-	Layers:
	-	`sha256:99e38b9319ff9776edc41624ef0f0fe89dd0b16ba80417010bdb55ae0a08f18c`  
		Last Modified: Wed, 16 Dec 2026 01:15:51 GMT  
		Size: 3.6 MB (3572688 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4d1acc609f5725178cf48bf2cc8d0d713cb0d0d8bb3cea1b624808d3f92d5f04`  
		Last Modified: Wed, 16 Dec 2026 01:15:51 GMT  
		Size: 20.8 KB (20840 bytes)  
		MIME: application/vnd.in-toto+json

### `couchdb:3` - linux; arm64 variant v8

```console
$ docker pull couchdb@sha256:16a42d63b9e19790f724054fc54bb9f00a114412ae37dcb9d90b83347dbaccc2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.1 MB (115074237 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e6e9490eda80bba8a31278065e8cf8e418efca91825a95ba5c8ecba0cfcb057`
-	Entrypoint: `["tini","--","\/docker-entrypoint.sh"]`
-	Default Command: `["\/opt\/couchdb\/bin\/couchdb"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 16 Dec 2026 01:17:47 GMT
ENV GPG_COUCH_KEY=390EF70BB1EA12B2773962950EE62FB37A00258D
# Wed, 16 Dec 2026 01:17:47 GMT
ENV COUCHDB_VERSION=3.5.4.2
# Wed, 16 Dec 2026 01:17:47 GMT
RUN set -eux;     groupadd -g 5984 -r couchdb;     useradd -u 5984 -d /opt/couchdb -g couchdb couchdb;         apt-get update;     apt-get install -y --no-install-recommends ca-certificates curl gnupg tini;     tini --version;         export GNUPGHOME="$(mktemp -d)";     curl -fsSL -o "$GNUPGHOME/keys.asc" https://couchdb.apache.org/repo/keys.asc;     gpg --batch --import "$GNUPGHOME/keys.asc";     gpg --batch --export "$GPG_COUCH_KEY" > /usr/share/keyrings/couchdb-archive-keyring.gpg;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     apt-get purge -y --auto-remove gnupg;         . /etc/os-release;     {         echo 'Types: deb';         echo 'URIs: https://apache.jfrog.io/artifactory/couchdb-deb/';         echo "Suites: $VERSION_CODENAME";         echo 'Components: main';         echo 'Signed-By: /usr/share/keyrings/couchdb-archive-keyring.gpg';     } > /etc/apt/sources.list.d/couchdb.sources;     apt-get update;     echo "couchdb couchdb/mode select none" | debconf-set-selections;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         couchdb="$COUCHDB_VERSION~$VERSION_CODENAME";     apt-get dist-clean;         rm -rf /opt/couchdb/nouveau /opt/couchdb/etc/nouveau.yaml;     rmdir /var/lib/couchdb /var/log/couchdb;     rm /opt/couchdb/data /opt/couchdb/var/log;     mkdir -p /opt/couchdb/data /opt/couchdb/var/log;     chown couchdb:couchdb /opt/couchdb/data /opt/couchdb/var/log;     chmod 777 /opt/couchdb/data /opt/couchdb/var/log;     rm /opt/couchdb/etc/default.d/10-filelog.ini;     find /opt/couchdb         \( -path /opt/couchdb/bin -o -path '/opt/couchdb/erts-*' -o -path /opt/couchdb/lib             -o -path /opt/couchdb/releases -o -path /opt/couchdb/share \) -prune         -o \! \( -user couchdb -group couchdb \) -exec chown -f couchdb:couchdb '{}' +;     find /opt/couchdb/etc -type d ! -perm 0755 -exec chmod -f 0755 '{}' +;     find /opt/couchdb/etc -type f ! -perm 0644 -exec chmod -f 0644 '{}' +;     chmod -f 0777 /opt/couchdb/etc/local.d;     ln -s usr/local/bin/docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 01:17:47 GMT
COPY --chown=couchdb:couchdb 10-docker-default.ini /opt/couchdb/etc/default.d/ # buildkit
# Wed, 16 Dec 2026 01:17:47 GMT
COPY --chown=couchdb:couchdb vm.args /opt/couchdb/etc/ # buildkit
# Wed, 16 Dec 2026 01:17:47 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:17:47 GMT
ENTRYPOINT ["tini" "--" "/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:17:47 GMT
VOLUME [/opt/couchdb/data]
# Wed, 16 Dec 2026 01:17:47 GMT
EXPOSE map[4369/tcp:{} 5984/tcp:{} 9100/tcp:{}]
# Wed, 16 Dec 2026 01:17:47 GMT
CMD ["/opt/couchdb/bin/couchdb"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e3fe215a4c155cb446c799e4bc90663b6205a70b2a14848488c70847b030620`  
		Last Modified: Wed, 16 Dec 2026 01:18:04 GMT  
		Size: 84.9 MB (84872436 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:312da8f4af9d5c399cf7786e02148b84b026c2948203f0fb8e3502a47b44af7a`  
		Last Modified: Wed, 16 Dec 2026 01:18:02 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8668a15fb18fbb83f8e58a4cac15a1a931f512980d80479ef595d4992cff042b`  
		Last Modified: Wed, 16 Dec 2026 01:18:02 GMT  
		Size: 1.2 KB (1246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d8e03cda9265e8d3577a5ba7c0670abe1cd9f74f05d1b0c3c79bdf93bc92d40`  
		Last Modified: Wed, 16 Dec 2026 01:18:02 GMT  
		Size: 2.1 KB (2143 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `couchdb:3` - unknown; unknown

```console
$ docker pull couchdb@sha256:f3f463ded5dd4137f7e51840efd5c4cf5fd24ef9a1f983a20b8d27693d6fdd5f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3593949 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b239e7e45823797463a3367dcf828547005316087ccd180c399ec73b53962b47`

```dockerfile
```

-	Layers:
	-	`sha256:b0dd7da6d9e9f94c54919b9c7989f2549bad3d35ccfcaa1aff554e8d26102c32`  
		Last Modified: Wed, 16 Dec 2026 01:18:02 GMT  
		Size: 3.6 MB (3573005 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:feac487c63bef136b8d88076c9e1675254787ca879a338409f3134c6b68ff1b9`  
		Last Modified: Wed, 16 Dec 2026 01:18:02 GMT  
		Size: 20.9 KB (20944 bytes)  
		MIME: application/vnd.in-toto+json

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

## `couchdb:3.5`

```console
$ docker pull couchdb@sha256:7a230ebf27b5889f263108ea3d3bb37ae3337302c4a40520ded6571690425214
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `couchdb:3.5` - linux; amd64

```console
$ docker pull couchdb@sha256:9200e623878bf4036fdf449355e83bd274a27d28384448cb0d52be7028be7e44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.8 MB (114812500 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7712d6e4e8133784279e012ec50284c8a6b879942bb4a195e2a9057e09264af`
-	Entrypoint: `["tini","--","\/docker-entrypoint.sh"]`
-	Default Command: `["\/opt\/couchdb\/bin\/couchdb"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 16 Dec 2026 01:15:35 GMT
ENV GPG_COUCH_KEY=390EF70BB1EA12B2773962950EE62FB37A00258D
# Wed, 16 Dec 2026 01:15:35 GMT
ENV COUCHDB_VERSION=3.5.4.2
# Wed, 16 Dec 2026 01:15:35 GMT
RUN set -eux;     groupadd -g 5984 -r couchdb;     useradd -u 5984 -d /opt/couchdb -g couchdb couchdb;         apt-get update;     apt-get install -y --no-install-recommends ca-certificates curl gnupg tini;     tini --version;         export GNUPGHOME="$(mktemp -d)";     curl -fsSL -o "$GNUPGHOME/keys.asc" https://couchdb.apache.org/repo/keys.asc;     gpg --batch --import "$GNUPGHOME/keys.asc";     gpg --batch --export "$GPG_COUCH_KEY" > /usr/share/keyrings/couchdb-archive-keyring.gpg;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     apt-get purge -y --auto-remove gnupg;         . /etc/os-release;     {         echo 'Types: deb';         echo 'URIs: https://apache.jfrog.io/artifactory/couchdb-deb/';         echo "Suites: $VERSION_CODENAME";         echo 'Components: main';         echo 'Signed-By: /usr/share/keyrings/couchdb-archive-keyring.gpg';     } > /etc/apt/sources.list.d/couchdb.sources;     apt-get update;     echo "couchdb couchdb/mode select none" | debconf-set-selections;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         couchdb="$COUCHDB_VERSION~$VERSION_CODENAME";     apt-get dist-clean;         rm -rf /opt/couchdb/nouveau /opt/couchdb/etc/nouveau.yaml;     rmdir /var/lib/couchdb /var/log/couchdb;     rm /opt/couchdb/data /opt/couchdb/var/log;     mkdir -p /opt/couchdb/data /opt/couchdb/var/log;     chown couchdb:couchdb /opt/couchdb/data /opt/couchdb/var/log;     chmod 777 /opt/couchdb/data /opt/couchdb/var/log;     rm /opt/couchdb/etc/default.d/10-filelog.ini;     find /opt/couchdb         \( -path /opt/couchdb/bin -o -path '/opt/couchdb/erts-*' -o -path /opt/couchdb/lib             -o -path /opt/couchdb/releases -o -path /opt/couchdb/share \) -prune         -o \! \( -user couchdb -group couchdb \) -exec chown -f couchdb:couchdb '{}' +;     find /opt/couchdb/etc -type d ! -perm 0755 -exec chmod -f 0755 '{}' +;     find /opt/couchdb/etc -type f ! -perm 0644 -exec chmod -f 0644 '{}' +;     chmod -f 0777 /opt/couchdb/etc/local.d;     ln -s usr/local/bin/docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 01:15:35 GMT
COPY --chown=couchdb:couchdb 10-docker-default.ini /opt/couchdb/etc/default.d/ # buildkit
# Wed, 16 Dec 2026 01:15:35 GMT
COPY --chown=couchdb:couchdb vm.args /opt/couchdb/etc/ # buildkit
# Wed, 16 Dec 2026 01:15:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:15:35 GMT
ENTRYPOINT ["tini" "--" "/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:15:35 GMT
VOLUME [/opt/couchdb/data]
# Wed, 16 Dec 2026 01:15:35 GMT
EXPOSE map[4369/tcp:{} 5984/tcp:{} 9100/tcp:{}]
# Wed, 16 Dec 2026 01:15:35 GMT
CMD ["/opt/couchdb/bin/couchdb"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbd39e52efbe378398b937abdf747183b106fe8f4e3375994f759d0f887b80f6`  
		Last Modified: Wed, 16 Dec 2026 01:15:53 GMT  
		Size: 85.0 MB (84966554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8b77172b559405bfed6284ad6c58e08d0a3b54515729009d8abfab01d1ea948`  
		Last Modified: Wed, 16 Dec 2026 01:15:51 GMT  
		Size: 376.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:572c1885982f6131171aed5821d51d4bbd8c4b81fd764c22b7ff982ad21f984d`  
		Last Modified: Wed, 16 Dec 2026 01:15:51 GMT  
		Size: 1.2 KB (1245 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25d58b407bcfeb46dabf3d45917e29b9f4399e3cee04370249b2b58adb4ec0ad`  
		Last Modified: Wed, 16 Dec 2026 01:15:51 GMT  
		Size: 2.1 KB (2143 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `couchdb:3.5` - unknown; unknown

```console
$ docker pull couchdb@sha256:664c5007bbe13acde8d0a9b6150571724786dba510198ec4af6c077c680b994c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3593528 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4d5f4f3244473fcd3ba1422e417cc42e0d3248a160f304834da98f472a923863`

```dockerfile
```

-	Layers:
	-	`sha256:99e38b9319ff9776edc41624ef0f0fe89dd0b16ba80417010bdb55ae0a08f18c`  
		Last Modified: Wed, 16 Dec 2026 01:15:51 GMT  
		Size: 3.6 MB (3572688 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4d1acc609f5725178cf48bf2cc8d0d713cb0d0d8bb3cea1b624808d3f92d5f04`  
		Last Modified: Wed, 16 Dec 2026 01:15:51 GMT  
		Size: 20.8 KB (20840 bytes)  
		MIME: application/vnd.in-toto+json

### `couchdb:3.5` - linux; arm64 variant v8

```console
$ docker pull couchdb@sha256:16a42d63b9e19790f724054fc54bb9f00a114412ae37dcb9d90b83347dbaccc2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.1 MB (115074237 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e6e9490eda80bba8a31278065e8cf8e418efca91825a95ba5c8ecba0cfcb057`
-	Entrypoint: `["tini","--","\/docker-entrypoint.sh"]`
-	Default Command: `["\/opt\/couchdb\/bin\/couchdb"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 16 Dec 2026 01:17:47 GMT
ENV GPG_COUCH_KEY=390EF70BB1EA12B2773962950EE62FB37A00258D
# Wed, 16 Dec 2026 01:17:47 GMT
ENV COUCHDB_VERSION=3.5.4.2
# Wed, 16 Dec 2026 01:17:47 GMT
RUN set -eux;     groupadd -g 5984 -r couchdb;     useradd -u 5984 -d /opt/couchdb -g couchdb couchdb;         apt-get update;     apt-get install -y --no-install-recommends ca-certificates curl gnupg tini;     tini --version;         export GNUPGHOME="$(mktemp -d)";     curl -fsSL -o "$GNUPGHOME/keys.asc" https://couchdb.apache.org/repo/keys.asc;     gpg --batch --import "$GNUPGHOME/keys.asc";     gpg --batch --export "$GPG_COUCH_KEY" > /usr/share/keyrings/couchdb-archive-keyring.gpg;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     apt-get purge -y --auto-remove gnupg;         . /etc/os-release;     {         echo 'Types: deb';         echo 'URIs: https://apache.jfrog.io/artifactory/couchdb-deb/';         echo "Suites: $VERSION_CODENAME";         echo 'Components: main';         echo 'Signed-By: /usr/share/keyrings/couchdb-archive-keyring.gpg';     } > /etc/apt/sources.list.d/couchdb.sources;     apt-get update;     echo "couchdb couchdb/mode select none" | debconf-set-selections;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         couchdb="$COUCHDB_VERSION~$VERSION_CODENAME";     apt-get dist-clean;         rm -rf /opt/couchdb/nouveau /opt/couchdb/etc/nouveau.yaml;     rmdir /var/lib/couchdb /var/log/couchdb;     rm /opt/couchdb/data /opt/couchdb/var/log;     mkdir -p /opt/couchdb/data /opt/couchdb/var/log;     chown couchdb:couchdb /opt/couchdb/data /opt/couchdb/var/log;     chmod 777 /opt/couchdb/data /opt/couchdb/var/log;     rm /opt/couchdb/etc/default.d/10-filelog.ini;     find /opt/couchdb         \( -path /opt/couchdb/bin -o -path '/opt/couchdb/erts-*' -o -path /opt/couchdb/lib             -o -path /opt/couchdb/releases -o -path /opt/couchdb/share \) -prune         -o \! \( -user couchdb -group couchdb \) -exec chown -f couchdb:couchdb '{}' +;     find /opt/couchdb/etc -type d ! -perm 0755 -exec chmod -f 0755 '{}' +;     find /opt/couchdb/etc -type f ! -perm 0644 -exec chmod -f 0644 '{}' +;     chmod -f 0777 /opt/couchdb/etc/local.d;     ln -s usr/local/bin/docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 01:17:47 GMT
COPY --chown=couchdb:couchdb 10-docker-default.ini /opt/couchdb/etc/default.d/ # buildkit
# Wed, 16 Dec 2026 01:17:47 GMT
COPY --chown=couchdb:couchdb vm.args /opt/couchdb/etc/ # buildkit
# Wed, 16 Dec 2026 01:17:47 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:17:47 GMT
ENTRYPOINT ["tini" "--" "/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:17:47 GMT
VOLUME [/opt/couchdb/data]
# Wed, 16 Dec 2026 01:17:47 GMT
EXPOSE map[4369/tcp:{} 5984/tcp:{} 9100/tcp:{}]
# Wed, 16 Dec 2026 01:17:47 GMT
CMD ["/opt/couchdb/bin/couchdb"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e3fe215a4c155cb446c799e4bc90663b6205a70b2a14848488c70847b030620`  
		Last Modified: Wed, 16 Dec 2026 01:18:04 GMT  
		Size: 84.9 MB (84872436 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:312da8f4af9d5c399cf7786e02148b84b026c2948203f0fb8e3502a47b44af7a`  
		Last Modified: Wed, 16 Dec 2026 01:18:02 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8668a15fb18fbb83f8e58a4cac15a1a931f512980d80479ef595d4992cff042b`  
		Last Modified: Wed, 16 Dec 2026 01:18:02 GMT  
		Size: 1.2 KB (1246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d8e03cda9265e8d3577a5ba7c0670abe1cd9f74f05d1b0c3c79bdf93bc92d40`  
		Last Modified: Wed, 16 Dec 2026 01:18:02 GMT  
		Size: 2.1 KB (2143 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `couchdb:3.5` - unknown; unknown

```console
$ docker pull couchdb@sha256:f3f463ded5dd4137f7e51840efd5c4cf5fd24ef9a1f983a20b8d27693d6fdd5f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3593949 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b239e7e45823797463a3367dcf828547005316087ccd180c399ec73b53962b47`

```dockerfile
```

-	Layers:
	-	`sha256:b0dd7da6d9e9f94c54919b9c7989f2549bad3d35ccfcaa1aff554e8d26102c32`  
		Last Modified: Wed, 16 Dec 2026 01:18:02 GMT  
		Size: 3.6 MB (3573005 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:feac487c63bef136b8d88076c9e1675254787ca879a338409f3134c6b68ff1b9`  
		Last Modified: Wed, 16 Dec 2026 01:18:02 GMT  
		Size: 20.9 KB (20944 bytes)  
		MIME: application/vnd.in-toto+json

## `couchdb:3.5-nouveau`

```console
$ docker pull couchdb@sha256:25b2668987b9f9c7b9a2ad8604347a3b625b786446f6a286e5461aeb2da54579
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `couchdb:3.5-nouveau` - linux; amd64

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

### `couchdb:3.5-nouveau` - unknown; unknown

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

### `couchdb:3.5-nouveau` - linux; arm64 variant v8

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

### `couchdb:3.5-nouveau` - unknown; unknown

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

## `couchdb:3.5.4`

```console
$ docker pull couchdb@sha256:7a230ebf27b5889f263108ea3d3bb37ae3337302c4a40520ded6571690425214
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `couchdb:3.5.4` - linux; amd64

```console
$ docker pull couchdb@sha256:9200e623878bf4036fdf449355e83bd274a27d28384448cb0d52be7028be7e44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.8 MB (114812500 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7712d6e4e8133784279e012ec50284c8a6b879942bb4a195e2a9057e09264af`
-	Entrypoint: `["tini","--","\/docker-entrypoint.sh"]`
-	Default Command: `["\/opt\/couchdb\/bin\/couchdb"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 16 Dec 2026 01:15:35 GMT
ENV GPG_COUCH_KEY=390EF70BB1EA12B2773962950EE62FB37A00258D
# Wed, 16 Dec 2026 01:15:35 GMT
ENV COUCHDB_VERSION=3.5.4.2
# Wed, 16 Dec 2026 01:15:35 GMT
RUN set -eux;     groupadd -g 5984 -r couchdb;     useradd -u 5984 -d /opt/couchdb -g couchdb couchdb;         apt-get update;     apt-get install -y --no-install-recommends ca-certificates curl gnupg tini;     tini --version;         export GNUPGHOME="$(mktemp -d)";     curl -fsSL -o "$GNUPGHOME/keys.asc" https://couchdb.apache.org/repo/keys.asc;     gpg --batch --import "$GNUPGHOME/keys.asc";     gpg --batch --export "$GPG_COUCH_KEY" > /usr/share/keyrings/couchdb-archive-keyring.gpg;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     apt-get purge -y --auto-remove gnupg;         . /etc/os-release;     {         echo 'Types: deb';         echo 'URIs: https://apache.jfrog.io/artifactory/couchdb-deb/';         echo "Suites: $VERSION_CODENAME";         echo 'Components: main';         echo 'Signed-By: /usr/share/keyrings/couchdb-archive-keyring.gpg';     } > /etc/apt/sources.list.d/couchdb.sources;     apt-get update;     echo "couchdb couchdb/mode select none" | debconf-set-selections;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         couchdb="$COUCHDB_VERSION~$VERSION_CODENAME";     apt-get dist-clean;         rm -rf /opt/couchdb/nouveau /opt/couchdb/etc/nouveau.yaml;     rmdir /var/lib/couchdb /var/log/couchdb;     rm /opt/couchdb/data /opt/couchdb/var/log;     mkdir -p /opt/couchdb/data /opt/couchdb/var/log;     chown couchdb:couchdb /opt/couchdb/data /opt/couchdb/var/log;     chmod 777 /opt/couchdb/data /opt/couchdb/var/log;     rm /opt/couchdb/etc/default.d/10-filelog.ini;     find /opt/couchdb         \( -path /opt/couchdb/bin -o -path '/opt/couchdb/erts-*' -o -path /opt/couchdb/lib             -o -path /opt/couchdb/releases -o -path /opt/couchdb/share \) -prune         -o \! \( -user couchdb -group couchdb \) -exec chown -f couchdb:couchdb '{}' +;     find /opt/couchdb/etc -type d ! -perm 0755 -exec chmod -f 0755 '{}' +;     find /opt/couchdb/etc -type f ! -perm 0644 -exec chmod -f 0644 '{}' +;     chmod -f 0777 /opt/couchdb/etc/local.d;     ln -s usr/local/bin/docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 01:15:35 GMT
COPY --chown=couchdb:couchdb 10-docker-default.ini /opt/couchdb/etc/default.d/ # buildkit
# Wed, 16 Dec 2026 01:15:35 GMT
COPY --chown=couchdb:couchdb vm.args /opt/couchdb/etc/ # buildkit
# Wed, 16 Dec 2026 01:15:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:15:35 GMT
ENTRYPOINT ["tini" "--" "/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:15:35 GMT
VOLUME [/opt/couchdb/data]
# Wed, 16 Dec 2026 01:15:35 GMT
EXPOSE map[4369/tcp:{} 5984/tcp:{} 9100/tcp:{}]
# Wed, 16 Dec 2026 01:15:35 GMT
CMD ["/opt/couchdb/bin/couchdb"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbd39e52efbe378398b937abdf747183b106fe8f4e3375994f759d0f887b80f6`  
		Last Modified: Wed, 16 Dec 2026 01:15:53 GMT  
		Size: 85.0 MB (84966554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8b77172b559405bfed6284ad6c58e08d0a3b54515729009d8abfab01d1ea948`  
		Last Modified: Wed, 16 Dec 2026 01:15:51 GMT  
		Size: 376.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:572c1885982f6131171aed5821d51d4bbd8c4b81fd764c22b7ff982ad21f984d`  
		Last Modified: Wed, 16 Dec 2026 01:15:51 GMT  
		Size: 1.2 KB (1245 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25d58b407bcfeb46dabf3d45917e29b9f4399e3cee04370249b2b58adb4ec0ad`  
		Last Modified: Wed, 16 Dec 2026 01:15:51 GMT  
		Size: 2.1 KB (2143 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `couchdb:3.5.4` - unknown; unknown

```console
$ docker pull couchdb@sha256:664c5007bbe13acde8d0a9b6150571724786dba510198ec4af6c077c680b994c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3593528 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4d5f4f3244473fcd3ba1422e417cc42e0d3248a160f304834da98f472a923863`

```dockerfile
```

-	Layers:
	-	`sha256:99e38b9319ff9776edc41624ef0f0fe89dd0b16ba80417010bdb55ae0a08f18c`  
		Last Modified: Wed, 16 Dec 2026 01:15:51 GMT  
		Size: 3.6 MB (3572688 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4d1acc609f5725178cf48bf2cc8d0d713cb0d0d8bb3cea1b624808d3f92d5f04`  
		Last Modified: Wed, 16 Dec 2026 01:15:51 GMT  
		Size: 20.8 KB (20840 bytes)  
		MIME: application/vnd.in-toto+json

### `couchdb:3.5.4` - linux; arm64 variant v8

```console
$ docker pull couchdb@sha256:16a42d63b9e19790f724054fc54bb9f00a114412ae37dcb9d90b83347dbaccc2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.1 MB (115074237 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e6e9490eda80bba8a31278065e8cf8e418efca91825a95ba5c8ecba0cfcb057`
-	Entrypoint: `["tini","--","\/docker-entrypoint.sh"]`
-	Default Command: `["\/opt\/couchdb\/bin\/couchdb"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 16 Dec 2026 01:17:47 GMT
ENV GPG_COUCH_KEY=390EF70BB1EA12B2773962950EE62FB37A00258D
# Wed, 16 Dec 2026 01:17:47 GMT
ENV COUCHDB_VERSION=3.5.4.2
# Wed, 16 Dec 2026 01:17:47 GMT
RUN set -eux;     groupadd -g 5984 -r couchdb;     useradd -u 5984 -d /opt/couchdb -g couchdb couchdb;         apt-get update;     apt-get install -y --no-install-recommends ca-certificates curl gnupg tini;     tini --version;         export GNUPGHOME="$(mktemp -d)";     curl -fsSL -o "$GNUPGHOME/keys.asc" https://couchdb.apache.org/repo/keys.asc;     gpg --batch --import "$GNUPGHOME/keys.asc";     gpg --batch --export "$GPG_COUCH_KEY" > /usr/share/keyrings/couchdb-archive-keyring.gpg;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     apt-get purge -y --auto-remove gnupg;         . /etc/os-release;     {         echo 'Types: deb';         echo 'URIs: https://apache.jfrog.io/artifactory/couchdb-deb/';         echo "Suites: $VERSION_CODENAME";         echo 'Components: main';         echo 'Signed-By: /usr/share/keyrings/couchdb-archive-keyring.gpg';     } > /etc/apt/sources.list.d/couchdb.sources;     apt-get update;     echo "couchdb couchdb/mode select none" | debconf-set-selections;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         couchdb="$COUCHDB_VERSION~$VERSION_CODENAME";     apt-get dist-clean;         rm -rf /opt/couchdb/nouveau /opt/couchdb/etc/nouveau.yaml;     rmdir /var/lib/couchdb /var/log/couchdb;     rm /opt/couchdb/data /opt/couchdb/var/log;     mkdir -p /opt/couchdb/data /opt/couchdb/var/log;     chown couchdb:couchdb /opt/couchdb/data /opt/couchdb/var/log;     chmod 777 /opt/couchdb/data /opt/couchdb/var/log;     rm /opt/couchdb/etc/default.d/10-filelog.ini;     find /opt/couchdb         \( -path /opt/couchdb/bin -o -path '/opt/couchdb/erts-*' -o -path /opt/couchdb/lib             -o -path /opt/couchdb/releases -o -path /opt/couchdb/share \) -prune         -o \! \( -user couchdb -group couchdb \) -exec chown -f couchdb:couchdb '{}' +;     find /opt/couchdb/etc -type d ! -perm 0755 -exec chmod -f 0755 '{}' +;     find /opt/couchdb/etc -type f ! -perm 0644 -exec chmod -f 0644 '{}' +;     chmod -f 0777 /opt/couchdb/etc/local.d;     ln -s usr/local/bin/docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 01:17:47 GMT
COPY --chown=couchdb:couchdb 10-docker-default.ini /opt/couchdb/etc/default.d/ # buildkit
# Wed, 16 Dec 2026 01:17:47 GMT
COPY --chown=couchdb:couchdb vm.args /opt/couchdb/etc/ # buildkit
# Wed, 16 Dec 2026 01:17:47 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:17:47 GMT
ENTRYPOINT ["tini" "--" "/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:17:47 GMT
VOLUME [/opt/couchdb/data]
# Wed, 16 Dec 2026 01:17:47 GMT
EXPOSE map[4369/tcp:{} 5984/tcp:{} 9100/tcp:{}]
# Wed, 16 Dec 2026 01:17:47 GMT
CMD ["/opt/couchdb/bin/couchdb"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e3fe215a4c155cb446c799e4bc90663b6205a70b2a14848488c70847b030620`  
		Last Modified: Wed, 16 Dec 2026 01:18:04 GMT  
		Size: 84.9 MB (84872436 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:312da8f4af9d5c399cf7786e02148b84b026c2948203f0fb8e3502a47b44af7a`  
		Last Modified: Wed, 16 Dec 2026 01:18:02 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8668a15fb18fbb83f8e58a4cac15a1a931f512980d80479ef595d4992cff042b`  
		Last Modified: Wed, 16 Dec 2026 01:18:02 GMT  
		Size: 1.2 KB (1246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d8e03cda9265e8d3577a5ba7c0670abe1cd9f74f05d1b0c3c79bdf93bc92d40`  
		Last Modified: Wed, 16 Dec 2026 01:18:02 GMT  
		Size: 2.1 KB (2143 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `couchdb:3.5.4` - unknown; unknown

```console
$ docker pull couchdb@sha256:f3f463ded5dd4137f7e51840efd5c4cf5fd24ef9a1f983a20b8d27693d6fdd5f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3593949 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b239e7e45823797463a3367dcf828547005316087ccd180c399ec73b53962b47`

```dockerfile
```

-	Layers:
	-	`sha256:b0dd7da6d9e9f94c54919b9c7989f2549bad3d35ccfcaa1aff554e8d26102c32`  
		Last Modified: Wed, 16 Dec 2026 01:18:02 GMT  
		Size: 3.6 MB (3573005 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:feac487c63bef136b8d88076c9e1675254787ca879a338409f3134c6b68ff1b9`  
		Last Modified: Wed, 16 Dec 2026 01:18:02 GMT  
		Size: 20.9 KB (20944 bytes)  
		MIME: application/vnd.in-toto+json

## `couchdb:3.5.4-nouveau`

```console
$ docker pull couchdb@sha256:25b2668987b9f9c7b9a2ad8604347a3b625b786446f6a286e5461aeb2da54579
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `couchdb:3.5.4-nouveau` - linux; amd64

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

### `couchdb:3.5.4-nouveau` - unknown; unknown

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

### `couchdb:3.5.4-nouveau` - linux; arm64 variant v8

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

### `couchdb:3.5.4-nouveau` - unknown; unknown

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

## `couchdb:latest`

```console
$ docker pull couchdb@sha256:3853c2c7b3f0927d8e436cf0c660d46f9abdc993ef7a3a775f755f2a27d418bf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `couchdb:latest` - linux; amd64

```console
$ docker pull couchdb@sha256:9200e623878bf4036fdf449355e83bd274a27d28384448cb0d52be7028be7e44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.8 MB (114812500 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7712d6e4e8133784279e012ec50284c8a6b879942bb4a195e2a9057e09264af`
-	Entrypoint: `["tini","--","\/docker-entrypoint.sh"]`
-	Default Command: `["\/opt\/couchdb\/bin\/couchdb"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 16 Dec 2026 01:15:35 GMT
ENV GPG_COUCH_KEY=390EF70BB1EA12B2773962950EE62FB37A00258D
# Wed, 16 Dec 2026 01:15:35 GMT
ENV COUCHDB_VERSION=3.5.4.2
# Wed, 16 Dec 2026 01:15:35 GMT
RUN set -eux;     groupadd -g 5984 -r couchdb;     useradd -u 5984 -d /opt/couchdb -g couchdb couchdb;         apt-get update;     apt-get install -y --no-install-recommends ca-certificates curl gnupg tini;     tini --version;         export GNUPGHOME="$(mktemp -d)";     curl -fsSL -o "$GNUPGHOME/keys.asc" https://couchdb.apache.org/repo/keys.asc;     gpg --batch --import "$GNUPGHOME/keys.asc";     gpg --batch --export "$GPG_COUCH_KEY" > /usr/share/keyrings/couchdb-archive-keyring.gpg;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     apt-get purge -y --auto-remove gnupg;         . /etc/os-release;     {         echo 'Types: deb';         echo 'URIs: https://apache.jfrog.io/artifactory/couchdb-deb/';         echo "Suites: $VERSION_CODENAME";         echo 'Components: main';         echo 'Signed-By: /usr/share/keyrings/couchdb-archive-keyring.gpg';     } > /etc/apt/sources.list.d/couchdb.sources;     apt-get update;     echo "couchdb couchdb/mode select none" | debconf-set-selections;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         couchdb="$COUCHDB_VERSION~$VERSION_CODENAME";     apt-get dist-clean;         rm -rf /opt/couchdb/nouveau /opt/couchdb/etc/nouveau.yaml;     rmdir /var/lib/couchdb /var/log/couchdb;     rm /opt/couchdb/data /opt/couchdb/var/log;     mkdir -p /opt/couchdb/data /opt/couchdb/var/log;     chown couchdb:couchdb /opt/couchdb/data /opt/couchdb/var/log;     chmod 777 /opt/couchdb/data /opt/couchdb/var/log;     rm /opt/couchdb/etc/default.d/10-filelog.ini;     find /opt/couchdb         \( -path /opt/couchdb/bin -o -path '/opt/couchdb/erts-*' -o -path /opt/couchdb/lib             -o -path /opt/couchdb/releases -o -path /opt/couchdb/share \) -prune         -o \! \( -user couchdb -group couchdb \) -exec chown -f couchdb:couchdb '{}' +;     find /opt/couchdb/etc -type d ! -perm 0755 -exec chmod -f 0755 '{}' +;     find /opt/couchdb/etc -type f ! -perm 0644 -exec chmod -f 0644 '{}' +;     chmod -f 0777 /opt/couchdb/etc/local.d;     ln -s usr/local/bin/docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 01:15:35 GMT
COPY --chown=couchdb:couchdb 10-docker-default.ini /opt/couchdb/etc/default.d/ # buildkit
# Wed, 16 Dec 2026 01:15:35 GMT
COPY --chown=couchdb:couchdb vm.args /opt/couchdb/etc/ # buildkit
# Wed, 16 Dec 2026 01:15:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:15:35 GMT
ENTRYPOINT ["tini" "--" "/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:15:35 GMT
VOLUME [/opt/couchdb/data]
# Wed, 16 Dec 2026 01:15:35 GMT
EXPOSE map[4369/tcp:{} 5984/tcp:{} 9100/tcp:{}]
# Wed, 16 Dec 2026 01:15:35 GMT
CMD ["/opt/couchdb/bin/couchdb"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbd39e52efbe378398b937abdf747183b106fe8f4e3375994f759d0f887b80f6`  
		Last Modified: Wed, 16 Dec 2026 01:15:53 GMT  
		Size: 85.0 MB (84966554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8b77172b559405bfed6284ad6c58e08d0a3b54515729009d8abfab01d1ea948`  
		Last Modified: Wed, 16 Dec 2026 01:15:51 GMT  
		Size: 376.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:572c1885982f6131171aed5821d51d4bbd8c4b81fd764c22b7ff982ad21f984d`  
		Last Modified: Wed, 16 Dec 2026 01:15:51 GMT  
		Size: 1.2 KB (1245 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25d58b407bcfeb46dabf3d45917e29b9f4399e3cee04370249b2b58adb4ec0ad`  
		Last Modified: Wed, 16 Dec 2026 01:15:51 GMT  
		Size: 2.1 KB (2143 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `couchdb:latest` - unknown; unknown

```console
$ docker pull couchdb@sha256:664c5007bbe13acde8d0a9b6150571724786dba510198ec4af6c077c680b994c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3593528 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4d5f4f3244473fcd3ba1422e417cc42e0d3248a160f304834da98f472a923863`

```dockerfile
```

-	Layers:
	-	`sha256:99e38b9319ff9776edc41624ef0f0fe89dd0b16ba80417010bdb55ae0a08f18c`  
		Last Modified: Wed, 16 Dec 2026 01:15:51 GMT  
		Size: 3.6 MB (3572688 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4d1acc609f5725178cf48bf2cc8d0d713cb0d0d8bb3cea1b624808d3f92d5f04`  
		Last Modified: Wed, 16 Dec 2026 01:15:51 GMT  
		Size: 20.8 KB (20840 bytes)  
		MIME: application/vnd.in-toto+json

### `couchdb:latest` - linux; arm64 variant v8

```console
$ docker pull couchdb@sha256:f1c5edeaf15dc3333e5793e296ae7371aeed5975e818a53077efc364426bfcea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **111.8 MB (111793773 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7484860db9cfd74186ee02df157b29da1a5a809ffb10fd03ea74f570d1cbcfe7`
-	Entrypoint: `["tini","--","\/docker-entrypoint.sh"]`
-	Default Command: `["\/opt\/couchdb\/bin\/couchdb"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:37 GMT
ENV GPG_COUCH_KEY=390EF70BB1EA12B2773962950EE62FB37A00258D
# Sat, 19 Dec 2026 02:45:37 GMT
ENV COUCHDB_VERSION=3.5.4.2
# Sat, 19 Dec 2026 02:45:37 GMT
RUN set -eux;     groupadd -g 5984 -r couchdb;     useradd -u 5984 -d /opt/couchdb -g couchdb couchdb;         apt-get update;     apt-get install -y --no-install-recommends ca-certificates curl gnupg tini;     tini --version;         export GNUPGHOME="$(mktemp -d)";     curl -fsSL -o "$GNUPGHOME/keys.asc" https://couchdb.apache.org/repo/keys.asc;     gpg --batch --import "$GNUPGHOME/keys.asc";     gpg --batch --export "$GPG_COUCH_KEY" > /usr/share/keyrings/couchdb-archive-keyring.gpg;     gpgconf --kill all;     rm -rf "$GNUPGHOME";     apt-get purge -y --auto-remove gnupg;         . /etc/os-release;     {         echo 'Types: deb';         echo 'URIs: https://apache.jfrog.io/artifactory/couchdb-deb/';         echo "Suites: $VERSION_CODENAME";         echo 'Components: main';         echo 'Signed-By: /usr/share/keyrings/couchdb-archive-keyring.gpg';     } > /etc/apt/sources.list.d/couchdb.sources;     apt-get update;     echo "couchdb couchdb/mode select none" | debconf-set-selections;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         couchdb="$COUCHDB_VERSION~$VERSION_CODENAME";     apt-get dist-clean;         rm -rf /opt/couchdb/nouveau /opt/couchdb/etc/nouveau.yaml;     rmdir /var/lib/couchdb /var/log/couchdb;     rm /opt/couchdb/data /opt/couchdb/var/log;     mkdir -p /opt/couchdb/data /opt/couchdb/var/log;     chown couchdb:couchdb /opt/couchdb/data /opt/couchdb/var/log;     chmod 777 /opt/couchdb/data /opt/couchdb/var/log;     rm /opt/couchdb/etc/default.d/10-filelog.ini;     find /opt/couchdb         \( -path /opt/couchdb/bin -o -path '/opt/couchdb/erts-*' -o -path /opt/couchdb/lib             -o -path /opt/couchdb/releases -o -path /opt/couchdb/share \) -prune         -o \! \( -user couchdb -group couchdb \) -exec chown -f couchdb:couchdb '{}' +;     find /opt/couchdb/etc -type d ! -perm 0755 -exec chmod -f 0755 '{}' +;     find /opt/couchdb/etc -type f ! -perm 0644 -exec chmod -f 0644 '{}' +;     chmod -f 0777 /opt/couchdb/etc/local.d;     ln -s usr/local/bin/docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:45:37 GMT
COPY --chown=couchdb:couchdb 10-docker-default.ini /opt/couchdb/etc/default.d/ # buildkit
# Sat, 19 Dec 2026 02:45:37 GMT
COPY --chown=couchdb:couchdb vm.args /opt/couchdb/etc/ # buildkit
# Sat, 19 Dec 2026 02:45:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:45:37 GMT
ENTRYPOINT ["tini" "--" "/docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:45:37 GMT
VOLUME [/opt/couchdb/data]
# Sat, 19 Dec 2026 02:45:37 GMT
EXPOSE map[4369/tcp:{} 5984/tcp:{} 9100/tcp:{}]
# Sat, 19 Dec 2026 02:45:37 GMT
CMD ["/opt/couchdb/bin/couchdb"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0117aecaa7595c6867a99a8b07025ed72b08e839f39afc6df12fe6b81c024713`  
		Last Modified: Sat, 19 Dec 2026 02:45:54 GMT  
		Size: 81.5 MB (81505721 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8ab12d74eadc4d298bb2832df73a71e8ea45f56c4fa015a044ca4e74ee6c44f`  
		Last Modified: Sat, 19 Dec 2026 02:45:52 GMT  
		Size: 377.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4170016e38524dee9622b0b4218fa6dfadaf1b175b852fa62dc454950a0c122`  
		Last Modified: Sat, 19 Dec 2026 02:45:52 GMT  
		Size: 1.2 KB (1246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15b546de2b8c1f6b015f166252816369d9ae8cccd7ed7379433535ed949ac1ff`  
		Last Modified: Sat, 19 Dec 2026 02:45:52 GMT  
		Size: 2.1 KB (2138 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `couchdb:latest` - unknown; unknown

```console
$ docker pull couchdb@sha256:b7a6f28faad584536798e6924bbe5bd2c6528cddfdd78f6c96ad40694e4c4145
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3594057 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d1a9598d18b2542d1d3eb8b69232b642b5d8e40310a0470536fc5f2832e0601`

```dockerfile
```

-	Layers:
	-	`sha256:9c7e5a5e1004041e15cfd98fe9a5a14758426dcb0c7f39f2d885373b00a2b6e0`  
		Last Modified: Sat, 19 Dec 2026 02:45:52 GMT  
		Size: 3.6 MB (3573113 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ceab5d4c11d1cfdaa5ced33e8aaefd1a83909cf849d9b05a2afbf250b4cc31be`  
		Last Modified: Sat, 19 Dec 2026 02:45:51 GMT  
		Size: 20.9 KB (20944 bytes)  
		MIME: application/vnd.in-toto+json
