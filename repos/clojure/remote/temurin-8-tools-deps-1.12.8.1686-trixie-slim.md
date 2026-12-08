## `clojure:temurin-8-tools-deps-1.12.8.1686-trixie-slim`

```console
$ docker pull clojure@sha256:2ef0508d25a64299fdf320143a132b77133335add9b77fa67be8d3b0a1bc1bd5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-8-tools-deps-1.12.8.1686-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:d7b7bff3240cde959fa4e69a16068be5fd523763818562d9697546d0afa56029
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **157.0 MB (157022192 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ff52b3bb5a7243e92a58d2a079d65f94717c70f85f75ecdcce72364884bdea5`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 07 Dec 2026 21:28:46 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:28:46 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:28:46 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:28:46 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:28:46 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:29:02 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:29:02 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:29:02 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e3ca056670bd6e10b7a3a6853af71174843e9c173e563d441c0bf3b7889501d`  
		Last Modified: Mon, 07 Dec 2026 21:29:20 GMT  
		Size: 55.2 MB (55210255 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a47574a345eaae424c743103383a0068fec38e301d454054fc262f698eaa7199`  
		Last Modified: Mon, 07 Dec 2026 21:29:20 GMT  
		Size: 72.0 MB (71969112 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51ee05e0a0ad730b19a55f1213d7253828d2ed9440e4c5dffb3300c0b469373f`  
		Last Modified: Mon, 07 Dec 2026 21:29:17 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:260e59509636efb8566ce938d1f561b74a0c1ab7ca31022b3579b083db5b96a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5396855 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5679cff14c8aeff2eb528297e1edb8dec6bd8207befbf7a5f45ed7b8dd28971`

```dockerfile
```

-	Layers:
	-	`sha256:843c96db2f98d080bcc319c947050d489fb42a4b3f9a50a80dd53c7efbcdb17c`  
		Last Modified: Mon, 07 Dec 2026 21:29:18 GMT  
		Size: 5.4 MB (5382473 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5abddfcb3ef553e4bdad74847bc0d4a13bca371565cda5fef0afcf99c17156f2`  
		Last Modified: Mon, 07 Dec 2026 21:29:17 GMT  
		Size: 14.4 KB (14382 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1686-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:910610d19af8ef7b0937914053914cd508b93efb37921f481b8e41cb623d5f6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **156.7 MB (156650320 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48e68c2610449b122e542369febd23e6f0fe364865ec4912743b080f4f209767`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 07 Dec 2026 21:28:30 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:28:30 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:28:30 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:28:30 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:28:30 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:28:48 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:28:48 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:28:48 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd330696de760787a80a6fc64c689399bf6d25b0396d707a6fda58f67ca05622`  
		Last Modified: Mon, 07 Dec 2026 21:29:05 GMT  
		Size: 54.3 MB (54306550 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5ae771aafcdadc0a25cd33161b3b5404df4858ae59ba48f0845451bd1fcc5f5`  
		Last Modified: Mon, 07 Dec 2026 21:29:06 GMT  
		Size: 72.1 MB (72145092 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e93728ae9d0fbd09509b9422cc0d344fa352663219e7c1dc22f9b4452265ad24`  
		Last Modified: Mon, 07 Dec 2026 21:29:03 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:1987e302b272fadcb37f43062e48bdeefa71e23c7cac948bc3f2543aff1f5986
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5403434 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e5492ef17e7ea9c37140b755b9848d3d83058f9b7dca43d5a91aeb57c3bb560`

```dockerfile
```

-	Layers:
	-	`sha256:b71d8686fb5e794ec1082c8d660f4f2b68b565bb8d2e3a5e87748bee31018994`  
		Last Modified: Mon, 07 Dec 2026 21:29:03 GMT  
		Size: 5.4 MB (5388934 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:91cd1d811e6c2c704d8fc8d5eee171b59e6c93e160e0b833a563be54fb64c888`  
		Last Modified: Mon, 07 Dec 2026 21:29:03 GMT  
		Size: 14.5 KB (14500 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1686-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:d3e271ddf6ca7dbdd5fc1f72e3b064cc2bce565d8ccb2b56e4e97aba710ae0d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **164.0 MB (163985923 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e381b24c2769ee8f028e9c561dda0f191f80456d4548cdd1d566f7425c20e98f`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:42:28 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:42:28 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:42:28 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:42:28 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 30 Nov 2026 20:42:29 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:32:31 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:32:32 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:32:32 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52e029c1402abde0045a81ba06efb0bc13423c0c89a024e3590def8403dd919b`  
		Last Modified: Mon, 30 Nov 2026 20:44:11 GMT  
		Size: 52.7 MB (52706483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0d320828ef999f4bf814363800481d95517b041f8a35bf626c34eac27498c38`  
		Last Modified: Mon, 07 Dec 2026 21:33:09 GMT  
		Size: 77.6 MB (77626160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcb02554d4c35abb7278860deed67c047505d2f41564ce45ec80d816035d85d6`  
		Last Modified: Mon, 07 Dec 2026 21:33:07 GMT  
		Size: 609.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:29b2631792ff38c570881b6dc168c5c5f8a1b7f052a4889592ca4a6e3918d5e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5401869 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:17be403000cef3357d51b010e1dab6cb4df8b28785bdf8d1cb737403348c13f2`

```dockerfile
```

-	Layers:
	-	`sha256:29561705844dbefd36e9f464bfb14cc6438dcea20eda5bac4068499c62ae509e`  
		Last Modified: Mon, 07 Dec 2026 21:33:07 GMT  
		Size: 5.4 MB (5387439 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:41a352d0f507d69050c09b075fa59203e6483f55da4fe80d66833f0546a47508`  
		Last Modified: Mon, 07 Dec 2026 21:33:07 GMT  
		Size: 14.4 KB (14430 bytes)  
		MIME: application/vnd.in-toto+json
