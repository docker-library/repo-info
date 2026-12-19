## `clojure:temurin-27-tools-deps-1.12.8.1686-trixie`

```console
$ docker pull clojure@sha256:7df7cd8457014ad8f22943513a5de257f5df3ce9bb09ae6af7213875c4163db7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:560af9cba381e02875c82508d124ae2cf8d563b1f62487704afaf636f24c2248
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.8 MB (225750528 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7d6e22ab8fd07cbf7f6abecbcf6efd16979b77943f8e3b60ddc2446a666104d`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:19 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:19:19 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:19:19 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:19:19 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:19:19 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:19:36 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:19:36 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:19:36 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:19:36 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:19:36 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f46e4fbba289168309644b923badb6116938b06c03c6f2eddf92582d9d99add`  
		Last Modified: Sat, 19 Dec 2026 03:20:29 GMT  
		Size: 93.6 MB (93649683 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d713e75c6a27e86f8102c8acfd3110b7de96c891fd97a107bd38f7174b920af`  
		Last Modified: Sat, 19 Dec 2026 03:20:29 GMT  
		Size: 82.6 MB (82595312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53700cbae54bb9f3b5df17234c580fd8dfd34ceceba3dc6485244c6038be1477`  
		Last Modified: Sat, 19 Dec 2026 03:20:26 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f36e0528f82b40724f09d5f39999e09d6282ade82b55eb3d10c32f430378122`  
		Last Modified: Sat, 19 Dec 2026 03:20:26 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:5ed29c2ff95b00788b43c22aa9aabaaa8fdb6acc638f2ed73621adfe1527c5f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7498927 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3fe0296ef90b8dfadd79b4672db69867935df1b1d2f70b74c043c999facab62e`

```dockerfile
```

-	Layers:
	-	`sha256:a7f1068ba45f64789892a9dbdad69eb38b981dcf0d1215bb9fdc4ce2510e145a`  
		Last Modified: Sat, 19 Dec 2026 03:20:26 GMT  
		Size: 7.5 MB (7483026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca50443029a0c530064295725c57486ac49609c42e9c83882dc5d4558596bb08`  
		Last Modified: Sat, 19 Dec 2026 03:20:25 GMT  
		Size: 15.9 KB (15901 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:cf3132f5dc489370eae1e6a44bbe506950855cdc054243dc0e103f585a2e38f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **224.9 MB (224947240 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4f5aa32916929938fddbb1fd35ba76ddc7f148c56e5d3adbe916b2674cb0cee`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:28:48 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:28:48 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:28:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:28:48 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:28:48 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:29:08 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:29:08 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:29:08 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:29:08 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:29:08 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27f408480f651f1a58ab3a9e065009bd3bd671fd81c16f13074d366febf12cac`  
		Last Modified: Sat, 19 Dec 2026 03:30:05 GMT  
		Size: 92.7 MB (92662995 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1adf48a45b49df9b9ff9c1dd2eb175991064a146bb3fad5211def502b3b5c4a`  
		Last Modified: Sat, 19 Dec 2026 03:30:05 GMT  
		Size: 82.4 MB (82414636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef1a06ded5ec16bf593026fe4c480b2eb9667da6802bba415d41a845ed25e6a8`  
		Last Modified: Sat, 19 Dec 2026 03:30:02 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdf675e1bccb9ffc8e6b7bc8be595cbd7878b38600ec3ec18f4395c19104e26d`  
		Last Modified: Sat, 19 Dec 2026 03:30:02 GMT  
		Size: 899.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:98e502067f9afd3f885880a9c820503a5a706a2b98c17817ebbf5c61e80fe62a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7505463 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dbc342513c58b30f5c46f7d1456be53035cae533f1076fde648decf0be231beb`

```dockerfile
```

-	Layers:
	-	`sha256:96fb39c1f40e5cdd50bcacc7e0aecca0c7a5e03de8fad04d1e1d937f3b03d7eb`  
		Last Modified: Sat, 19 Dec 2026 03:30:02 GMT  
		Size: 7.5 MB (7489444 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5ff04d83789e5d8cc6d84b0198f70505ea9692256ca9369392d596208b806397`  
		Last Modified: Sat, 19 Dec 2026 03:30:02 GMT  
		Size: 16.0 KB (16019 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:218528ed5dfa05b97f7c7f01a6721cb9612af78af362eb96c6296284dfb2ff64
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **237.0 MB (236973779 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddbefd228e8d7b57b2bac0730c72af5ddc605e61801ec6fdabd1652675f140e0`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 23:31:25 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 23:31:25 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 23:31:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 23:31:25 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 30 Nov 2026 23:31:25 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:53:23 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:53:23 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:53:24 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:53:24 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:53:24 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3dfaab97c45e6b54ea8a6415a22441f6782f5797f8416668d929d413ec35c16`  
		Last Modified: Mon, 30 Nov 2026 23:34:51 GMT  
		Size: 91.9 MB (91933321 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40312433ceaa85ebe2a5b8ad8bb0df95c8bca883c3659ce2b8f5aaead61abddc`  
		Last Modified: Mon, 07 Dec 2026 21:54:07 GMT  
		Size: 91.8 MB (91809072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:242baac5a1dd82e0155f16311398db921a198f40a74e315fab83048275e0704e`  
		Last Modified: Mon, 07 Dec 2026 21:54:04 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc0450b486c47479d00969e8eabddcb5bf6847c12b3bc658495616937c9bf11a`  
		Last Modified: Mon, 07 Dec 2026 21:54:04 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:088d2b160d10ac94077cca1df004cc94e53d9076a3104022ff6dc1a67ead2fcf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7442106 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5eec7b40dab2b4e37826e24f356c4eed4b5b1d3a58ac965dc2c1ae5ca0c57a34`

```dockerfile
```

-	Layers:
	-	`sha256:6c9790eede36e65c848c6bfe2c4e967e9032815eda5613e19efabd2113ec1331`  
		Last Modified: Mon, 07 Dec 2026 21:54:04 GMT  
		Size: 7.4 MB (7426157 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:da6afbce114ff3f68e55019de963e9c1e278f5410681b9df1f50da853dacfd5a`  
		Last Modified: Mon, 07 Dec 2026 21:54:04 GMT  
		Size: 15.9 KB (15949 bytes)  
		MIME: application/vnd.in-toto+json
