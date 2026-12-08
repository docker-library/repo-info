## `clojure:temurin-25-tools-deps-1.12.8.1686-trixie-slim`

```console
$ docker pull clojure@sha256:0da787b411fbd845eac08c158202fb00c0b4040ff90dac9ea0432e260335b725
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
$ docker pull clojure@sha256:34eb0d310fe91d362caa11e639310def12ae40b59bdee327b63f9288cf64d487
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.4 MB (194426819 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8405dfee1a52dab6fd23254748a51a1abbad0fead83fc543b93fc49cf7951a0e`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 07 Dec 2026 21:30:50 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:30:50 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:30:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:30:50 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:30:50 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:31:06 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:31:06 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:31:06 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:31:06 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:31:06 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7550bd5bf98696ecbb9cdf7dbd560092db65efec0114e8f6dad11feeabd3b1ef`  
		Last Modified: Mon, 07 Dec 2026 21:31:25 GMT  
		Size: 92.6 MB (92613953 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:563387e883ceb1a6daa7187a13f9300b3a691395b24c095e229ab520e03eae14`  
		Last Modified: Mon, 07 Dec 2026 21:31:26 GMT  
		Size: 72.0 MB (71969145 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2069834302df27982d0ebbfb82cf663a905f9aefcd5ca437b3d2dfc13cdb4b72`  
		Last Modified: Mon, 07 Dec 2026 21:31:22 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d342bea9c94bc964e92cef32b7cbf9356fa84da105404ad0353890f427dd58e2`  
		Last Modified: Mon, 07 Dec 2026 21:31:23 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:20be804b7c1b12aa358cb5b10efc1f628efa38f533627db185925bdfbd0bddf2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5246850 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0168b5f712bd56183cf68e0ec131dffdc3d61cbf7962547472a44eb55f13030c`

```dockerfile
```

-	Layers:
	-	`sha256:20c05c8dd6ef1addb96fa50ec15c60a126cc37ff669ad573e6231e34bbfa0eeb`  
		Last Modified: Mon, 07 Dec 2026 21:31:23 GMT  
		Size: 5.2 MB (5230203 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cd020d8020778179b92adc3d103bb8a11ebd10798458d0a80f6c46e817195c2c`  
		Last Modified: Mon, 07 Dec 2026 21:31:22 GMT  
		Size: 16.6 KB (16647 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.8.1686-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:20e1fa29fa13babffb3ed5db6a42ee1bd4a20c1749bf3fd95a1aefcfa82f26d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **193.9 MB (193898198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:960a1085041ee2f12c8c219dd67f4a2831fd7a7bc522ab9656d1144e259796a8`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 07 Dec 2026 21:30:51 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:30:51 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:30:51 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:30:51 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:30:51 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:31:09 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:31:09 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:31:09 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:31:09 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:31:09 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1b652eae2fcd79dcab62ab9053587837380c2cc24f8e872116a27edc8125292`  
		Last Modified: Mon, 07 Dec 2026 21:31:30 GMT  
		Size: 91.6 MB (91553896 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17841e15c312b4f0a50d53dd8e189eba43a002c7c371e20dfd0d849bf7ae2531`  
		Last Modified: Mon, 07 Dec 2026 21:31:30 GMT  
		Size: 72.1 MB (72144729 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06132f78e822be399dc833dc70dc16f853f14e5bc272af43e556a7f8abf84b0f`  
		Last Modified: Mon, 07 Dec 2026 21:31:27 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f00be3f2d88a0ba87ac439f2d982058161295c93c273a91dd3f3e6147e2a47e7`  
		Last Modified: Mon, 07 Dec 2026 21:31:27 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:075f6aba2cd17cd79aafd566b464ec24a40b01b766784f22e4252ccd24d23264
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5252774 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:12e4c7998f682fb94333f1afeee1187210e1285d11fefa6380d95039a9d0519e`

```dockerfile
```

-	Layers:
	-	`sha256:d18987d4f1c9806b4421c22d93f78221e5e800ffc38d1cf60f6fac6590c2c0e5`  
		Last Modified: Mon, 07 Dec 2026 21:31:27 GMT  
		Size: 5.2 MB (5235985 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d4f19802c5f4c92cfe8262ead23a2fad32faad9df26bdc394ff33a3e3e323e02`  
		Last Modified: Mon, 07 Dec 2026 21:31:27 GMT  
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
