## `neo4j:5-enterprise-trixie`

```console
$ docker pull neo4j@sha256:c296bb1d2e780d088d4f806bb1312d64a47a386c67abbf88d16ca368916bd238
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neo4j:5-enterprise-trixie` - linux; amd64

```console
$ docker pull neo4j@sha256:0cb368a2a7d0a2f57dfb4764f3c0ad8329a9f1db590aaf772fb9c113fcf46a20
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **693.7 MB (693722201 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11a6cef89e4ad45ad559d4b54ebbbf04d16f1a664738df34a16fb1ce04438780`
-	Entrypoint: `["tini","-g","--","\/startup\/docker-entrypoint.sh"]`
-	Default Command: `["neo4j"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:17:51 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:17:51 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:17:51 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin NEO4J_SHA256=d2e8b15cee658e0064952b9307c597179dee934692109f7f1d9e1fc440fa9d9a NEO4J_TARBALL=neo4j-enterprise-5.26.34-unix.tar.gz NEO4J_EDITION=enterprise NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Wed, 02 Dec 2026 06:17:51 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-5.26.34-unix.tar.gz
# Wed, 02 Dec 2026 06:17:51 GMT
COPY ./local-package/* /startup/ # buildkit
# Wed, 02 Dec 2026 06:18:19 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-5.26.34-unix.tar.gz
RUN apt-get update     && apt-get install --no-install-recommends -o Acquire::Retries=10 -y       curl ca-certificates gcc libc-dev git jq make procps tini wget     && groupadd --gid 7474 --system neo4j     && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j     && curl --fail --silent --show-error --location --remote-name ${NEO4J_URI}     && echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet     && tar --extract --file ${NEO4J_TARBALL} --directory /var/lib     && mv /var/lib/neo4j-* "${NEO4J_HOME}"     && rm ${NEO4J_TARBALL}     && sed -i 's/Package Type:.*/Package Type: docker trixie/' $NEO4J_HOME/packaging_info     && mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report     && mv "${NEO4J_HOME}"/data /data     && mv "${NEO4J_HOME}"/logs /logs     && chown -R neo4j:neo4j /data     && chmod -R 777 /data     && chown -R neo4j:neo4j /logs     && chmod -R 777 /logs     && chown -R neo4j:neo4j "${NEO4J_HOME}"     && chmod -R 777 "${NEO4J_HOME}"     && chmod -R 755 "${NEO4J_HOME}/bin"     && ln -s /data "${NEO4J_HOME}"/data     && ln -s /logs "${NEO4J_HOME}"/logs     && git clone https://github.com/ncopa/su-exec.git     && cd su-exec     && git checkout 4c3bb42b093f14da70d8ab924b487ccfbb1397af     && echo d6c40440609a23483f12eb6295b5191e94baf08298a856bab6e15b10c3b82891 su-exec.c | sha256sum -c     && echo 2a87af245eb125aca9305a0b1025525ac80825590800f047419dc57bba36b334 Makefile | sha256sum -c     && make     && mv /su-exec/su-exec /usr/bin/su-exec     && apt-get -y purge --auto-remove curl gcc git make libc-dev     && rm -rf /var/lib/apt/lists/* /su-exec # buildkit
# Wed, 02 Dec 2026 06:18:19 GMT
ENV PATH=/var/lib/neo4j/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:18:19 GMT
WORKDIR /var/lib/neo4j
# Wed, 02 Dec 2026 06:18:19 GMT
VOLUME [/data /logs]
# Wed, 02 Dec 2026 06:18:19 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Wed, 02 Dec 2026 06:18:19 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Wed, 02 Dec 2026 06:18:19 GMT
CMD ["neo4j"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c1f4ca15aeed512b84d1b0a14ddb1cd442e6fdc31838d779963aeaae56d0721`  
		Last Modified: Wed, 02 Dec 2026 06:18:52 GMT  
		Size: 158.4 MB (158440936 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05263dbc2ea39622fc7df983332844eb2a524c3be75c29d1aecce7889424a83c`  
		Last Modified: Wed, 02 Dec 2026 06:18:46 GMT  
		Size: 10.1 KB (10075 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab9d4ffc3b8707c3b58171e0724a9aab2afcdb49478b6ac87b701c42c4f6a870`  
		Last Modified: Wed, 02 Dec 2026 06:18:58 GMT  
		Size: 505.4 MB (505428976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:5-enterprise-trixie` - unknown; unknown

```console
$ docker pull neo4j@sha256:272bc4858e72ec33a648731d49b92a91126f309ac298cdf65e06c640a09dd45e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.7 MB (4678950 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd4aee7c365af7f0d41cbd242835558d469c88505ace7f89d45b873727e1c3b2`

```dockerfile
```

-	Layers:
	-	`sha256:786870ecfc9918ff4b603b4b73dbca1a5bf47fd3b77a148a82fa8cc543a18545`  
		Last Modified: Wed, 02 Dec 2026 06:18:46 GMT  
		Size: 4.7 MB (4659499 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8eef54de451f75ad7942a765a3aa1c2cda2014a01438ad6b53040a5a83445f21`  
		Last Modified: Wed, 02 Dec 2026 06:18:46 GMT  
		Size: 19.5 KB (19451 bytes)  
		MIME: application/vnd.in-toto+json

### `neo4j:5-enterprise-trixie` - linux; arm64 variant v8

```console
$ docker pull neo4j@sha256:19bf41027efb030db470229843ecfc7fd3e7dca045fd8d2286d74fdfbde52bcc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **691.4 MB (691428385 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f20a0c6e3a4d5fa0734891024681d7b16776fdfef07154e31e0fc57342097f3d`
-	Entrypoint: `["tini","-g","--","\/startup\/docker-entrypoint.sh"]`
-	Default Command: `["neo4j"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:17:55 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:17:55 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:17:55 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin NEO4J_SHA256=d2e8b15cee658e0064952b9307c597179dee934692109f7f1d9e1fc440fa9d9a NEO4J_TARBALL=neo4j-enterprise-5.26.34-unix.tar.gz NEO4J_EDITION=enterprise NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Wed, 02 Dec 2026 06:17:55 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-5.26.34-unix.tar.gz
# Wed, 02 Dec 2026 06:17:55 GMT
COPY ./local-package/* /startup/ # buildkit
# Wed, 02 Dec 2026 06:18:23 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-5.26.34-unix.tar.gz
RUN apt-get update     && apt-get install --no-install-recommends -o Acquire::Retries=10 -y       curl ca-certificates gcc libc-dev git jq make procps tini wget     && groupadd --gid 7474 --system neo4j     && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j     && curl --fail --silent --show-error --location --remote-name ${NEO4J_URI}     && echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet     && tar --extract --file ${NEO4J_TARBALL} --directory /var/lib     && mv /var/lib/neo4j-* "${NEO4J_HOME}"     && rm ${NEO4J_TARBALL}     && sed -i 's/Package Type:.*/Package Type: docker trixie/' $NEO4J_HOME/packaging_info     && mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report     && mv "${NEO4J_HOME}"/data /data     && mv "${NEO4J_HOME}"/logs /logs     && chown -R neo4j:neo4j /data     && chmod -R 777 /data     && chown -R neo4j:neo4j /logs     && chmod -R 777 /logs     && chown -R neo4j:neo4j "${NEO4J_HOME}"     && chmod -R 777 "${NEO4J_HOME}"     && chmod -R 755 "${NEO4J_HOME}/bin"     && ln -s /data "${NEO4J_HOME}"/data     && ln -s /logs "${NEO4J_HOME}"/logs     && git clone https://github.com/ncopa/su-exec.git     && cd su-exec     && git checkout 4c3bb42b093f14da70d8ab924b487ccfbb1397af     && echo d6c40440609a23483f12eb6295b5191e94baf08298a856bab6e15b10c3b82891 su-exec.c | sha256sum -c     && echo 2a87af245eb125aca9305a0b1025525ac80825590800f047419dc57bba36b334 Makefile | sha256sum -c     && make     && mv /su-exec/su-exec /usr/bin/su-exec     && apt-get -y purge --auto-remove curl gcc git make libc-dev     && rm -rf /var/lib/apt/lists/* /su-exec # buildkit
# Wed, 02 Dec 2026 06:18:23 GMT
ENV PATH=/var/lib/neo4j/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:18:23 GMT
WORKDIR /var/lib/neo4j
# Wed, 02 Dec 2026 06:18:23 GMT
VOLUME [/data /logs]
# Wed, 02 Dec 2026 06:18:23 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Wed, 02 Dec 2026 06:18:23 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Wed, 02 Dec 2026 06:18:23 GMT
CMD ["neo4j"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f7a1f2312aecd10fc92012dd11018730a79ad43f6637fc7cda093b948cbbe29`  
		Last Modified: Wed, 02 Dec 2026 06:19:01 GMT  
		Size: 156.7 MB (156720637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7994f2fc5342bcfd5aa374ec9b36aaaf6ceeccab1b9b44fca82186523f3d1a00`  
		Last Modified: Wed, 02 Dec 2026 06:18:55 GMT  
		Size: 10.1 KB (10075 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e154d366953493a2d19a743f7174d1b083c1cfbcf90ad2ebd66970cb379cb90d`  
		Last Modified: Wed, 02 Dec 2026 06:19:07 GMT  
		Size: 504.5 MB (504499607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:5-enterprise-trixie` - unknown; unknown

```console
$ docker pull neo4j@sha256:395147e6f475f8bd3ae092c7955bd1d84f7135d254d66234ae7a6510013db3c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.7 MB (4673551 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e5e18b8a08a8dc65040667f3833556bc54bff1fc24cd92eaaf275653f3ce362`

```dockerfile
```

-	Layers:
	-	`sha256:417e068ed5ddab560c639705a98224d3405497e4feae2444f74dbaad17d805ef`  
		Last Modified: Wed, 02 Dec 2026 06:18:55 GMT  
		Size: 4.7 MB (4653946 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:16e8b29b8b9573b1de33d5d0a6727203395e7cef4fde4dec08f9a2c8f7af0d50`  
		Last Modified: Wed, 02 Dec 2026 06:18:55 GMT  
		Size: 19.6 KB (19605 bytes)  
		MIME: application/vnd.in-toto+json
