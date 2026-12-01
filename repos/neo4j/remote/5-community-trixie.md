## `neo4j:5-community-trixie`

```console
$ docker pull neo4j@sha256:d0bcd97786270ce01ba9707201a2926c57ea08542150cf0a4ed61d09b3a7b847
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neo4j:5-community-trixie` - linux; amd64

```console
$ docker pull neo4j@sha256:5734803a93ebabc325572d526a54478aea633f30effea4c01e637990bbcfb174
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **339.0 MB (339033893 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ed72fd1819cc821260a6824feb2bb386eb52fe55cff3fe5d6bc6a38d18834953`
-	Entrypoint: `["tini","-g","--","\/startup\/docker-entrypoint.sh"]`
-	Default Command: `["neo4j"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:00:11 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:00:11 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:00:11 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin NEO4J_SHA256=a7dff070b505b1df7508df50b13bf15fe523cf7e0d2e344618e88be61b01a9eb NEO4J_TARBALL=neo4j-community-5.26.34-unix.tar.gz NEO4J_EDITION=community NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Mon, 30 Nov 2026 20:00:11 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-community-5.26.34-unix.tar.gz
# Mon, 30 Nov 2026 20:00:11 GMT
COPY ./local-package/* /startup/ # buildkit
# Mon, 30 Nov 2026 20:00:35 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-community-5.26.34-unix.tar.gz
RUN apt-get update     && apt-get install --no-install-recommends -o Acquire::Retries=10 -y       curl ca-certificates gcc libc-dev git jq make procps tini wget     && groupadd --gid 7474 --system neo4j     && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j     && curl --fail --silent --show-error --location --remote-name ${NEO4J_URI}     && echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet     && tar --extract --file ${NEO4J_TARBALL} --directory /var/lib     && mv /var/lib/neo4j-* "${NEO4J_HOME}"     && rm ${NEO4J_TARBALL}     && sed -i 's/Package Type:.*/Package Type: docker trixie/' $NEO4J_HOME/packaging_info     && mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report     && mv "${NEO4J_HOME}"/data /data     && mv "${NEO4J_HOME}"/logs /logs     && chown -R neo4j:neo4j /data     && chmod -R 777 /data     && chown -R neo4j:neo4j /logs     && chmod -R 777 /logs     && chown -R neo4j:neo4j "${NEO4J_HOME}"     && chmod -R 777 "${NEO4J_HOME}"     && chmod -R 755 "${NEO4J_HOME}/bin"     && ln -s /data "${NEO4J_HOME}"/data     && ln -s /logs "${NEO4J_HOME}"/logs     && git clone https://github.com/ncopa/su-exec.git     && cd su-exec     && git checkout 4c3bb42b093f14da70d8ab924b487ccfbb1397af     && echo d6c40440609a23483f12eb6295b5191e94baf08298a856bab6e15b10c3b82891 su-exec.c | sha256sum -c     && echo 2a87af245eb125aca9305a0b1025525ac80825590800f047419dc57bba36b334 Makefile | sha256sum -c     && make     && mv /su-exec/su-exec /usr/bin/su-exec     && apt-get -y purge --auto-remove curl gcc git make libc-dev     && rm -rf /var/lib/apt/lists/* /su-exec # buildkit
# Mon, 30 Nov 2026 20:00:35 GMT
ENV PATH=/var/lib/neo4j/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:00:35 GMT
WORKDIR /var/lib/neo4j
# Mon, 30 Nov 2026 20:00:35 GMT
VOLUME [/data /logs]
# Mon, 30 Nov 2026 20:00:35 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Mon, 30 Nov 2026 20:00:35 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Mon, 30 Nov 2026 20:00:35 GMT
CMD ["neo4j"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df7ce0f325f7514a4acd7cb2efbf36ceae9902d0b0ba2a0a8e536826a1788b3d`  
		Last Modified: Mon, 30 Nov 2026 20:01:01 GMT  
		Size: 158.4 MB (158440948 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0423c75b8d21714bacc486ede77c115c5f5b20e7ba22bf04997d0aded39dd77b`  
		Last Modified: Mon, 30 Nov 2026 20:00:54 GMT  
		Size: 10.1 KB (10075 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b12813a414487e0957b5ff260f9c60f56f844cd4f5f28bea1377817c56c64d04`  
		Last Modified: Mon, 30 Nov 2026 20:01:01 GMT  
		Size: 150.7 MB (150740656 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:5-community-trixie` - unknown; unknown

```console
$ docker pull neo4j@sha256:c5d5f97afd05bd902f40bdf66842938190d2f0e6062f5a8e1a5554825233ea32
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4318001 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ef5dcbd907fca6480dffc38f98c183902a6bd466a2306ef8507937d97d0725df`

```dockerfile
```

-	Layers:
	-	`sha256:90af8e683f4443c4f8cb48d6f9dfc0fb9953e038ede80a177d38431117afa1bd`  
		Last Modified: Mon, 30 Nov 2026 20:00:54 GMT  
		Size: 4.3 MB (4296778 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:60c255eaaeb0ab99591719ddcf786a63a0c668f8d19eeca29cf72df59e1bb1dc`  
		Last Modified: Mon, 30 Nov 2026 20:00:54 GMT  
		Size: 21.2 KB (21223 bytes)  
		MIME: application/vnd.in-toto+json

### `neo4j:5-community-trixie` - linux; arm64 variant v8

```console
$ docker pull neo4j@sha256:8bfa3c8c3f1c1139254d24ddb80367781de3a7b104f7c048da39c45974b88d4d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **336.7 MB (336745274 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c0623209c840c272aef1295d46c232f7440e92334d05b3e3b4b73f10183c385`
-	Entrypoint: `["tini","-g","--","\/startup\/docker-entrypoint.sh"]`
-	Default Command: `["neo4j"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 19:55:49 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:55:49 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 19:55:49 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin NEO4J_SHA256=a7dff070b505b1df7508df50b13bf15fe523cf7e0d2e344618e88be61b01a9eb NEO4J_TARBALL=neo4j-community-5.26.34-unix.tar.gz NEO4J_EDITION=community NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Mon, 30 Nov 2026 19:55:49 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-community-5.26.34-unix.tar.gz
# Mon, 30 Nov 2026 19:55:49 GMT
COPY ./local-package/* /startup/ # buildkit
# Mon, 30 Nov 2026 19:56:14 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-community-5.26.34-unix.tar.gz
RUN apt-get update     && apt-get install --no-install-recommends -o Acquire::Retries=10 -y       curl ca-certificates gcc libc-dev git jq make procps tini wget     && groupadd --gid 7474 --system neo4j     && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j     && curl --fail --silent --show-error --location --remote-name ${NEO4J_URI}     && echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet     && tar --extract --file ${NEO4J_TARBALL} --directory /var/lib     && mv /var/lib/neo4j-* "${NEO4J_HOME}"     && rm ${NEO4J_TARBALL}     && sed -i 's/Package Type:.*/Package Type: docker trixie/' $NEO4J_HOME/packaging_info     && mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report     && mv "${NEO4J_HOME}"/data /data     && mv "${NEO4J_HOME}"/logs /logs     && chown -R neo4j:neo4j /data     && chmod -R 777 /data     && chown -R neo4j:neo4j /logs     && chmod -R 777 /logs     && chown -R neo4j:neo4j "${NEO4J_HOME}"     && chmod -R 777 "${NEO4J_HOME}"     && chmod -R 755 "${NEO4J_HOME}/bin"     && ln -s /data "${NEO4J_HOME}"/data     && ln -s /logs "${NEO4J_HOME}"/logs     && git clone https://github.com/ncopa/su-exec.git     && cd su-exec     && git checkout 4c3bb42b093f14da70d8ab924b487ccfbb1397af     && echo d6c40440609a23483f12eb6295b5191e94baf08298a856bab6e15b10c3b82891 su-exec.c | sha256sum -c     && echo 2a87af245eb125aca9305a0b1025525ac80825590800f047419dc57bba36b334 Makefile | sha256sum -c     && make     && mv /su-exec/su-exec /usr/bin/su-exec     && apt-get -y purge --auto-remove curl gcc git make libc-dev     && rm -rf /var/lib/apt/lists/* /su-exec # buildkit
# Mon, 30 Nov 2026 19:56:14 GMT
ENV PATH=/var/lib/neo4j/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:56:14 GMT
WORKDIR /var/lib/neo4j
# Mon, 30 Nov 2026 19:56:14 GMT
VOLUME [/data /logs]
# Mon, 30 Nov 2026 19:56:14 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Mon, 30 Nov 2026 19:56:14 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Mon, 30 Nov 2026 19:56:14 GMT
CMD ["neo4j"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdd34e3d8dec8b7424205289bc488ce74c91e2e294a346c3b53aa64ee54ef857`  
		Last Modified: Mon, 30 Nov 2026 19:56:38 GMT  
		Size: 156.7 MB (156720665 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3688a329681e6a8cb9d4699568c4c66df81bfc26b4e4ca6f80b1c3137e777b51`  
		Last Modified: Mon, 30 Nov 2026 19:56:33 GMT  
		Size: 10.1 KB (10075 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e40f5b035196a62819c11d7d1c407b4db1d09e1ca5691f8a90735e528be0a764`  
		Last Modified: Mon, 30 Nov 2026 19:56:38 GMT  
		Size: 149.8 MB (149816468 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:5-community-trixie` - unknown; unknown

```console
$ docker pull neo4j@sha256:bf4f1c964e5da27d9f745e7d26da050751afe9dff7f2b6916e94485c3a643556
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4312746 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ed9f33d454e750960fd2a59eee63b3dc2b71ff17ad1993d0f3a5a937ca49324`

```dockerfile
```

-	Layers:
	-	`sha256:2154a257cb125027fe7cc434dc8ed46439283a9b8b1fe9a1d9598c2527a1174a`  
		Last Modified: Mon, 30 Nov 2026 19:56:33 GMT  
		Size: 4.3 MB (4291297 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:358da114fef1e467832f693a90dde91db72ea9ef7493374fd793967699af8dcd`  
		Last Modified: Mon, 30 Nov 2026 19:56:33 GMT  
		Size: 21.4 KB (21449 bytes)  
		MIME: application/vnd.in-toto+json
