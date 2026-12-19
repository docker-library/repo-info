## `clojure:temurin-25-tools-deps-1.12.8.1686-trixie-slim`

```console
$ docker pull clojure@sha256:8e0028a17d765ef1863693bae3f09b46e44b5c3a18f1a46fbd4477a03ba17d52
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-25-tools-deps-1.12.8.1686-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:2371c86b75f39f94bf223814f648f9954faa6e23716b30f9533aee89ada460dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **191.5 MB (191535789 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:190f580699816c5a04f32301de58a16f08efe1e6d400c299f43bf245597de2d7`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:18:04 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:18:04 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:18:04 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:18:04 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:18:04 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:18:20 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:18:20 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:18:20 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:18:20 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:18:20 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e849ff3011f71a86cf1af59d0f94089f346473bf46cedd4056c2113cad843978`  
		Last Modified: Sat, 19 Dec 2026 03:19:12 GMT  
		Size: 92.6 MB (92613943 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1063129453747c808a93936f3c000383dbf0811939f1a8fdb735865443379d57`  
		Last Modified: Sat, 19 Dec 2026 03:19:12 GMT  
		Size: 69.0 MB (68990493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3692ff944f4c3f899629ea1bb883c401c9c251c4a058d255bdd7f1a31d62bafb`  
		Last Modified: Sat, 19 Dec 2026 03:19:09 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4318469236bfb9e31d685aa81dffac48ab708b66994c03a5a655406543feee82`  
		Last Modified: Sat, 19 Dec 2026 03:19:09 GMT  
		Size: 894.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:706fcd589458f19f7f720e45d02d4a9c67ebf866cf733bd7cb93db437e1ce4ed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5290208 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b5d5b60fb5ecc6c3f9e5e472d493d7a3054206fdb39bbd3aa0bd723b29213ab`

```dockerfile
```

-	Layers:
	-	`sha256:f9fd7728f687d60ce665aed06e06ad7562eec3ba1d58cc71420f293424ccdb4a`  
		Last Modified: Sat, 19 Dec 2026 03:19:09 GMT  
		Size: 5.3 MB (5273562 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d7ba5c461a4be83e3624843471ff7bc953025a830633473137cf0fce83fd01e1`  
		Last Modified: Sat, 19 Dec 2026 03:19:09 GMT  
		Size: 16.6 KB (16646 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.8.1686-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:0a0dac5dc4134a5fa7aa76f5579bfd09572066a6291dc86cd253e5b43198bc10
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **190.6 MB (190649991 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:71f2834148a3926cb4ccfd072939b68e2ca8e62f795cd2b80530e808c5b71508`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:27:10 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:27:10 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:27:10 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:27:10 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:27:10 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:27:27 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:27:27 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:27:28 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:27:28 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:27:28 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5ec2cbf9c265dda7aa2a9e2c3e9e5535cbe1da290b965710a236f012ab630a5`  
		Last Modified: Sat, 19 Dec 2026 03:28:20 GMT  
		Size: 91.6 MB (91553896 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b365045c339434a8e56172ecacabeac719e1305edada31e606fe5384bcc2fb8`  
		Last Modified: Sat, 19 Dec 2026 03:28:19 GMT  
		Size: 68.8 MB (68810262 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1022331cda6f817c9e775b9d2cfadebbb4899344eb3230a4b4da5bac1b25a47`  
		Last Modified: Sat, 19 Dec 2026 03:28:17 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b587f307ce4b42cf0e7709581b2d792253c534302917232e62b6c74687a7fa6a`  
		Last Modified: Sat, 19 Dec 2026 03:28:16 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:c9c33c41d89eb742349fec348f4693027ca13b04e7856c93cde41205e145574c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5296161 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9fe5690f3450a2c926031e839e20225d6559183dbd28925aec7e8f850d771ffd`

```dockerfile
```

-	Layers:
	-	`sha256:a809433acc779270270b1569201d096d4284553cd33dd9fb11eacd3f5376db82`  
		Last Modified: Sat, 19 Dec 2026 03:28:17 GMT  
		Size: 5.3 MB (5279372 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:273a6b1d2e7a092ea5e1a371057f872e03b7f7719dc79f33e5d56ce4c589020a`  
		Last Modified: Sat, 19 Dec 2026 03:28:16 GMT  
		Size: 16.8 KB (16789 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.8.1686-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:63929e09c5a3079af69c92bf54fd71514ce19433bce7e897113614bcd8ccc6bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **201.4 MB (201400072 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9e86a478413910447b3fbb39e43b88b8fdd2230edd3670f2ca17d30701889356`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:25:50 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 08:25:50 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 08:25:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:25:50 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Wed, 02 Dec 2026 08:25:50 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:50:23 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:50:23 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:50:23 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:50:23 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:50:23 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3334fafbc70ce717a47f7bf04544e8782fb459bb67d06de6ac748b92f223855`  
		Last Modified: Wed, 02 Dec 2026 08:29:42 GMT  
		Size: 90.1 MB (90119598 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfde6682709c2ad25be8da9b1576c59832fdf31f1e58f63c271f0cef665f1c9d`  
		Last Modified: Mon, 07 Dec 2026 21:51:01 GMT  
		Size: 77.6 MB (77626293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcaecd0617efcfb62dc3fc02b862f72974486f5b9df975744e94a5794dfbc167`  
		Last Modified: Mon, 07 Dec 2026 21:50:59 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff1858a8bdbf83f04e6932096e7e40b1a8c397567a847ac25d1c4f416e3a51d6`  
		Last Modified: Mon, 07 Dec 2026 21:50:59 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:9704224c2e31d8b28f9313d2b02a40adc6bf20040d949076dcff3f48a3f19954
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5232744 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d6aa6b834a14f999cbb37d543ba46eefd86ccd47f47b6126b5261811860555a`

```dockerfile
```

-	Layers:
	-	`sha256:8e82c36842a9ddbb0a40afc8bdea022fa2df74986594c8e1f176591ef9fa21ce`  
		Last Modified: Mon, 07 Dec 2026 21:50:59 GMT  
		Size: 5.2 MB (5216037 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b831db50147551201237c6a5dd37717329b8eb27a105dd4498fba8c6ac94799`  
		Last Modified: Mon, 07 Dec 2026 21:50:59 GMT  
		Size: 16.7 KB (16707 bytes)  
		MIME: application/vnd.in-toto+json
