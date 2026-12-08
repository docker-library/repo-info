## `clojure:temurin-17-tools-deps-1.12.8.1686-trixie-slim`

```console
$ docker pull clojure@sha256:ecb38a02714a61835f512dcc0e2e94c9a2121eb8fca24ee48c34952237ddedd7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:b798cc3d840be164833fac8daefd6f9f03a436146c2c1cf9d7c0439aad78d7e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **247.9 MB (247927046 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a00161a6eb8255ffb0dae2729bf8565b34d0fa7bcd351f8b51cb99e23a42677d`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 07 Dec 2026 21:29:53 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:29:53 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:29:53 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:29:53 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:29:53 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:30:11 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:30:12 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:30:12 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:30:12 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:30:12 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b65096df942268f19a8cff0b1c80d800c669e26d5e4e8b72062a47a19c2168e5`  
		Last Modified: Mon, 07 Dec 2026 21:30:35 GMT  
		Size: 146.1 MB (146114246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14e877e09444fe6e41d2b6ff482d0ea44c30cea58fdfe893d04b781ba862a64d`  
		Last Modified: Mon, 07 Dec 2026 21:30:33 GMT  
		Size: 72.0 MB (71969078 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9692225e440e700a604946e09ee3874bd8e91b07fe9997e800b2be08e517022f`  
		Last Modified: Mon, 07 Dec 2026 21:30:30 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90ef503f4d19249a4921e6cde05b82986648fb5236138930d4120b5d25e9ddc6`  
		Last Modified: Mon, 07 Dec 2026 21:30:30 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:e542fd4de044d09be29a5d94fe39332aa4f967f499502b1159146bec118a4a57
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5278085 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7eeb513c53cff7e0639a749e80b8b2972a55ff918e15c20a885c8599b16f838`

```dockerfile
```

-	Layers:
	-	`sha256:40487357578801c160f65d7d895047765b8e85afb8a9018c73a7271ebf536f82`  
		Last Modified: Mon, 07 Dec 2026 21:30:30 GMT  
		Size: 5.3 MB (5262119 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:45dc17ed2aeeef397845abb2fa411c7a5fc290320f64df10416afccbc6915d31`  
		Last Modified: Mon, 07 Dec 2026 21:30:30 GMT  
		Size: 16.0 KB (15966 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:b2e236c521f829b6f41f258c2377144b6551a2691ef1d0a06c8f606efb760c76
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **247.3 MB (247339190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61fa5d4a81f544746b111c9f0d4dc02045679ea5b65320266d1857d3f20cc2b6`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 07 Dec 2026 21:29:49 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:29:49 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:29:49 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:29:49 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:29:49 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:30:06 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:30:06 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:30:06 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:30:06 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:30:06 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ac77161e5196e89bac00484a53f66488393c1fe753714f65484e6b14af00d30`  
		Last Modified: Mon, 07 Dec 2026 21:30:28 GMT  
		Size: 145.0 MB (144994587 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8774c2224f1d1c8373cd616151b92dd1bf23f54cb8ea161f4a78e78d173e4ebb`  
		Last Modified: Mon, 07 Dec 2026 21:30:27 GMT  
		Size: 72.1 MB (72145028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d9470a1b2d46b6cb152f3cf3ead0f9bb603df0a8dcc56f6f49bcd9969ae6202`  
		Last Modified: Mon, 07 Dec 2026 21:30:24 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f2ecc563dbecd18edb96046e6f0a96f4346f321a16d28beba1ee4c13419f794`  
		Last Modified: Mon, 07 Dec 2026 21:30:24 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:e674db925c8204bcdce8f0f783296e7f8f534dfe1c4dad92da9bd7e55183411e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5283964 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a29da94885aef8dfd3c3440e3dd36eaa922b730baad77b92c4d66e45de88a7bd`

```dockerfile
```

-	Layers:
	-	`sha256:2caa83ea57634d3a47a247e9c508d574684bc02544039a53a8c1dbe123895a87`  
		Last Modified: Mon, 07 Dec 2026 21:30:25 GMT  
		Size: 5.3 MB (5267880 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:53dde7b403a66419fa8fa6412ae5507c31fe7f589d0af7e52fa842c1d286920f`  
		Last Modified: Mon, 07 Dec 2026 21:30:24 GMT  
		Size: 16.1 KB (16084 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:02822799afa8c19dc0cac64766a6d24fa9eae4d2fd7d4afd4f5f4579c2590093
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **256.2 MB (256173645 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:23a1ba9919d09e409c438210d0148c87cca5b1172f067461fd0229a18c248f55`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:11:24 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 08:11:24 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 08:11:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:11:24 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Wed, 02 Dec 2026 08:11:24 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:41:07 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:41:09 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:41:10 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:41:10 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:41:10 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfd9e512cbac89139b40af12c2a5e0d553287b270deb27df0f1b9c8b146fd633`  
		Last Modified: Wed, 02 Dec 2026 08:15:00 GMT  
		Size: 144.9 MB (144893073 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c555f96b2ea47e175a0566866423ba2eabab07581ed53294b71ac29e27ff7298`  
		Last Modified: Mon, 07 Dec 2026 21:41:50 GMT  
		Size: 77.6 MB (77626396 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2259b17ca9cd1884362b5ed77af6fbe9738927e55d2ada9678de5f98a9a68781`  
		Last Modified: Mon, 07 Dec 2026 21:41:48 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac733b22fa9fcf11894dd7738447aeeb6e2cd2070d77fbc172acf80d52b20009`  
		Last Modified: Mon, 07 Dec 2026 21:41:48 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:8551a45ba130ca1a0e11b44f194b60091d168c6e01522bb6f20d679baadc5105
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5281258 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:42670aa6dda1e71940786702ba9d68cac5bc14dc25d12d7ef80792f375767a41`

```dockerfile
```

-	Layers:
	-	`sha256:5d4788429ab203a47c091141cf3324f1c2730a27dddb0d4d1dde0cc80adb444f`  
		Last Modified: Mon, 07 Dec 2026 21:41:48 GMT  
		Size: 5.3 MB (5265244 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fd77cd04b9583e02c46bbbd4bfb74d1d17838a098526b7a5902f193ca6d682bc`  
		Last Modified: Mon, 07 Dec 2026 21:41:48 GMT  
		Size: 16.0 KB (16014 bytes)  
		MIME: application/vnd.in-toto+json
