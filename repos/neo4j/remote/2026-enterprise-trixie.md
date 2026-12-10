## `neo4j:2026-enterprise-trixie`

```console
$ docker pull neo4j@sha256:9713fd248aaecad2e8201de9f859c7f4119f5112277cadd750c5bb3337231878
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neo4j:2026-enterprise-trixie` - linux; amd64

```console
$ docker pull neo4j@sha256:faac3c2cc48752e0a3f49cfa955859fe3930c2fde9dd360b73964ba24a3573af
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **584.7 MB (584741706 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98f81a8904d3999b7e941d38e4d445c047f9165789196cc48058a5d50555027a`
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
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin NEO4J_SHA256=62dc802466f9d3696ef90eb6ae1dee93d174cb6168ea7542335a92c66f7dcde4 NEO4J_TARBALL=neo4j-enterprise-2026.11.0-unix.tar.gz NEO4J_EDITION=enterprise NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Thu, 10 Dec 2026 19:13:10 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-2026.11.0-unix.tar.gz
# Thu, 10 Dec 2026 19:13:10 GMT
COPY ./local-package/* /startup/ # buildkit
# Thu, 10 Dec 2026 19:13:41 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-2026.11.0-unix.tar.gz
RUN apt-get update     && apt-get install --no-install-recommends -o Acquire::Retries=10 -y       curl ca-certificates gcc libc-dev git jq make procps tini wget     && groupadd --gid 7474 --system neo4j     && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j     && curl --fail --silent --show-error --location --remote-name ${NEO4J_URI}     && echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet     && tar --extract --file ${NEO4J_TARBALL} --directory /var/lib     && mv /var/lib/neo4j-* "${NEO4J_HOME}"     && rm ${NEO4J_TARBALL}     && sed -i 's/Package Type:.*/Package Type: docker trixie/' $NEO4J_HOME/packaging_info     && mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report     && mv "${NEO4J_HOME}"/data /data     && mv "${NEO4J_HOME}"/logs /logs     && chown -R neo4j:neo4j /data     && chmod -R 777 /data     && chown -R neo4j:neo4j /logs     && chmod -R 777 /logs     && chown -R neo4j:neo4j "${NEO4J_HOME}"     && chmod -R 777 "${NEO4J_HOME}"     && chmod -R 755 "${NEO4J_HOME}/bin"     && ln -s /data "${NEO4J_HOME}"/data     && ln -s /logs "${NEO4J_HOME}"/logs     && git clone https://github.com/ncopa/su-exec.git     && cd su-exec     && git checkout 4c3bb42b093f14da70d8ab924b487ccfbb1397af     && echo d6c40440609a23483f12eb6295b5191e94baf08298a856bab6e15b10c3b82891 su-exec.c | sha256sum -c     && echo 2a87af245eb125aca9305a0b1025525ac80825590800f047419dc57bba36b334 Makefile | sha256sum -c     && make     && mv /su-exec/su-exec /usr/bin/su-exec     && apt-get -y purge --auto-remove curl gcc git make libc-dev     && rm -rf /var/lib/apt/lists/* /su-exec # buildkit
# Thu, 10 Dec 2026 19:13:41 GMT
ENV PATH=/var/lib/neo4j/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 19:13:41 GMT
WORKDIR /var/lib/neo4j
# Thu, 10 Dec 2026 19:13:41 GMT
VOLUME [/data /logs]
# Thu, 10 Dec 2026 19:13:41 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Thu, 10 Dec 2026 19:13:41 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:13:41 GMT
CMD ["neo4j"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc28834852bd77c675d61b8d407cfac7f6559c2396c77ee714fbe553a7adf774`  
		Last Modified: Thu, 10 Dec 2026 19:14:12 GMT  
		Size: 92.6 MB (92613936 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ffa9c133228bd360cdf4176f91e7624dcf9cf4216c8508baf8f0c421eee5436`  
		Last Modified: Thu, 10 Dec 2026 19:14:09 GMT  
		Size: 10.0 KB (10037 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfecc9fcbd3641e221742ed8aca0eedb7810d6cc880c691058cbcbf06515b92e`  
		Last Modified: Thu, 10 Dec 2026 19:14:20 GMT  
		Size: 462.3 MB (462275519 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:2026-enterprise-trixie` - unknown; unknown

```console
$ docker pull neo4j@sha256:200e57c6b3f91bda751919ddb696d29c894b6a8bb18373fc0255252e29e798f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.7 MB (4748441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:704dc382c66e3b3291b19852c0379d27fb9bf88aa21ce26242379d64b743b388`

```dockerfile
```

-	Layers:
	-	`sha256:f9331e44ea90ad4bc444d0dd8f0fb4d9a0bbd3649fb3cb059e08dfe874488298`  
		Last Modified: Thu, 10 Dec 2026 19:14:09 GMT  
		Size: 4.7 MB (4728324 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2b27aa215139f72f1d4394f77dcdba4527bb53337493eae1c6050bbc65da7b75`  
		Last Modified: Thu, 10 Dec 2026 19:14:08 GMT  
		Size: 20.1 KB (20117 bytes)  
		MIME: application/vnd.in-toto+json

### `neo4j:2026-enterprise-trixie` - linux; arm64 variant v8

```console
$ docker pull neo4j@sha256:7bf24f074ea710578284206a8fbb1005706b546f112eaaf7d0dc3aa53b154be5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **583.5 MB (583500688 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:483d0402a3cbf889832b113dda32439fe690ee2420b6575f9e0ce11ba53127e7`
-	Entrypoint: `["tini","-g","--","\/startup\/docker-entrypoint.sh"]`
-	Default Command: `["neo4j"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Thu, 10 Dec 2026 20:17:26 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Thu, 10 Dec 2026 20:17:26 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Thu, 10 Dec 2026 20:17:26 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin NEO4J_SHA256=62dc802466f9d3696ef90eb6ae1dee93d174cb6168ea7542335a92c66f7dcde4 NEO4J_TARBALL=neo4j-enterprise-2026.11.0-unix.tar.gz NEO4J_EDITION=enterprise NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Thu, 10 Dec 2026 20:17:26 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-2026.11.0-unix.tar.gz
# Thu, 10 Dec 2026 20:17:26 GMT
COPY ./local-package/* /startup/ # buildkit
# Thu, 10 Dec 2026 20:17:57 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-2026.11.0-unix.tar.gz
RUN apt-get update     && apt-get install --no-install-recommends -o Acquire::Retries=10 -y       curl ca-certificates gcc libc-dev git jq make procps tini wget     && groupadd --gid 7474 --system neo4j     && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j     && curl --fail --silent --show-error --location --remote-name ${NEO4J_URI}     && echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet     && tar --extract --file ${NEO4J_TARBALL} --directory /var/lib     && mv /var/lib/neo4j-* "${NEO4J_HOME}"     && rm ${NEO4J_TARBALL}     && sed -i 's/Package Type:.*/Package Type: docker trixie/' $NEO4J_HOME/packaging_info     && mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report     && mv "${NEO4J_HOME}"/data /data     && mv "${NEO4J_HOME}"/logs /logs     && chown -R neo4j:neo4j /data     && chmod -R 777 /data     && chown -R neo4j:neo4j /logs     && chmod -R 777 /logs     && chown -R neo4j:neo4j "${NEO4J_HOME}"     && chmod -R 777 "${NEO4J_HOME}"     && chmod -R 755 "${NEO4J_HOME}/bin"     && ln -s /data "${NEO4J_HOME}"/data     && ln -s /logs "${NEO4J_HOME}"/logs     && git clone https://github.com/ncopa/su-exec.git     && cd su-exec     && git checkout 4c3bb42b093f14da70d8ab924b487ccfbb1397af     && echo d6c40440609a23483f12eb6295b5191e94baf08298a856bab6e15b10c3b82891 su-exec.c | sha256sum -c     && echo 2a87af245eb125aca9305a0b1025525ac80825590800f047419dc57bba36b334 Makefile | sha256sum -c     && make     && mv /su-exec/su-exec /usr/bin/su-exec     && apt-get -y purge --auto-remove curl gcc git make libc-dev     && rm -rf /var/lib/apt/lists/* /su-exec # buildkit
# Thu, 10 Dec 2026 20:17:57 GMT
ENV PATH=/var/lib/neo4j/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 20:17:57 GMT
WORKDIR /var/lib/neo4j
# Thu, 10 Dec 2026 20:17:57 GMT
VOLUME [/data /logs]
# Thu, 10 Dec 2026 20:17:57 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Thu, 10 Dec 2026 20:17:57 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:17:57 GMT
CMD ["neo4j"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c39ce1918cf0f78f07cd5b1c77233f917138d2e1304443e13546968a19ea5a3e`  
		Last Modified: Thu, 10 Dec 2026 20:18:32 GMT  
		Size: 91.6 MB (91553896 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84240868c3552453a3a0537af86a65572c8ddb31c7aeb02e225eda51b919d47d`  
		Last Modified: Thu, 10 Dec 2026 20:18:28 GMT  
		Size: 10.0 KB (10035 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16bf96adefbf6add556e74e5ce1ffde01f49de77b2b96ff8e3bed6885245d02b`  
		Last Modified: Thu, 10 Dec 2026 20:18:41 GMT  
		Size: 461.7 MB (461738691 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:2026-enterprise-trixie` - unknown; unknown

```console
$ docker pull neo4j@sha256:ff12feb92e73d08cc990da9156c6a72f53cbea8b207e4a7d3283f0137d120a0e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.7 MB (4743087 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:658ae179284613d66bd8c77342f12d4312579725dc01546f16336811206fa99f`

```dockerfile
```

-	Layers:
	-	`sha256:c85edce73ae9d6ff1f64276e64421152ccb83d793e815a053a062492b155bddb`  
		Last Modified: Thu, 10 Dec 2026 20:18:28 GMT  
		Size: 4.7 MB (4722792 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3eae136caa40bf14a1f5727d8acf24e874f4f85aacf162d3cf630fcaee23a897`  
		Last Modified: Thu, 10 Dec 2026 20:18:28 GMT  
		Size: 20.3 KB (20295 bytes)  
		MIME: application/vnd.in-toto+json
