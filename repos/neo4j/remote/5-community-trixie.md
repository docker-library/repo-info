## `neo4j:5-community-trixie`

```console
$ docker pull neo4j@sha256:1d8d184679210c332c1ce719bc6b4d17dbed03ee80c419d0c10296fe6ecf3fd5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neo4j:5-community-trixie` - linux; amd64

```console
$ docker pull neo4j@sha256:5b29b1fbda629b7780028eaa46475db013da469769debece8c7af72059e44fb8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **339.3 MB (339251954 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:76ce0e469ca09c3952f2caf5ff381ec6a94885ab6ffd899440dc4f2eb649df4c`
-	Entrypoint: `["tini","-g","--","\/startup\/docker-entrypoint.sh"]`
-	Default Command: `["neo4j"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:42:39 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 02:42:39 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 02:42:39 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin NEO4J_SHA256=974b2233bcfe9e7527dbe9aa2e4e5bb648f84156af55d8e986b946dcbb07822b NEO4J_TARBALL=neo4j-community-5.26.35-unix.tar.gz NEO4J_EDITION=community NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Sat, 19 Dec 2026 02:42:39 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-community-5.26.35-unix.tar.gz
# Sat, 19 Dec 2026 02:42:39 GMT
COPY ./local-package/* /startup/ # buildkit
# Sat, 19 Dec 2026 02:42:59 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-community-5.26.35-unix.tar.gz
RUN apt-get update     && apt-get install --no-install-recommends -o Acquire::Retries=10 -y       curl ca-certificates gcc libc-dev git jq make procps tini wget     && groupadd --gid 7474 --system neo4j     && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j     && curl --fail --silent --show-error --location --remote-name ${NEO4J_URI}     && echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet     && tar --extract --file ${NEO4J_TARBALL} --directory /var/lib     && mv /var/lib/neo4j-* "${NEO4J_HOME}"     && rm ${NEO4J_TARBALL}     && sed -i 's/Package Type:.*/Package Type: docker trixie/' $NEO4J_HOME/packaging_info     && mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report     && mv "${NEO4J_HOME}"/data /data     && mv "${NEO4J_HOME}"/logs /logs     && chown -R neo4j:neo4j /data     && chmod -R 777 /data     && chown -R neo4j:neo4j /logs     && chmod -R 777 /logs     && chown -R neo4j:neo4j "${NEO4J_HOME}"     && chmod -R 777 "${NEO4J_HOME}"     && chmod -R 755 "${NEO4J_HOME}/bin"     && ln -s /data "${NEO4J_HOME}"/data     && ln -s /logs "${NEO4J_HOME}"/logs     && git clone https://github.com/ncopa/su-exec.git     && cd su-exec     && git checkout 4c3bb42b093f14da70d8ab924b487ccfbb1397af     && echo d6c40440609a23483f12eb6295b5191e94baf08298a856bab6e15b10c3b82891 su-exec.c | sha256sum -c     && echo 2a87af245eb125aca9305a0b1025525ac80825590800f047419dc57bba36b334 Makefile | sha256sum -c     && make     && mv /su-exec/su-exec /usr/bin/su-exec     && apt-get -y purge --auto-remove curl gcc git make libc-dev     && rm -rf /var/lib/apt/lists/* /su-exec # buildkit
# Sat, 19 Dec 2026 02:42:59 GMT
ENV PATH=/var/lib/neo4j/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:42:59 GMT
WORKDIR /var/lib/neo4j
# Sat, 19 Dec 2026 02:42:59 GMT
VOLUME [/data /logs]
# Sat, 19 Dec 2026 02:42:59 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Sat, 19 Dec 2026 02:42:59 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:42:59 GMT
CMD ["neo4j"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c62e25d851a48a2eaff95a79119ab2a74011b441744d81a22a55d9e9f75c26a4`  
		Last Modified: Sat, 19 Dec 2026 02:43:50 GMT  
		Size: 158.4 MB (158440962 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99e553a4c4fbe3793aa7d5754a23bf789ec979b2c3dfeb40ac8ff8971888b304`  
		Last Modified: Sat, 19 Dec 2026 02:43:44 GMT  
		Size: 10.1 KB (10077 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79730114ebb0057943042869810b1716a6fad082aa13926585c317df0552d53c`  
		Last Modified: Sat, 19 Dec 2026 02:43:49 GMT  
		Size: 150.9 MB (150871068 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:5-community-trixie` - unknown; unknown

```console
$ docker pull neo4j@sha256:737550533b5c7248ca69479c5c372eabacba6b148664166371f04f4913b07a80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.5 MB (4487210 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2ce5ff99a08b71dbf9be0c2f726f01e92ddce7395973ca49cbe258b0b06339ed`

```dockerfile
```

-	Layers:
	-	`sha256:09b91392439d2b1db2b62afdf5ab950cb70919755530023de7d9dc178a8c7f23`  
		Last Modified: Sat, 19 Dec 2026 02:43:44 GMT  
		Size: 4.5 MB (4465987 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e05202b255c156ccf74f13c58735b19856ecda97969e2c8246ba5938b65bc684`  
		Last Modified: Sat, 19 Dec 2026 02:43:44 GMT  
		Size: 21.2 KB (21223 bytes)  
		MIME: application/vnd.in-toto+json

### `neo4j:5-community-trixie` - linux; arm64 variant v8

```console
$ docker pull neo4j@sha256:718d3ac1a0829a55f2f2ddb8d6cfbe5f11d9967b6da5460504c364cf2ff65d55
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **337.0 MB (336960813 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ebaa0251688316d3ff182f5143b822f7343b2573e3add6917379485766b92a66`
-	Entrypoint: `["tini","-g","--","\/startup\/docker-entrypoint.sh"]`
-	Default Command: `["neo4j"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:46:42 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 02:46:42 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 02:46:42 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin NEO4J_SHA256=974b2233bcfe9e7527dbe9aa2e4e5bb648f84156af55d8e986b946dcbb07822b NEO4J_TARBALL=neo4j-community-5.26.35-unix.tar.gz NEO4J_EDITION=community NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Sat, 19 Dec 2026 02:46:42 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-community-5.26.35-unix.tar.gz
# Sat, 19 Dec 2026 02:46:42 GMT
COPY ./local-package/* /startup/ # buildkit
# Sat, 19 Dec 2026 02:47:04 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-community-5.26.35-unix.tar.gz
RUN apt-get update     && apt-get install --no-install-recommends -o Acquire::Retries=10 -y       curl ca-certificates gcc libc-dev git jq make procps tini wget     && groupadd --gid 7474 --system neo4j     && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j     && curl --fail --silent --show-error --location --remote-name ${NEO4J_URI}     && echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet     && tar --extract --file ${NEO4J_TARBALL} --directory /var/lib     && mv /var/lib/neo4j-* "${NEO4J_HOME}"     && rm ${NEO4J_TARBALL}     && sed -i 's/Package Type:.*/Package Type: docker trixie/' $NEO4J_HOME/packaging_info     && mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report     && mv "${NEO4J_HOME}"/data /data     && mv "${NEO4J_HOME}"/logs /logs     && chown -R neo4j:neo4j /data     && chmod -R 777 /data     && chown -R neo4j:neo4j /logs     && chmod -R 777 /logs     && chown -R neo4j:neo4j "${NEO4J_HOME}"     && chmod -R 777 "${NEO4J_HOME}"     && chmod -R 755 "${NEO4J_HOME}/bin"     && ln -s /data "${NEO4J_HOME}"/data     && ln -s /logs "${NEO4J_HOME}"/logs     && git clone https://github.com/ncopa/su-exec.git     && cd su-exec     && git checkout 4c3bb42b093f14da70d8ab924b487ccfbb1397af     && echo d6c40440609a23483f12eb6295b5191e94baf08298a856bab6e15b10c3b82891 su-exec.c | sha256sum -c     && echo 2a87af245eb125aca9305a0b1025525ac80825590800f047419dc57bba36b334 Makefile | sha256sum -c     && make     && mv /su-exec/su-exec /usr/bin/su-exec     && apt-get -y purge --auto-remove curl gcc git make libc-dev     && rm -rf /var/lib/apt/lists/* /su-exec # buildkit
# Sat, 19 Dec 2026 02:47:04 GMT
ENV PATH=/var/lib/neo4j/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:47:04 GMT
WORKDIR /var/lib/neo4j
# Sat, 19 Dec 2026 02:47:04 GMT
VOLUME [/data /logs]
# Sat, 19 Dec 2026 02:47:04 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Sat, 19 Dec 2026 02:47:04 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:47:04 GMT
CMD ["neo4j"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37ea7aef79f60401ed8d0051de1dffc7595371d54bec45e671fc8b1411bbc7d7`  
		Last Modified: Sat, 19 Dec 2026 02:48:00 GMT  
		Size: 156.7 MB (156720639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e918f91a8465d1d669f6af827b142a0305c5d51dd6ba500dafa703c539c586a`  
		Last Modified: Sat, 19 Dec 2026 02:47:54 GMT  
		Size: 10.1 KB (10073 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51c97f618b81ac899b49e58cac7028759d2c8a5daba075926ab2b0b6b3879457`  
		Last Modified: Sat, 19 Dec 2026 02:47:59 GMT  
		Size: 149.9 MB (149945778 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:5-community-trixie` - unknown; unknown

```console
$ docker pull neo4j@sha256:e28f946b439eaba3c7d92e4427f168538fd880d213abee02c1f2bdf60d75c420
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.5 MB (4482020 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb9fd9ba257cf5448d5f3100c0099ed323979a0315547d46911cd95134b0d548`

```dockerfile
```

-	Layers:
	-	`sha256:3267a56e753c97de3e08e011481a37a8a4760488b9d14efa196572a891124286`  
		Last Modified: Sat, 19 Dec 2026 02:47:54 GMT  
		Size: 4.5 MB (4460571 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7bba936f7a3a50d6dd843b15789126cd935804af42707e6e681ddd2bc10420a9`  
		Last Modified: Sat, 19 Dec 2026 02:47:54 GMT  
		Size: 21.4 KB (21449 bytes)  
		MIME: application/vnd.in-toto+json
