## `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm-slim`

```console
$ docker pull clojure@sha256:7fefbcaecd677eb09d9029267d2a02a898be01f8366ebbe18a94209d37dfe03e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:7c2cc54b7125b6a91bd90e8e8a18e246e02cb839ed57db552b51d967defb5b03
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.9 MB (240874222 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bdcb4769bcc2b51e97c44bcdaf4458669d3192e4cf9fc1aa967e944898e607c6`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 07 Dec 2026 21:29:42 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:29:42 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:29:42 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:29:42 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:29:42 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:29:57 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:29:57 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:29:57 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:29:57 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:29:57 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41d861bffe99c509cbfa7516ee0919119a70e0acc1721c4913bbafd4589b8e06`  
		Last Modified: Mon, 07 Dec 2026 21:30:19 GMT  
		Size: 146.1 MB (146114286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccac00a2f17fdc94bf2299310c4e753d6472fdd74cef10d5469d208dbf30874b`  
		Last Modified: Mon, 07 Dec 2026 21:30:17 GMT  
		Size: 66.5 MB (66510437 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7953b5cd42aafa233e9e1d5cd7107d67472090e03608738465dc1e07ec996bf`  
		Last Modified: Mon, 07 Dec 2026 21:30:15 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:905e632a8bf2b3d84b38a6deea63ab8f1acb85b658f8dfbee58547314d9a90af`  
		Last Modified: Mon, 07 Dec 2026 21:30:15 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:4ea15f73d88b4ea28e776b0c9f6c21ab9bd93b3a9fef3bb36ac97496ef863acd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5134123 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70e9065503dcce67a9d72e7daec6b86b163b30658487f4384d92aafbc6e64e1e`

```dockerfile
```

-	Layers:
	-	`sha256:d494b3d128b9c2c553c2f42c96c8f6cbe79564a2fe3551f8af029f9046c3cc51`  
		Last Modified: Mon, 07 Dec 2026 21:30:15 GMT  
		Size: 5.1 MB (5118133 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1d84f7f0481ce95128f7e5d49199ea4a4c362d45015271215eb10caf70ca56a0`  
		Last Modified: Mon, 07 Dec 2026 21:30:14 GMT  
		Size: 16.0 KB (15990 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:c6b6ee31cff8b1c5f8ce39a7f113dec1178f592758cce96b3e19f14a3db21c85
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **239.6 MB (239636375 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b8d65f2ba23e70b6c656c21cdf20fc7062af5324db7bed5302170fe2f2cb5cbe`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 07 Dec 2026 21:29:27 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:29:27 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:29:27 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:29:27 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:29:27 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:29:41 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:29:41 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:29:41 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:29:41 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:29:41 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95cf446c1e9c21b149d81a243af126184d1e2f0af62e361ffe57bb8a3375a215`  
		Last Modified: Mon, 07 Dec 2026 21:30:03 GMT  
		Size: 145.0 MB (144994587 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6262e60be5d7a331bc9111f3a5a275cf7b4a6db1b5e94b66e735b1a75473c9e2`  
		Last Modified: Mon, 07 Dec 2026 21:30:01 GMT  
		Size: 66.5 MB (66495941 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf74954c79763c971a1b5116ea3c1728e17450b4fefede39343dfe43461e62b1`  
		Last Modified: Mon, 07 Dec 2026 21:29:59 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6764da63fd2cf59760c19fcdb695df94684c31e22fc085c8bfda7299a76fdc0a`  
		Last Modified: Mon, 07 Dec 2026 21:29:59 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:2b23b4627ced05177c7d12c0662028a82bce25ca6cf816c6d9171cb91924456d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5140002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:299502360c25ae2f49318abbe98f04fa041b0eb9883719938c4149e87a07fd6b`

```dockerfile
```

-	Layers:
	-	`sha256:fdb2457c0797ee7ac7ae6c1e5dbc0ee5c46a5959a5ce3b90c4ee7424106a6ed8`  
		Last Modified: Mon, 07 Dec 2026 21:29:59 GMT  
		Size: 5.1 MB (5123894 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7fb22cc21088d1e791ba390e1b46575ea5c8f647170b8f83df919c5549003cb7`  
		Last Modified: Mon, 07 Dec 2026 21:29:59 GMT  
		Size: 16.1 KB (16108 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:104a53077d8f9aa8912e3a742aaafb93b668a3e3bc8ef8f0ba12eaee833c625a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **249.3 MB (249322474 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6dd4ec82d3d8f3dd4dbbaea66428e2d6064f0379e4267e2d724db940ef661391`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 08:05:53 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 08:05:53 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 08:05:53 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:05:53 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Wed, 02 Dec 2026 08:05:53 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:38:14 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:38:14 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:38:14 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:38:14 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:38:14 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdfc66d53e448c1b9783176c3267003d741c89c1235ff0fa6e07724eb3a0f8c8`  
		Last Modified: Wed, 02 Dec 2026 08:08:54 GMT  
		Size: 144.9 MB (144893073 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ecdabc0dde5386d8f31db0679129038088d3bad88a700353e104ec3208398473`  
		Last Modified: Mon, 07 Dec 2026 21:38:54 GMT  
		Size: 72.3 MB (72334354 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fcb6762ff5b58ea5a53b4a0881b84c91db383e74953068cf935862bd7141b4e`  
		Last Modified: Mon, 07 Dec 2026 21:38:52 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c8bc0218ea6ee8f42aed3615f31a8bb78e26e374251d10f53cc647c6af5172a`  
		Last Modified: Mon, 07 Dec 2026 21:38:52 GMT  
		Size: 899.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:83d07661a857bbe35d350a4eba28a5ca4d5fa8e2dc33408a61b325b1029abd78
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5138082 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:71b0492f2847a3440a43c74dd6df6e5c7102a843ab250ecdd0f278347efd158c`

```dockerfile
```

-	Layers:
	-	`sha256:8b1152f11152ecf07f02c24c50b40be998c4ab904716f248140371d3763beeb6`  
		Last Modified: Mon, 07 Dec 2026 21:38:52 GMT  
		Size: 5.1 MB (5122045 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ffed3e2df9a5ce9c6ee4efc30c176c1c8d4bdbdacf9d5deffb30314a4d75c803`  
		Last Modified: Mon, 07 Dec 2026 21:38:52 GMT  
		Size: 16.0 KB (16037 bytes)  
		MIME: application/vnd.in-toto+json
