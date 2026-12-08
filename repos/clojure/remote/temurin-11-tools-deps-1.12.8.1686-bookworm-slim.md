## `clojure:temurin-11-tools-deps-1.12.8.1686-bookworm-slim`

```console
$ docker pull clojure@sha256:7d45c35a1aabfdcff8b1ce43ad5a52cec04c86c0b3750c47773f7fd7e86247d6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-tools-deps-1.12.8.1686-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:d60d2e7dbb547e40369327358f3b2e0c765ed27c10e87fb95faac78af715eb7c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.7 MB (240704841 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a81f7cabd7273641e4ff58f5f2a8cb810a69f91df769f9fff69d75a7841e24f`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 07 Dec 2026 21:28:52 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:28:52 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:28:52 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:28:52 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:28:52 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:29:07 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:29:07 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:29:07 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:406cd8d977df8b741e1418cd1803a0476c52d92dad11659a9d7c5e5ac39947fa`  
		Last Modified: Mon, 07 Dec 2026 21:29:29 GMT  
		Size: 145.9 MB (145945803 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3911696e9c4dee070f13d4a9116bb03270eccbbba4a12fc4f6a152e9f30a84c`  
		Last Modified: Mon, 07 Dec 2026 21:29:28 GMT  
		Size: 66.5 MB (66510435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5351f41fc5f6ef003fa8769f990865b8da143b0ed513dad8950c5f8cb4f10a20`  
		Last Modified: Mon, 07 Dec 2026 21:29:25 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:b2eb3a4c73b5caf67898eaeec109bf59075db48d26831445ac3af99dc3c55237
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5152070 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:827fe95b29e6ecafa91e1c1f17a8de6b3505684cf2a0f82d4bd2a581e930c021`

```dockerfile
```

-	Layers:
	-	`sha256:a52ae3ae1bc1e9032ae31fdcd6ceb59e65a9d9a0e7c2ac3962ad8dcd39814968`  
		Last Modified: Mon, 07 Dec 2026 21:29:25 GMT  
		Size: 5.1 MB (5137649 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fda540e61b8f83a07f0301c1074d54e4e467261da886c273ec9b1b18b6d231f2`  
		Last Modified: Mon, 07 Dec 2026 21:29:25 GMT  
		Size: 14.4 KB (14421 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.8.1686-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:d2409eca7d11b1e0bef3fc7e9a496c5a710bfa024f6c18f0850fdcd587b6fde5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **237.3 MB (237305246 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4cabb0fd7501c28e40c1447e37f238a215d6fe143ec08a1726820a72dbca4ccd`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 07 Dec 2026 21:28:58 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:28:58 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:28:58 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:28:58 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:28:58 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:29:14 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:29:14 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:29:14 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eaa3c84c0f4646262008ad712eec876de45b12d4b3ec9f067c942c109c1f8087`  
		Last Modified: Mon, 07 Dec 2026 21:29:37 GMT  
		Size: 142.7 MB (142664229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:003623799a95d13ade8fb9241df5967a140d120a7764a1f752a0cd7fbd3dbfd3`  
		Last Modified: Mon, 07 Dec 2026 21:29:35 GMT  
		Size: 66.5 MB (66496069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85267c53d440fe1e9579be66a1facd2b7cce93fab7afa78d0527084a76552c5b`  
		Last Modified: Mon, 07 Dec 2026 21:29:32 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:654b2c7bf53be4a150fa10377b2898acc8358e300c26d966283c5d2fecbfb262
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5158567 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2ca29ab38e65b53cc78c55a567625ffb1a97c738779fb33a8ab4b73a2923d30`

```dockerfile
```

-	Layers:
	-	`sha256:e5b0789692ef7bbc2362efcd0e5d159fbf785a80a6bb68849aaa87dfde53dffb`  
		Last Modified: Mon, 07 Dec 2026 21:29:32 GMT  
		Size: 5.1 MB (5144028 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3380d1798ea2d56983b1342d58069ab91982444e94c6595505c035ae56c2cf1e`  
		Last Modified: Mon, 07 Dec 2026 21:29:32 GMT  
		Size: 14.5 KB (14539 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.8.1686-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:3122d60aca1b76784cf7664d9e3d298b10bdeea64a538fd334cb86190c12b0e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **236.7 MB (236744875 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f436f371b4bc1c4ed1f9cc7d2b73c6b65a9606eb1bffbb4c7545667d76cc1d8f`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 07:53:50 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 07:53:50 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 07:53:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 07:53:50 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Wed, 02 Dec 2026 07:53:50 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:34:04 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:34:05 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:34:05 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:495e9d7ec3a1ace00701ba1c61d68e6b5efa4050cfe69bcca0d62db6ac8899a2`  
		Last Modified: Wed, 02 Dec 2026 07:57:05 GMT  
		Size: 132.3 MB (132316695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:308d9df26c6ef49a3bd05ef4221f9f0d8ae312a63213a95c4b93d845d44f1bad`  
		Last Modified: Mon, 07 Dec 2026 21:34:43 GMT  
		Size: 72.3 MB (72334034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74bbe6fe90c23535ef3dc42b676d600a90b62e0661a3bdf40e12841be516f2ef`  
		Last Modified: Mon, 07 Dec 2026 21:34:41 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:42314673fe1edaff11c0ce099ec017c0e7061fcb503262d5ae50f0cf5ad778f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5155415 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d44b3d7c733989f630423b1f88d5c99e4ca42de6ef224d96f405f82aa83a8ae`

```dockerfile
```

-	Layers:
	-	`sha256:8dcece09fa4e00ebcada7484db5ac603a005150e4d90ce821c892e3620cd7a9c`  
		Last Modified: Mon, 07 Dec 2026 21:34:41 GMT  
		Size: 5.1 MB (5140946 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:604b576243645741461e175cf1f4c090e02e7cddaab662d5a91b3cd127a22752`  
		Last Modified: Mon, 07 Dec 2026 21:34:41 GMT  
		Size: 14.5 KB (14469 bytes)  
		MIME: application/vnd.in-toto+json
