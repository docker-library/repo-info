## `couchdb:latest`

```console
$ docker pull couchdb@sha256:7a230ebf27b5889f263108ea3d3bb37ae3337302c4a40520ded6571690425214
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

### `couchdb:latest` - unknown; unknown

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
