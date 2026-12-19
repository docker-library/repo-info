## `neo4j:2026-enterprise-trixie`

```console
$ docker pull neo4j@sha256:80e6499b1c3e08d474717badb9049579905eca72cde7238415f4f9cd08ec842f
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
$ docker pull neo4j@sha256:396de27e91dce7b363aecf6567380b4b1382310da1a9d7f2fb1f15529feec6b5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **574.3 MB (574299423 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d535ac1df8c1acc577a21673c6f578008d469295c8ce6e6e21c28d2889d647e`
-	Entrypoint: `["tini","-g","--","\/startup\/docker-entrypoint.sh"]`
-	Default Command: `["neo4j"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:46:36 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 02:46:36 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 02:46:36 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin NEO4J_SHA256=62dc802466f9d3696ef90eb6ae1dee93d174cb6168ea7542335a92c66f7dcde4 NEO4J_TARBALL=neo4j-enterprise-2026.11.0-unix.tar.gz NEO4J_EDITION=enterprise NEO4J_HOME=/var/lib/neo4j LANG=C.UTF-8
# Sat, 19 Dec 2026 02:46:36 GMT
ARG NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-2026.11.0-unix.tar.gz
# Sat, 19 Dec 2026 02:46:36 GMT
COPY ./local-package/* /startup/ # buildkit
# Sat, 19 Dec 2026 02:47:05 GMT
# ARGS: NEO4J_URI=https://dist.neo4j.org/neo4j-enterprise-2026.11.0-unix.tar.gz
RUN apt-get update     && apt-get install --no-install-recommends -o Acquire::Retries=10 -y       curl ca-certificates gcc libc-dev git jq make procps tini wget     && groupadd --gid 7474 --system neo4j     && useradd --uid 7474 --system --no-create-home --home "${NEO4J_HOME}" --gid neo4j neo4j     && curl --fail --silent --show-error --location --remote-name ${NEO4J_URI}     && echo "${NEO4J_SHA256}  ${NEO4J_TARBALL}" | sha256sum -c --strict --quiet     && tar --extract --file ${NEO4J_TARBALL} --directory /var/lib     && mv /var/lib/neo4j-* "${NEO4J_HOME}"     && rm ${NEO4J_TARBALL}     && sed -i 's/Package Type:.*/Package Type: docker trixie/' $NEO4J_HOME/packaging_info     && mv /startup/neo4j-admin-report.sh "${NEO4J_HOME}"/bin/neo4j-admin-report     && mv "${NEO4J_HOME}"/data /data     && mv "${NEO4J_HOME}"/logs /logs     && chown -R neo4j:neo4j /data     && chmod -R 777 /data     && chown -R neo4j:neo4j /logs     && chmod -R 777 /logs     && chown -R neo4j:neo4j "${NEO4J_HOME}"     && chmod -R 777 "${NEO4J_HOME}"     && chmod -R 755 "${NEO4J_HOME}/bin"     && ln -s /data "${NEO4J_HOME}"/data     && ln -s /logs "${NEO4J_HOME}"/logs     && git clone https://github.com/ncopa/su-exec.git     && cd su-exec     && git checkout 4c3bb42b093f14da70d8ab924b487ccfbb1397af     && echo d6c40440609a23483f12eb6295b5191e94baf08298a856bab6e15b10c3b82891 su-exec.c | sha256sum -c     && echo 2a87af245eb125aca9305a0b1025525ac80825590800f047419dc57bba36b334 Makefile | sha256sum -c     && make     && mv /su-exec/su-exec /usr/bin/su-exec     && apt-get -y purge --auto-remove curl gcc git make libc-dev     && rm -rf /var/lib/apt/lists/* /su-exec # buildkit
# Sat, 19 Dec 2026 02:47:05 GMT
ENV PATH=/var/lib/neo4j/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:47:05 GMT
WORKDIR /var/lib/neo4j
# Sat, 19 Dec 2026 02:47:05 GMT
VOLUME [/data /logs]
# Sat, 19 Dec 2026 02:47:05 GMT
EXPOSE map[7473/tcp:{} 7474/tcp:{} 7687/tcp:{}]
# Sat, 19 Dec 2026 02:47:05 GMT
ENTRYPOINT ["tini" "-g" "--" "/startup/docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:47:05 GMT
CMD ["neo4j"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdc0ff0f099a0edbf211ad7a9fc440fc7be69b5b357c5f9d1db352ee8fe34c9f`  
		Last Modified: Sat, 19 Dec 2026 02:48:06 GMT  
		Size: 91.6 MB (91553887 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9500fc30d85f81a84d8f73d045bd4a3cd673ee67cc051a2ce9011994328391e8`  
		Last Modified: Sat, 19 Dec 2026 02:48:02 GMT  
		Size: 10.0 KB (10032 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7162f973d1927c4aaa0cb96aa72cf49fb7555b515f4b8c5f2dde0886e54786d3`  
		Last Modified: Sat, 19 Dec 2026 02:48:12 GMT  
		Size: 452.5 MB (452451181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neo4j:2026-enterprise-trixie` - unknown; unknown

```console
$ docker pull neo4j@sha256:2d92aa7444e4c6b0d23ccd7b8ba5de0f7a924bab30de53b33173a7c631e4ad67
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5128624 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d3db64de4b864b0f2eace122469f9c33a9a8faa33e7eaf3b3d99b99f00874a2`

```dockerfile
```

-	Layers:
	-	`sha256:7f73542d9d69583c05e4d97f00fc5035f0cfb9275904ea21fae574f6252a2dd6`  
		Last Modified: Sat, 19 Dec 2026 02:48:03 GMT  
		Size: 5.1 MB (5108329 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fecd93ff7353e609670315c9bb24057718450abed671e65af32742805d45c3f5`  
		Last Modified: Sat, 19 Dec 2026 02:48:02 GMT  
		Size: 20.3 KB (20295 bytes)  
		MIME: application/vnd.in-toto+json
