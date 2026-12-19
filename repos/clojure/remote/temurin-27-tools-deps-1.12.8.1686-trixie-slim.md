## `clojure:temurin-27-tools-deps-1.12.8.1686-trixie-slim`

```console
$ docker pull clojure@sha256:bf29685ac48c158d22ddbb5207930a97485702fbe0be49728975819707a346f6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:62e01116db360be476ad68d6714356e8e4b903afba3a4e76e89268776fc6a1ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **192.6 MB (192571378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e506bbfe2ddba1e847471f35040a4e2aa658cecc86f9c311636f21eeb251beba`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:24 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:19:24 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:19:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:19:24 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:19:24 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:19:40 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:19:40 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:19:40 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:19:40 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:19:40 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9676fe29d7ed56fdd688dd584682885d4ec8cdb0d9f99c527bae67ce18fe5c0e`  
		Last Modified: Sat, 19 Dec 2026 03:20:30 GMT  
		Size: 93.6 MB (93649635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdcd2f34c16cf9a69da4e634284f4b934535db87fc901227a360d6ab0b257fb9`  
		Last Modified: Sat, 19 Dec 2026 03:20:30 GMT  
		Size: 69.0 MB (68990385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35e7734fa7c4f8aca94efe0ffc716bbd9ce1d75ea5ef4e23d18964bf85612d27`  
		Last Modified: Sat, 19 Dec 2026 03:20:26 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08adfb46bbca1e52fa06da4de47eae548081275c826faffbf11e4e9a447c0245`  
		Last Modified: Sat, 19 Dec 2026 03:20:27 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:b7a8244c1192ac75ea63db2f738f042a4606d59b3e2dffa53ea163b00599bc18
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5285081 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8b79fc7ba75aec7d33faafbce800c57de45e04e2c3c748dd2cca4c06a667de4d`

```dockerfile
```

-	Layers:
	-	`sha256:9448e37a80d7cd668ab4a719dadd15d3a8619b982d0436a00c9c261cd3d3d685`  
		Last Modified: Sat, 19 Dec 2026 03:20:27 GMT  
		Size: 5.3 MB (5269124 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:467c1b129b90212194a7f8cac27e00b9c6fe226bb1e403452b54fce1297fab52`  
		Last Modified: Sat, 19 Dec 2026 03:20:26 GMT  
		Size: 16.0 KB (15957 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:0ba612e86afa13be6725f3a640f30c8a581ccfd001bcb08164c10fa205ee4dbf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **191.8 MB (191758547 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0bfde524124eefae722a6e73bf4ee9bbadd8f0c9ef2304bed37722570953bd9a`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:29:06 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:29:06 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:29:06 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:29:06 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:29:06 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:29:24 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:29:24 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:29:24 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:29:24 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:29:24 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42c32876eb6b3be6c7a00245ece2804648fbe3ecd32359bf0ce3f070b65adcfd`  
		Last Modified: Sat, 19 Dec 2026 03:30:19 GMT  
		Size: 92.7 MB (92662943 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25f05b0b6fa750cc141d72842ae9341b66f30f174570b599d1709b538ffeae7b`  
		Last Modified: Sat, 19 Dec 2026 03:30:19 GMT  
		Size: 68.8 MB (68809767 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68af1350f72b5acd307c2465c69c124e56efc103ab15d847a0b7dea1be35579e`  
		Last Modified: Sat, 19 Dec 2026 03:30:16 GMT  
		Size: 615.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e75037bbdb1ffc157bf501d8761e00e9d1281220b6944e30a985c8cd5b14049`  
		Last Modified: Sat, 19 Dec 2026 03:30:16 GMT  
		Size: 899.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:f4a44e1dd1f94869f75251e8f626ddc428ff71b2d82010981331dfcda068c176
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5290987 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7844513443fa534d6c5c23f2128faa1a43ac406f3c69638149239de37c6732a1`

```dockerfile
```

-	Layers:
	-	`sha256:eb6205781664d622888e6f92138001c4c8bb71027c63b52551e22ffce5f8960c`  
		Last Modified: Sat, 19 Dec 2026 03:30:16 GMT  
		Size: 5.3 MB (5274910 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a47092cbbba35081e48919dff9354a65d2ae155a0544ad2b52b570c38a6f701`  
		Last Modified: Sat, 19 Dec 2026 03:30:16 GMT  
		Size: 16.1 KB (16077 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:9261a341e6c16da910b140953a17386d4a8e0e0ee604660ef0ec0d932e7b70f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.1 MB (200096201 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:72414d14a95099ea7e292cd8474fe46896a5cb4d48924c08928b38cb8c2b141d`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 11:03:10 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 11:03:10 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 11:03:10 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 11:03:10 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 11:03:10 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 11:11:57 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 11:11:58 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 11:11:59 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 11:11:59 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 11:11:59 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d06859eabc362753792954fe8a9343b7357c790a01da55e81ea28cf81f367729`  
		Last Modified: Sat, 19 Dec 2026 11:07:58 GMT  
		Size: 91.9 MB (91933324 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33c50c5e21df9b07dc5c5a5621ac40522064044935fe6f5a581b5c3c2c78c459`  
		Last Modified: Sat, 19 Dec 2026 11:13:44 GMT  
		Size: 74.4 MB (74422999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37083314d1a1394974718a1c14abe4378ce7789ec8afa792a26d4cbffa6c4e74`  
		Last Modified: Sat, 19 Dec 2026 11:13:42 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00fc9de64e40e71c505ad404e202cc26cc585c215ace5396b32c8c57a43286c0`  
		Last Modified: Sat, 19 Dec 2026 11:13:41 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:d82b1f61658c7963fff2f62c0a2dd4d7351f5564354637aad035e8c2439460c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5270912 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:644e6933032b75f16afa249b0d345a091591c46cd96acb56809a34dbba7b732d`

```dockerfile
```

-	Layers:
	-	`sha256:7a9a2621c500c6053aa1737c442b7401ce906edeb62ca6014f02687e32457b12`  
		Last Modified: Sat, 19 Dec 2026 11:13:42 GMT  
		Size: 5.3 MB (5255858 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ef7bcd6b083b0ea381bdda501026ea82b56a883f14365978971aa16d6288a320`  
		Last Modified: Sat, 19 Dec 2026 11:13:41 GMT  
		Size: 15.1 KB (15054 bytes)  
		MIME: application/vnd.in-toto+json
