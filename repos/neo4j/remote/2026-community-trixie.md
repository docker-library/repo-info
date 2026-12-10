## `neo4j:2026-community-trixie`

```console
$ docker pull neo4j@sha256:c105b85158dc45022ad53f976d59feb00502d128292f1b75fe61aaa13b4847a2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neo4j:2026-community-trixie` - linux; amd64

```console
$ docker pull neo4j@sha256:1d3f7f7ac5e7786b674675fbc2868fab48c0468aa6a09c7f2948c99ea9c36699
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **400.0 MB (399995878 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8283f0bae0e4937dce49188836d8f5db6d05c5b910e56efed33c977b90e719c3`
-	Entrypoint: `["tini","-g","--","\/startup\/docker-entrypoint.sh"]`
-	Default Command: `["neo4j"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Thu, 10 Dec 2026 19:13:10 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Thu, 10 Dec 2026 19:13:10 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Thu, 10 Dec 2026 19:13:10 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin NEO4J_SHA256=ad9ba8daaa74258e7d7d41e0dc82e388e90f802829ee1c7121bff370914188fb NEO4J_TARBALL=neo4j-community-2026.11.0-unix.tar.gz NEO4J_EDITION=community NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Thu, 10 Dec 2026 19:13:10 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-community-2026.11.0-unix.tar.gz
# Thu, 10 Dec 2026 19:13:10 GMT
COPY ./local-package/* /startup/ # buildkit
# Thu, 10 Dec 2026 19:13:40 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-community-2026.11.0-unix.tar.gz
RUN apt-get update     && apt-get install --no-install-recommends -o Acquire::Retries=10 -y       curl ca-certificates gcc libc-dev git jq make procps tini wget     && groupadd --gid 7474 --system neo4j     && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j     && curl --fail --silent --show-error --location --remote-name ${NEO4J_URI}     && echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet     && tar --extract --file ${NEO4J_TARBALL} --directory /var/lib     && mv /var/lib/neo4j-* "${NEO4J_HOME}"     && rm ${NEO4J_TARBALL}     && sed -i 's/Package Type:.*/Package Type: docker trixie/' $NEO4J_HOME/packaging_info     && mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report     && mv "${NEO4J_HOME}"/data /data     && mv "${NEO4J_HOME}"/logs /logs     && chown -R neo4j:neo4j /data     && chmod -R 777 /data     && chown -R neo4j:neo4j /logs     && chmod -R 777 /logs     && chown -R neo4j:neo4j "${NEO4J_HOME}"     && chmod -R 777 "${NEO4J_HOME}"     && chmod -R 755 "${NEO4J_HOME}/bin"     && ln -s /data "${NEO4J_HOME}"/data     && ln -s /logs "${NEO4J_HOME}"/logs     && git clone https://github.com/ncopa/su-exec.git     && cd su-exec     && git checkout 4c3bb42b093f14da70d8ab924b487ccfbb1397af     && echo d6c40440609a23483f12eb6295b5191e94baf08298a856bab6e15b10c3b82891 su-exec.c | sha256sum -c     && echo 2a87af245eb125aca9305a0b1025525ac80825590800f047419dc57bba36b334 Makefile | sha256sum -c     && make     && mv /su-exec/su-exec /usr/bin/su-exec     && apt-get -y purge --auto-remove curl gcc git make libc-dev     && rm -rf /var/lib/apt/lists/* /su-exec # buildkit
# Thu, 10 Dec 2026 19:13:40 GMT
ENV PATH=/var/lib/neo4j/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 19:13:40 GMT
WORKDIR /var/lib/neo4j
# Thu, 10 Dec 2026 19:13:40 GMT
VOLUME [/data /logs]
# Thu, 10 Dec 2026 19:13:40 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Thu, 10 Dec 2026 19:13:40 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:13:40 GMT
CMD ["neo4j"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:869ea243cc97e50895215bdb0028ecb0745c5dc35c9724353f3f61929ae7b250`  
		Last Modified: Thu, 10 Dec 2026 19:14:07 GMT  
		Size: 92.6 MB (92613957 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:303102668fbe5fbf4f793e235534996995044ef067dc038a4a74e10d9a8f75de`  
		Last Modified: Thu, 10 Dec 2026 19:14:03 GMT  
		Size: 10.0 KB (10041 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:013c290c611119a37b24254a10d2df06d82f1476cf01f3fc93725bbd68b5aced`  
		Last Modified: Thu, 10 Dec 2026 19:14:10 GMT  
		Size: 277.5 MB (277529666 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:2026-community-trixie` - unknown; unknown

```console
$ docker pull neo4j@sha256:8340d22d9668ae8c5c8219c214d445f48559028d9a135129b67b51037cc77eea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4416437 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2658854eb6035f29ecd06a31e349ca6b4b267e9835ddae4f8aef1dd0a183d973`

```dockerfile
```

-	Layers:
	-	`sha256:1a18312194aff3d76337935017ea6ac9ed25f8e3de08116b8bd5e7925ab06329`  
		Last Modified: Thu, 10 Dec 2026 19:14:03 GMT  
		Size: 4.4 MB (4393928 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:428cb355c89f9839e3653c33bd47590bf237e038036cf7377f0a09581b472239`  
		Last Modified: Thu, 10 Dec 2026 19:14:03 GMT  
		Size: 22.5 KB (22509 bytes)  
		MIME: application/vnd.in-toto+json

### `neo4j:2026-community-trixie` - linux; arm64 variant v8

```console
$ docker pull neo4j@sha256:11123feb5fe4e7250d9214cfdbafab2c27d1deca8ce45fd3d7236702d7c1900e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **398.8 MB (398753130 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3b0c6e4e1e9cd03f6389a828e16c0ef7a8a1f0c27525d3a6d81aead19908c7db`
-	Entrypoint: `["tini","-g","--","\/startup\/docker-entrypoint.sh"]`
-	Default Command: `["neo4j"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Thu, 10 Dec 2026 20:17:19 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Thu, 10 Dec 2026 20:17:19 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Thu, 10 Dec 2026 20:17:19 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin NEO4J_SHA256=ad9ba8daaa74258e7d7d41e0dc82e388e90f802829ee1c7121bff370914188fb NEO4J_TARBALL=neo4j-community-2026.11.0-unix.tar.gz NEO4J_EDITION=community NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Thu, 10 Dec 2026 20:17:19 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-community-2026.11.0-unix.tar.gz
# Thu, 10 Dec 2026 20:17:19 GMT
COPY ./local-package/* /startup/ # buildkit
# Thu, 10 Dec 2026 20:17:49 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-community-2026.11.0-unix.tar.gz
RUN apt-get update     && apt-get install --no-install-recommends -o Acquire::Retries=10 -y       curl ca-certificates gcc libc-dev git jq make procps tini wget     && groupadd --gid 7474 --system neo4j     && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j     && curl --fail --silent --show-error --location --remote-name ${NEO4J_URI}     && echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet     && tar --extract --file ${NEO4J_TARBALL} --directory /var/lib     && mv /var/lib/neo4j-* "${NEO4J_HOME}"     && rm ${NEO4J_TARBALL}     && sed -i 's/Package Type:.*/Package Type: docker trixie/' $NEO4J_HOME/packaging_info     && mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report     && mv "${NEO4J_HOME}"/data /data     && mv "${NEO4J_HOME}"/logs /logs     && chown -R neo4j:neo4j /data     && chmod -R 777 /data     && chown -R neo4j:neo4j /logs     && chmod -R 777 /logs     && chown -R neo4j:neo4j "${NEO4J_HOME}"     && chmod -R 777 "${NEO4J_HOME}"     && chmod -R 755 "${NEO4J_HOME}/bin"     && ln -s /data "${NEO4J_HOME}"/data     && ln -s /logs "${NEO4J_HOME}"/logs     && git clone https://github.com/ncopa/su-exec.git     && cd su-exec     && git checkout 4c3bb42b093f14da70d8ab924b487ccfbb1397af     && echo d6c40440609a23483f12eb6295b5191e94baf08298a856bab6e15b10c3b82891 su-exec.c | sha256sum -c     && echo 2a87af245eb125aca9305a0b1025525ac80825590800f047419dc57bba36b334 Makefile | sha256sum -c     && make     && mv /su-exec/su-exec /usr/bin/su-exec     && apt-get -y purge --auto-remove curl gcc git make libc-dev     && rm -rf /var/lib/apt/lists/* /su-exec # buildkit
# Thu, 10 Dec 2026 20:17:49 GMT
ENV PATH=/var/lib/neo4j/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 20:17:49 GMT
WORKDIR /var/lib/neo4j
# Thu, 10 Dec 2026 20:17:49 GMT
VOLUME [/data /logs]
# Thu, 10 Dec 2026 20:17:49 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Thu, 10 Dec 2026 20:17:49 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:17:49 GMT
CMD ["neo4j"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3286b63440f70d600381d483696075a1104f2e34c499586221add30872e2f247`  
		Last Modified: Thu, 10 Dec 2026 20:18:14 GMT  
		Size: 91.6 MB (91553968 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b639988a3e5d6dfebd43305812c089ea1f17dbce540ac81c76f1f9a7c7bbd7c8`  
		Last Modified: Thu, 10 Dec 2026 20:18:11 GMT  
		Size: 10.0 KB (10035 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa1e5acf3aa82cb11ec4b86821060b0a3fbd490a1c7b1485055a1b79e104d97d`  
		Last Modified: Thu, 10 Dec 2026 20:18:18 GMT  
		Size: 277.0 MB (276991061 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:2026-community-trixie` - unknown; unknown

```console
$ docker pull neo4j@sha256:dfbb61ad2a7119d7e94480e537bcd9c0fccdfca9b29cbc8692aeeb2e98c4f1dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4411275 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:25ef8846a0cf7edee7e00bd1fc2f337ee4916e4a4ad799cd947a01dd41e1ae53`

```dockerfile
```

-	Layers:
	-	`sha256:32b749b03a220a7f0a820d199956e36fa0891ff6290f9fbd6c2e1fae4a23546b`  
		Last Modified: Thu, 10 Dec 2026 20:18:11 GMT  
		Size: 4.4 MB (4388492 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:17d487b2c4198efc5d4297248f29a2c969d24c55e7f77ac89ccd59dba3c4c740`  
		Last Modified: Thu, 10 Dec 2026 20:18:11 GMT  
		Size: 22.8 KB (22783 bytes)  
		MIME: application/vnd.in-toto+json
