## `clojure:temurin-17-tools-deps-1.12.8.1691-bookworm-slim`

```console
$ docker pull clojure@sha256:99585019466aa2d911a6641bd6c91c9b33eabe0c460e499aa97a7592aeff25ff
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-tools-deps-1.12.8.1691-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:c06092ac8d3443a6ad198b44523bdffaf9b116cfd9920f7f9ade489b98a61b19
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **241.4 MB (241439640 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c559e7f5b10f3f03f16a211c4bad205e1ffb86ef41112fd1f4b3f3bc96830ba`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:11:52 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:11:52 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:11:52 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:11:52 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:11:52 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:12:05 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:12:05 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:12:05 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:12:05 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:12:05 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f62effc27315cf857fb0f00cbb3270deee39db9660b9a930cb9ae249e283099`  
		Last Modified: Sat, 26 Dec 2026 23:12:51 GMT  
		Size: 146.1 MB (146114262 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:752a5482e1f05522a6de95af2bc9b972d4a6feb593e2e15a85fa08cd25c204fb`  
		Last Modified: Sat, 26 Dec 2026 23:12:50 GMT  
		Size: 67.1 MB (67070051 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e03d97a0210952cb60e35ca4d815f15eb9ee3f7c635b7523ab48dd35afa3eac`  
		Last Modified: Sat, 26 Dec 2026 23:12:47 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aa4b1dabd7db0d3ed0bc18af0c9bc4c654c5fd607dc54079994d1a545ae8929`  
		Last Modified: Sat, 26 Dec 2026 23:12:48 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1691-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:0b72ec64bca635a6e50f99c74aae313db532ab7177948081e9264d3fce352aab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5175237 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44512551543c32bfe106ee4986862e3e79535aca36b16e1ddec5d70767b9e247`

```dockerfile
```

-	Layers:
	-	`sha256:636affd19d951c9459590b86f306c60bfd2f5e077fca5a154ce947e673829b81`  
		Last Modified: Sat, 26 Dec 2026 23:12:48 GMT  
		Size: 5.2 MB (5159247 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:65c814965c98a434c4dddb82532da9071fb52ec58651b24ee884a5abab70112e`  
		Last Modified: Sat, 26 Dec 2026 23:12:47 GMT  
		Size: 16.0 KB (15990 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.8.1691-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:74a83189d7fed47eaa33bc0c523ad00bf1d421433f342a14c6f1bb3a1f6a8f61
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.2 MB (240221545 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e48eaa1fe899284e9116e786e5212e2c6b6ea63d5582aadc40c847af05e82b05`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:18:03 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:18:03 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:18:03 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:18:03 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:18:03 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:18:17 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:18:17 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:18:17 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:18:17 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:18:17 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb8195e2b1e1ba544ad6cf89d74a5fa39ae7db6a4405da8c0bc83eafa573a0b5`  
		Last Modified: Sat, 26 Dec 2026 23:19:09 GMT  
		Size: 145.0 MB (144994631 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd0d658757096709dc28e08ceaacd094e63f32a201630bc2b0c3ca00a12cd85f`  
		Last Modified: Sat, 26 Dec 2026 23:19:07 GMT  
		Size: 67.1 MB (67071259 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b514061c905a937dd34affd3649d5b3a4ce38d0ca1b4d7b73af20ffd9f92d917`  
		Last Modified: Sat, 26 Dec 2026 23:19:04 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2d3c85208af0db0db24998d6fe1c76bb5578cd5b8eab03f0e1f933f560811a7`  
		Last Modified: Sat, 26 Dec 2026 23:19:04 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1691-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:457443cd20b0fa165a2b6e05288e205785ac8fec82c5b600f902d1015b926242
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5181116 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3926c2e32773b59dd895a2c25aac5b5c08df7863163abc6b9f6213451bb817c4`

```dockerfile
```

-	Layers:
	-	`sha256:1e9ac1df318dd0e8d60d4f61a85516ff3ec49c3720b2a6e36af7f745a2cc1bdc`  
		Last Modified: Sat, 26 Dec 2026 23:19:04 GMT  
		Size: 5.2 MB (5165008 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2a825f91d05dd4757346ded3e9c282ed7a8bb4c0b531bc43a95732b72b1a10ea`  
		Last Modified: Sat, 26 Dec 2026 23:19:04 GMT  
		Size: 16.1 KB (16108 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.8.1691-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:1873ddd2712b844be66202849833b4fdc97f0887b96c0cdce1a89015542a6127
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **249.9 MB (249898806 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e29d8e0de81405e131404ff8f685f305c1a4a1e29b403aeb6cd02cfd8756c6c5`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 10:19:33 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:19:33 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:19:33 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:19:33 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 19 Dec 2026 10:19:33 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:56:38 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:56:39 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:56:40 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:56:40 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:56:40 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:fbd221c38139283867b43213e565333d03e80e13ea06e98d50f7efdac0381ae6`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 32.1 MB (32087386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c5d1c15ca36b03adc391f90824bd22bc34448f367945a23c0ab256bdff194e2`  
		Last Modified: Sat, 19 Dec 2026 10:23:13 GMT  
		Size: 144.9 MB (144893028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68db2122b38d2cfd34023a6f31514c90ffff49a19ebdf95d2130e04b863d2845`  
		Last Modified: Sat, 26 Dec 2026 23:58:32 GMT  
		Size: 72.9 MB (72916854 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c1d8a5bae1c93a2c4ab062753723489312522bb39d40eccafd52ad1525ddda6`  
		Last Modified: Sat, 26 Dec 2026 23:58:30 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02e6a4a3a065ef482359dba65605ba06003764f78bd2015ced0f67a2fb5639c3`  
		Last Modified: Sat, 26 Dec 2026 23:58:30 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1691-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:6ab37e4210d3dd7d0524bc8cadcf8a2c347fb3a9e4b1515cc3e04189b15d65fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5178534 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b454d0a23720a11b168bf9c6f82d692148d9c4bfaa5f39e77b2ba927150692ee`

```dockerfile
```

-	Layers:
	-	`sha256:96b527dfef27dcab89b9d2e3ab0b750f5fd26d2c17411d5921f2e555ad2f071a`  
		Last Modified: Sat, 26 Dec 2026 23:58:30 GMT  
		Size: 5.2 MB (5163451 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:530bc79976c780844f44bbb7e611896289b714c9a5d08e0f0dce19f20c3cb27b`  
		Last Modified: Sat, 26 Dec 2026 23:58:30 GMT  
		Size: 15.1 KB (15083 bytes)  
		MIME: application/vnd.in-toto+json
