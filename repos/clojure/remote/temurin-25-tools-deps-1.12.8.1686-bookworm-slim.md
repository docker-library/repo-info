## `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm-slim`

```console
$ docker pull clojure@sha256:7ed4c4e37f215b4794aba82fadfdc60735ec1f8686bd6584463d3c55860f5786
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:d9296c9b66249ebefa7f9997b1846c7529d156b7319428d1f0041ad9dde0eafe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **187.4 MB (187379855 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bcc86e565f7fc856fa557cc1d81b38a42ef03174453570ec0f54085ca559d338`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:17:54 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:17:54 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:17:54 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:17:54 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:17:54 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:18:09 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:18:09 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:18:09 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:18:09 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:18:09 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdaaa32ae86627f8942407d884f5064dadd9fcb3a1b75b933327bfe9c0cf59d9`  
		Last Modified: Sat, 19 Dec 2026 03:19:06 GMT  
		Size: 92.6 MB (92613953 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df7727e1d1516d8679242cdfe49f72fff88008f4762ecc749d280e46af383817`  
		Last Modified: Sat, 19 Dec 2026 03:19:05 GMT  
		Size: 66.5 MB (66510577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01ac4d32b88d647fab69ebdfd8a9d482a741cde814e0505de251e9a4fa376aa2`  
		Last Modified: Sat, 19 Dec 2026 03:19:02 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50c0558929fc16616bc1feedc53070ebd5b94d23a86407556ddce7282febd6ca`  
		Last Modified: Sat, 19 Dec 2026 03:19:02 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:9634daf560d6f5914b1e537a0baf2e9de606e3e4c57a9af6948c59cf35f0bf7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5145864 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7614e9b9a65bcbaed81bcd79a45326458ee99974d6a303660a3f49d9079544f7`

```dockerfile
```

-	Layers:
	-	`sha256:2acd8464d972a5d2c5bf8aefe0aab7ea4cc79e2838f7a9a378973edeb2ec1245`  
		Last Modified: Sat, 19 Dec 2026 03:19:02 GMT  
		Size: 5.1 MB (5129186 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:41d8ab0f485709db1e2fd7edc6d69e9932491640ad279993feacf54abc225583`  
		Last Modified: Sat, 19 Dec 2026 03:19:02 GMT  
		Size: 16.7 KB (16678 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:9ad7705a0aa69985cc6e269c8e9b354535d0b92869bbeb38ecc1572e0d27ada4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **186.2 MB (186205566 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac492f2b7bf6ccc15bc4e1a6d7cb5d7d2b377ba51d015bad739dcc8c26769680`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:27:05 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:27:05 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:27:05 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:27:05 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:27:05 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:27:20 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:27:20 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:27:20 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:27:20 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:27:20 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ed8e269da2331b71dbd6206ec01d1b56e72e02b96c2af064bc9b7452de6666f`  
		Last Modified: Sat, 19 Dec 2026 03:28:13 GMT  
		Size: 91.6 MB (91553887 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac6a52de7e3c2ec74239ab512c5510504f5ab536792ab4bb0318b81c615be3d2`  
		Last Modified: Sat, 19 Dec 2026 03:28:13 GMT  
		Size: 66.5 MB (66496022 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c26dbc271b6bfe2f2146b27d50338cbb02a059595d23a1f8444e965fd5ab66b`  
		Last Modified: Sat, 19 Dec 2026 03:28:10 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:079d52fd118cd5131912b6693498706251b98d3cd01ea17c834ed01c063ffe31`  
		Last Modified: Sat, 19 Dec 2026 03:28:10 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:172206191ef293daa93833584ae2d7bb7f8c5232c8e95fac846908e3759d4bac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5151788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de394d57e84e07b1d232b4c4f2736964fa8107533d99211e2d4c7d8fc5c3e708`

```dockerfile
```

-	Layers:
	-	`sha256:96e2e6bc5587c379d935705682e365d080c1d1f602d65870763443046299ac6a`  
		Last Modified: Sat, 19 Dec 2026 03:28:10 GMT  
		Size: 5.1 MB (5134968 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:034ec49f29804f23338ad1260a568f0e6526f9c01db78e6c5265a667d444a214`  
		Last Modified: Sat, 19 Dec 2026 03:28:09 GMT  
		Size: 16.8 KB (16820 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:2e58e89906c42c5713fb670fdebf151d0716b1265c209e76b72108501efe273e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.5 MB (194549272 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78d2570337c5bbc8b3aa045077ae19765c199d548d067638683345b88f8371fa`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 08:22:21 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 08:22:21 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 08:22:21 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:22:21 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Wed, 02 Dec 2026 08:22:22 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:47:06 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:47:07 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:47:08 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:47:08 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:47:08 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:780246dd615b71be4a07075ee9dc64ffb6beb7f62e77135a2254adc63eac4740`  
		Last Modified: Wed, 02 Dec 2026 08:25:37 GMT  
		Size: 90.1 MB (90119605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:221689a9c26b96fc54da53339b60683fc0bfdf2f392abb0f090391285f4f2fda`  
		Last Modified: Mon, 07 Dec 2026 21:47:48 GMT  
		Size: 72.3 MB (72334622 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ceabe9683b626f0a07df43561ef181f0790e7d798122afe59c9bcd6723835e8`  
		Last Modified: Mon, 07 Dec 2026 21:47:45 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4aa07d5b6903d1f92d07e71bea86b766cc6065978915281a8adf06b3be49254a`  
		Last Modified: Mon, 07 Dec 2026 21:47:45 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:16f6ad1735a587e820b053d509e58b9c7e69057ab496b754dea06b2ce046279f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5089585 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2a1fd5aede08b04f483079442c76acd252bc055823fe2706033ed0b5b8733647`

```dockerfile
```

-	Layers:
	-	`sha256:cdd0e2dd560c09156a224b866e7bdff4272242f4751826d5167301bad861aa06`  
		Last Modified: Mon, 07 Dec 2026 21:47:46 GMT  
		Size: 5.1 MB (5072846 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eace11d2588eb6ee8c3cefb9d0556b1dde7baa10b452a79cb41c7af1b27ee56e`  
		Last Modified: Mon, 07 Dec 2026 21:47:45 GMT  
		Size: 16.7 KB (16739 bytes)  
		MIME: application/vnd.in-toto+json
