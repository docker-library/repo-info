## `neo4j:2026-community-trixie`

```console
$ docker pull neo4j@sha256:66fb40a84444061b58bcd289bdcf5d89cf8bdfe2e2003e52d91f44a77b128918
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
$ docker pull neo4j@sha256:01b09d2fdd678d40f14dc60541c9438de9fde6b2e013f4b81ef79c9eded3ca93
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **389.6 MB (389551408 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5227b1e4cfbfdca2727c84704b3926661eea279c837646fbb7ab18010b7b844`
-	Entrypoint: `["tini","-g","--","\/startup\/docker-entrypoint.sh"]`
-	Default Command: `["neo4j"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:46:31 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 02:46:31 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 02:46:31 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin NEO4J_SHA256=ad9ba8daaa74258e7d7d41e0dc82e388e90f802829ee1c7121bff370914188fb NEO4J_TARBALL=neo4j-community-2026.11.0-unix.tar.gz NEO4J_EDITION=community NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Sat, 19 Dec 2026 02:46:31 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-community-2026.11.0-unix.tar.gz
# Sat, 19 Dec 2026 02:46:31 GMT
COPY ./local-package/* /startup/ # buildkit
# Sat, 19 Dec 2026 02:46:55 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-community-2026.11.0-unix.tar.gz
RUN apt-get update     && apt-get install --no-install-recommends -o Acquire::Retries=10 -y       curl ca-certificates gcc libc-dev git jq make procps tini wget     && groupadd --gid 7474 --system neo4j     && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j     && curl --fail --silent --show-error --location --remote-name ${NEO4J_URI}     && echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet     && tar --extract --file ${NEO4J_TARBALL} --directory /var/lib     && mv /var/lib/neo4j-* "${NEO4J_HOME}"     && rm ${NEO4J_TARBALL}     && sed -i 's/Package Type:.*/Package Type: docker trixie/' $NEO4J_HOME/packaging_info     && mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report     && mv "${NEO4J_HOME}"/data /data     && mv "${NEO4J_HOME}"/logs /logs     && chown -R neo4j:neo4j /data     && chmod -R 777 /data     && chown -R neo4j:neo4j /logs     && chmod -R 777 /logs     && chown -R neo4j:neo4j "${NEO4J_HOME}"     && chmod -R 777 "${NEO4J_HOME}"     && chmod -R 755 "${NEO4J_HOME}/bin"     && ln -s /data "${NEO4J_HOME}"/data     && ln -s /logs "${NEO4J_HOME}"/logs     && git clone https://github.com/ncopa/su-exec.git     && cd su-exec     && git checkout 4c3bb42b093f14da70d8ab924b487ccfbb1397af     && echo d6c40440609a23483f12eb6295b5191e94baf08298a856bab6e15b10c3b82891 su-exec.c | sha256sum -c     && echo 2a87af245eb125aca9305a0b1025525ac80825590800f047419dc57bba36b334 Makefile | sha256sum -c     && make     && mv /su-exec/su-exec /usr/bin/su-exec     && apt-get -y purge --auto-remove curl gcc git make libc-dev     && rm -rf /var/lib/apt/lists/* /su-exec # buildkit
# Sat, 19 Dec 2026 02:46:55 GMT
ENV PATH=/var/lib/neo4j/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:46:55 GMT
WORKDIR /var/lib/neo4j
# Sat, 19 Dec 2026 02:46:55 GMT
VOLUME [/data /logs]
# Sat, 19 Dec 2026 02:46:55 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Sat, 19 Dec 2026 02:46:55 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:46:55 GMT
CMD ["neo4j"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce36d22fdd12c34ba1e35159b8c95e78f90c287084ffc9d881a84e860cfdda15`  
		Last Modified: Sat, 19 Dec 2026 02:47:47 GMT  
		Size: 91.6 MB (91553949 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f1c3ed211efd313e3cbbf4fad0f9f9886a03a66e5bfc06c548597b8894b0a98`  
		Last Modified: Sat, 19 Dec 2026 02:47:43 GMT  
		Size: 10.0 KB (10040 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b39259498220041f1f55c16fe6cb775634b372588a69e341f69c11c737f0cf9c`  
		Last Modified: Sat, 19 Dec 2026 02:47:50 GMT  
		Size: 267.7 MB (267703096 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:2026-community-trixie` - unknown; unknown

```console
$ docker pull neo4j@sha256:7adebb4046a37da16d236cf9a36fe4f7e15531e7c47bb32d2aaad284a97a286e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.6 MB (4611503 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bff0a6d98459256aab6630949265713a263a84ede453ff13c5171b21cb2ad070`

```dockerfile
```

-	Layers:
	-	`sha256:0c9ff57d9f6e52d0b597421dac0b21c65d1437913c338d3e1b72af9a4c8436f1`  
		Last Modified: Sat, 19 Dec 2026 02:47:44 GMT  
		Size: 4.6 MB (4588720 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1bf00ee8da4ee6798291435a4167d83ac0e4cbeaaeb8bcee745919a46bc11d4b`  
		Last Modified: Sat, 19 Dec 2026 02:47:43 GMT  
		Size: 22.8 KB (22783 bytes)  
		MIME: application/vnd.in-toto+json
