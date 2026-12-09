## `neo4j:5-enterprise-trixie`

```console
$ docker pull neo4j@sha256:dea8e016d9ad2002bad5311b51e0e2f3c1d0461cfbc122844cf5aed6d64934b0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neo4j:5-enterprise-trixie` - linux; amd64

```console
$ docker pull neo4j@sha256:395421cf80a12487dd7c8316a3c7b94ad26ffd8cabc3d44c58a0dbfbe7d6e7a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **703.8 MB (703828282 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:110b64c4c92bb7397ea47e45cb98b2ea73fd2ba9da9f71dffb11ce85eec18a3d`
-	Entrypoint: `["tini","-g","--","\/startup\/docker-entrypoint.sh"]`
-	Default Command: `["neo4j"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 08 Dec 2026 20:59:43 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 08 Dec 2026 20:59:43 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Tue, 08 Dec 2026 20:59:43 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin NEO4J_SHA256=737eb8926d4eb76cd3cebefa9a68a0a0ba02ef9709d5a0442779f5786b3576d9 NEO4J_TARBALL=neo4j-enterprise-5.26.35-unix.tar.gz NEO4J_EDITION=enterprise NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Tue, 08 Dec 2026 20:59:43 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-5.26.35-unix.tar.gz
# Tue, 08 Dec 2026 20:59:43 GMT
COPY ./local-package/* /startup/ # buildkit
# Tue, 08 Dec 2026 21:00:14 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-5.26.35-unix.tar.gz
RUN apt-get update     && apt-get install --no-install-recommends -o Acquire::Retries=10 -y       curl ca-certificates gcc libc-dev git jq make procps tini wget     && groupadd --gid 7474 --system neo4j     && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j     && curl --fail --silent --show-error --location --remote-name ${NEO4J_URI}     && echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet     && tar --extract --file ${NEO4J_TARBALL} --directory /var/lib     && mv /var/lib/neo4j-* "${NEO4J_HOME}"     && rm ${NEO4J_TARBALL}     && sed -i 's/Package Type:.*/Package Type: docker trixie/' $NEO4J_HOME/packaging_info     && mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report     && mv "${NEO4J_HOME}"/data /data     && mv "${NEO4J_HOME}"/logs /logs     && chown -R neo4j:neo4j /data     && chmod -R 777 /data     && chown -R neo4j:neo4j /logs     && chmod -R 777 /logs     && chown -R neo4j:neo4j "${NEO4J_HOME}"     && chmod -R 777 "${NEO4J_HOME}"     && chmod -R 755 "${NEO4J_HOME}/bin"     && ln -s /data "${NEO4J_HOME}"/data     && ln -s /logs "${NEO4J_HOME}"/logs     && git clone https://github.com/ncopa/su-exec.git     && cd su-exec     && git checkout 4c3bb42b093f14da70d8ab924b487ccfbb1397af     && echo d6c40440609a23483f12eb6295b5191e94baf08298a856bab6e15b10c3b82891 su-exec.c | sha256sum -c     && echo 2a87af245eb125aca9305a0b1025525ac80825590800f047419dc57bba36b334 Makefile | sha256sum -c     && make     && mv /su-exec/su-exec /usr/bin/su-exec     && apt-get -y purge --auto-remove curl gcc git make libc-dev     && rm -rf /var/lib/apt/lists/* /su-exec # buildkit
# Tue, 08 Dec 2026 21:00:14 GMT
ENV PATH=/var/lib/neo4j/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 21:00:14 GMT
WORKDIR /var/lib/neo4j
# Tue, 08 Dec 2026 21:00:14 GMT
VOLUME [/data /logs]
# Tue, 08 Dec 2026 21:00:14 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Tue, 08 Dec 2026 21:00:14 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Tue, 08 Dec 2026 21:00:14 GMT
CMD ["neo4j"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29d0921b8dbe3d57b072e3a8e22c8136a585a7adbf7afbf53ab57fb2cf70f895`  
		Last Modified: Tue, 08 Dec 2026 21:00:54 GMT  
		Size: 158.4 MB (158440957 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c75fdcc9e979edd2aefddaea1cd5d140276f82908e879e390293bdd8cc9fc24f`  
		Last Modified: Tue, 08 Dec 2026 21:00:44 GMT  
		Size: 10.1 KB (10077 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23d73e05037fa3f18c2b6c5117ec48e0799290684ca8b98f649b0d50b850df8d`  
		Last Modified: Tue, 08 Dec 2026 21:01:04 GMT  
		Size: 515.5 MB (515535034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:5-enterprise-trixie` - unknown; unknown

```console
$ docker pull neo4j@sha256:f83c47da8765f1675741abf0d2323b9b9da0aaccea4cf45c032c8f0a220dad58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.7 MB (4677207 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:242ea2e9591a379f7a0bd64b211531525ea648104569147a86ffe1fbb698a2e6`

```dockerfile
```

-	Layers:
	-	`sha256:ae5354d80ebd7c7e5d224d3a6cdb9cf503867f31559b4443e8a205079019bfce`  
		Last Modified: Tue, 08 Dec 2026 21:00:45 GMT  
		Size: 4.7 MB (4657756 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:89823b2f1354691b4037571f27d5ebfa7ee237aa85b1472000e1f38a71da3a03`  
		Last Modified: Tue, 08 Dec 2026 21:00:44 GMT  
		Size: 19.5 KB (19451 bytes)  
		MIME: application/vnd.in-toto+json

### `neo4j:5-enterprise-trixie` - linux; arm64 variant v8

```console
$ docker pull neo4j@sha256:a3eb882b61fca3176ff3fa04ccedbc840fbd7f5a72907fb9924bd739e1358e43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **701.9 MB (701925670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8216aa393c94b0669f968932dba0e6e7838f28bd811053dee7955a26e7bd0ca`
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
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin NEO4J_SHA256=737eb8926d4eb76cd3cebefa9a68a0a0ba02ef9709d5a0442779f5786b3576d9 NEO4J_TARBALL=neo4j-enterprise-5.26.35-unix.tar.gz NEO4J_EDITION=enterprise NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Tue, 08 Dec 2026 20:58:04 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-5.26.35-unix.tar.gz
# Tue, 08 Dec 2026 20:58:04 GMT
COPY ./local-package/* /startup/ # buildkit
# Tue, 08 Dec 2026 20:59:32 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-5.26.35-unix.tar.gz
RUN apt-get update     && apt-get install --no-install-recommends -o Acquire::Retries=10 -y       curl ca-certificates gcc libc-dev git jq make procps tini wget     && groupadd --gid 7474 --system neo4j     && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j     && curl --fail --silent --show-error --location --remote-name ${NEO4J_URI}     && echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet     && tar --extract --file ${NEO4J_TARBALL} --directory /var/lib     && mv /var/lib/neo4j-* "${NEO4J_HOME}"     && rm ${NEO4J_TARBALL}     && sed -i 's/Package Type:.*/Package Type: docker trixie/' $NEO4J_HOME/packaging_info     && mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report     && mv "${NEO4J_HOME}"/data /data     && mv "${NEO4J_HOME}"/logs /logs     && chown -R neo4j:neo4j /data     && chmod -R 777 /data     && chown -R neo4j:neo4j /logs     && chmod -R 777 /logs     && chown -R neo4j:neo4j "${NEO4J_HOME}"     && chmod -R 777 "${NEO4J_HOME}"     && chmod -R 755 "${NEO4J_HOME}/bin"     && ln -s /data "${NEO4J_HOME}"/data     && ln -s /logs "${NEO4J_HOME}"/logs     && git clone https://github.com/ncopa/su-exec.git     && cd su-exec     && git checkout 4c3bb42b093f14da70d8ab924b487ccfbb1397af     && echo d6c40440609a23483f12eb6295b5191e94baf08298a856bab6e15b10c3b82891 su-exec.c | sha256sum -c     && echo 2a87af245eb125aca9305a0b1025525ac80825590800f047419dc57bba36b334 Makefile | sha256sum -c     && make     && mv /su-exec/su-exec /usr/bin/su-exec     && apt-get -y purge --auto-remove curl gcc git make libc-dev     && rm -rf /var/lib/apt/lists/* /su-exec # buildkit
# Tue, 08 Dec 2026 20:59:32 GMT
ENV PATH=/var/lib/neo4j/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 20:59:32 GMT
WORKDIR /var/lib/neo4j
# Tue, 08 Dec 2026 20:59:32 GMT
VOLUME [/data /logs]
# Tue, 08 Dec 2026 20:59:32 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Tue, 08 Dec 2026 20:59:32 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:59:32 GMT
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
	-	`sha256:b27303eebf65d60d8b572477a8c8be18db8445a7e8672d82615543198271d5bd`  
		Last Modified: Tue, 08 Dec 2026 21:00:17 GMT  
		Size: 515.0 MB (514996889 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:5-enterprise-trixie` - unknown; unknown

```console
$ docker pull neo4j@sha256:f5b9a1ee9b0544ad1a249552cf1a5d38bafaf1813f27889cd277a04766305eb7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.7 MB (4671808 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:03d5b30e59b4ae84d3ccc12141c634d9aaa90db8969bc1c0e3bc2a0295174db4`

```dockerfile
```

-	Layers:
	-	`sha256:ff0a84f3f9c859f95427bf4648c664d15e6c3e5cf6a8e7fce3c1b9bf01b2dd07`  
		Last Modified: Tue, 08 Dec 2026 21:00:07 GMT  
		Size: 4.7 MB (4652203 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3b36f097213e5c2f37a319e19f478ecc5b5e6e425d14a0c85b51a21805ba1ee2`  
		Last Modified: Tue, 08 Dec 2026 21:00:10 GMT  
		Size: 19.6 KB (19605 bytes)  
		MIME: application/vnd.in-toto+json
