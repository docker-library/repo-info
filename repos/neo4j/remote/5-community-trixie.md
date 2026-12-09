## `neo4j:5-community-trixie`

```console
$ docker pull neo4j@sha256:11840c0d05d796e092205eea604aec64d447e3f259fb7bde105d0adc14c8dd4f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neo4j:5-community-trixie` - linux; amd64

```console
$ docker pull neo4j@sha256:56fba9f0bce661a21895118238da30663035baf521dbf38e79bd0b7c48981952
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **348.1 MB (348064321 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4b799d27dbba303afa8b59ad2b092332d8138392600689d0abeabd1e1fc5e50c`
-	Entrypoint: `["tini","-g","--","\/startup\/docker-entrypoint.sh"]`
-	Default Command: `["neo4j"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 08 Dec 2026 20:58:13 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 08 Dec 2026 20:58:13 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Tue, 08 Dec 2026 20:58:13 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin NEO4J_SHA256=974b2233bcfe9e7527dbe9aa2e4e5bb648f84156af55d8e986b946dcbb07822b NEO4J_TARBALL=neo4j-community-5.26.35-unix.tar.gz NEO4J_EDITION=community NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Tue, 08 Dec 2026 20:58:13 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-community-5.26.35-unix.tar.gz
# Tue, 08 Dec 2026 20:58:13 GMT
COPY ./local-package/* /startup/ # buildkit
# Tue, 08 Dec 2026 20:58:38 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-community-5.26.35-unix.tar.gz
RUN apt-get update     && apt-get install --no-install-recommends -o Acquire::Retries=10 -y       curl ca-certificates gcc libc-dev git jq make procps tini wget     && groupadd --gid 7474 --system neo4j     && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j     && curl --fail --silent --show-error --location --remote-name ${NEO4J_URI}     && echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet     && tar --extract --file ${NEO4J_TARBALL} --directory /var/lib     && mv /var/lib/neo4j-* "${NEO4J_HOME}"     && rm ${NEO4J_TARBALL}     && sed -i 's/Package Type:.*/Package Type: docker trixie/' $NEO4J_HOME/packaging_info     && mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report     && mv "${NEO4J_HOME}"/data /data     && mv "${NEO4J_HOME}"/logs /logs     && chown -R neo4j:neo4j /data     && chmod -R 777 /data     && chown -R neo4j:neo4j /logs     && chmod -R 777 /logs     && chown -R neo4j:neo4j "${NEO4J_HOME}"     && chmod -R 777 "${NEO4J_HOME}"     && chmod -R 755 "${NEO4J_HOME}/bin"     && ln -s /data "${NEO4J_HOME}"/data     && ln -s /logs "${NEO4J_HOME}"/logs     && git clone https://github.com/ncopa/su-exec.git     && cd su-exec     && git checkout 4c3bb42b093f14da70d8ab924b487ccfbb1397af     && echo d6c40440609a23483f12eb6295b5191e94baf08298a856bab6e15b10c3b82891 su-exec.c | sha256sum -c     && echo 2a87af245eb125aca9305a0b1025525ac80825590800f047419dc57bba36b334 Makefile | sha256sum -c     && make     && mv /su-exec/su-exec /usr/bin/su-exec     && apt-get -y purge --auto-remove curl gcc git make libc-dev     && rm -rf /var/lib/apt/lists/* /su-exec # buildkit
# Tue, 08 Dec 2026 20:58:38 GMT
ENV PATH=/var/lib/neo4j/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 20:58:38 GMT
WORKDIR /var/lib/neo4j
# Tue, 08 Dec 2026 20:58:38 GMT
VOLUME [/data /logs]
# Tue, 08 Dec 2026 20:58:38 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Tue, 08 Dec 2026 20:58:38 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:58:38 GMT
CMD ["neo4j"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92ce80fcb32778b59f8b6abf4e504e7d9feb93b2c4127f93c4dc60df5ccf42c6`  
		Last Modified: Tue, 08 Dec 2026 20:59:02 GMT  
		Size: 158.4 MB (158440951 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:847cf48fdee38ec47ee9185a22b234da7519c6bfdff882fb001b51575076ac96`  
		Last Modified: Tue, 08 Dec 2026 20:58:56 GMT  
		Size: 10.1 KB (10077 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6a2913c682bfc50761ad8a2647f8f64af1819c33f3cf31d61e5ad707959d2e5`  
		Last Modified: Tue, 08 Dec 2026 20:59:02 GMT  
		Size: 159.8 MB (159771079 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:5-community-trixie` - unknown; unknown

```console
$ docker pull neo4j@sha256:edc5ed848c1f72178e2d874e938f45c13b5e84a70a9d8be3360ad18928c25992
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4318551 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:becc3dc3269040a82f80f0c2ff87c05c57cd4961c5930f8a4d7097327fc4665e`

```dockerfile
```

-	Layers:
	-	`sha256:e38f82f500f34f03af4fb6b93c16b55e2327df4b0876e3f6711f4fe299e2d278`  
		Last Modified: Tue, 08 Dec 2026 20:58:56 GMT  
		Size: 4.3 MB (4297329 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:88a44875c1ed8f4848e296b6785e9eb0ed0e503d97a9283ef44ba097d61299d0`  
		Last Modified: Tue, 08 Dec 2026 20:58:56 GMT  
		Size: 21.2 KB (21222 bytes)  
		MIME: application/vnd.in-toto+json

### `neo4j:5-community-trixie` - linux; arm64 variant v8

```console
$ docker pull neo4j@sha256:3fbcb5cb5ef9fd1968df4a261fc5c604da91b58ba13bf21ddc32ae1c5d028ea8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.2 MB (346159307 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22853acde824402f1f8ddf8618d813f9e8a5918ae1cd9b494d4d530228f6389a`
-	Entrypoint: `["tini","-g","--","\/startup\/docker-entrypoint.sh"]`
-	Default Command: `["neo4j"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 08 Dec 2026 20:58:04 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 08 Dec 2026 20:58:04 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Tue, 08 Dec 2026 20:58:04 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin NEO4J_SHA256=974b2233bcfe9e7527dbe9aa2e4e5bb648f84156af55d8e986b946dcbb07822b NEO4J_TARBALL=neo4j-community-5.26.35-unix.tar.gz NEO4J_EDITION=community NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Tue, 08 Dec 2026 20:58:04 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-community-5.26.35-unix.tar.gz
# Tue, 08 Dec 2026 20:58:04 GMT
COPY ./local-package/* /startup/ # buildkit
# Tue, 08 Dec 2026 20:58:30 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-community-5.26.35-unix.tar.gz
RUN apt-get update     && apt-get install --no-install-recommends -o Acquire::Retries=10 -y       curl ca-certificates gcc libc-dev git jq make procps tini wget     && groupadd --gid 7474 --system neo4j     && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j     && curl --fail --silent --show-error --location --remote-name ${NEO4J_URI}     && echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet     && tar --extract --file ${NEO4J_TARBALL} --directory /var/lib     && mv /var/lib/neo4j-* "${NEO4J_HOME}"     && rm ${NEO4J_TARBALL}     && sed -i 's/Package Type:.*/Package Type: docker trixie/' $NEO4J_HOME/packaging_info     && mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report     && mv "${NEO4J_HOME}"/data /data     && mv "${NEO4J_HOME}"/logs /logs     && chown -R neo4j:neo4j /data     && chmod -R 777 /data     && chown -R neo4j:neo4j /logs     && chmod -R 777 /logs     && chown -R neo4j:neo4j "${NEO4J_HOME}"     && chmod -R 777 "${NEO4J_HOME}"     && chmod -R 755 "${NEO4J_HOME}/bin"     && ln -s /data "${NEO4J_HOME}"/data     && ln -s /logs "${NEO4J_HOME}"/logs     && git clone https://github.com/ncopa/su-exec.git     && cd su-exec     && git checkout 4c3bb42b093f14da70d8ab924b487ccfbb1397af     && echo d6c40440609a23483f12eb6295b5191e94baf08298a856bab6e15b10c3b82891 su-exec.c | sha256sum -c     && echo 2a87af245eb125aca9305a0b1025525ac80825590800f047419dc57bba36b334 Makefile | sha256sum -c     && make     && mv /su-exec/su-exec /usr/bin/su-exec     && apt-get -y purge --auto-remove curl gcc git make libc-dev     && rm -rf /var/lib/apt/lists/* /su-exec # buildkit
# Tue, 08 Dec 2026 20:58:30 GMT
ENV PATH=/var/lib/neo4j/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 20:58:30 GMT
WORKDIR /var/lib/neo4j
# Tue, 08 Dec 2026 20:58:30 GMT
VOLUME [/data /logs]
# Tue, 08 Dec 2026 20:58:30 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Tue, 08 Dec 2026 20:58:30 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:58:30 GMT
CMD ["neo4j"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ea56ff05b7ad8f8907600c6563325d76d416a843cb6be2205e4018e75165cf5`  
		Last Modified: Tue, 08 Dec 2026 20:58:54 GMT  
		Size: 156.7 MB (156720639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:690085912db22d33e5014b676a4f88a304cf8d2aeced6046b12062c90f477235`  
		Last Modified: Tue, 08 Dec 2026 20:58:48 GMT  
		Size: 10.1 KB (10076 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8fee5a425c4d8a4c44f2937b22f0a6b70ff1cb9773293c893889216df1f2f19`  
		Last Modified: Tue, 08 Dec 2026 20:58:54 GMT  
		Size: 159.2 MB (159230526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:5-community-trixie` - unknown; unknown

```console
$ docker pull neo4j@sha256:a3aa8cc46370c8969ec7aaa41eb3110fced5c4bceaf567473b9f91e0519a17ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4313297 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:941b012499715394b83955e4a18fc0c2f624cabf6b521fc8583fba28db2a58c7`

```dockerfile
```

-	Layers:
	-	`sha256:24bb378522e39a6773a2972eb86b276060ec09bc52130dcf1f54e57c1fb6b05f`  
		Last Modified: Tue, 08 Dec 2026 20:58:49 GMT  
		Size: 4.3 MB (4291848 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:296846030357d8be13f149c805f0c0a009e5e6afc8e983fd158f60866e38236b`  
		Last Modified: Tue, 08 Dec 2026 20:58:48 GMT  
		Size: 21.4 KB (21449 bytes)  
		MIME: application/vnd.in-toto+json
