## `clojure:temurin-11-tools-deps-1.12.7.1681-trixie-slim`

```console
$ docker pull clojure@sha256:62a841a0aa7f6554330450a918653872c8f3ebd32c8f40b0b1624aa48ec05baa
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-tools-deps-1.12.7.1681-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:298a4be60450002b50767d85d424baba98c39b9902d60944294134d015aab91b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.8 MB (244778196 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5524edf19e43695fd4bb2f67b3d1860f073d46109ea3afb4e7766b37c631185`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:12:01 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:12:01 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:12:01 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:12:01 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:12:01 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:12:18 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:12:18 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:12:18 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11475d76c8c0d79d7842efe0a3a91b84a8cd23655d2fb8ee424cd8549cfecf00`  
		Last Modified: Mon, 30 Nov 2026 20:12:40 GMT  
		Size: 145.9 MB (145945551 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e8bdb16b9b555806118b6bb8f4ec90eb26f7d002c076e50c61da138cd81a575`  
		Last Modified: Mon, 30 Nov 2026 20:12:39 GMT  
		Size: 69.0 MB (68989821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7536f9576cbca94e091e33d41ac85483980f03d2452d3c9f1109a4c6e4f7cfcf`  
		Last Modified: Mon, 30 Nov 2026 20:12:36 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:3ef238335338703f0596aecf43d68eefc52caa358fcd3a181142def9fc59f2b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5296026 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18ee423c1cafb0b1a6cdc1088e5867fc397a10e88a743636ca4abdbb11073d1d`

```dockerfile
```

-	Layers:
	-	`sha256:5f74590d2d296adefc4e3f629ef009f17e458746915034f12410772104214ee0`  
		Last Modified: Mon, 30 Nov 2026 20:12:36 GMT  
		Size: 5.3 MB (5281629 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d65f0cb734649f0e17f85712e73956d6c9916d166bd13c0e32d68d38913e501f`  
		Last Modified: Mon, 30 Nov 2026 20:12:36 GMT  
		Size: 14.4 KB (14397 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.7.1681-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:0c0b844143259e4ff3d5348f280d15df81664e44e42dd44ae072bd8e3937de2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **241.7 MB (241670324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:657fbe41cc17430a3d2be20c8b754b58268fca1341f36646a012de2875585537`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:05:53 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:05:53 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:05:53 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:05:53 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:05:53 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:06:12 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:06:12 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:06:12 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ca0277ab6e26b83a89564484097381182ad731e3fcb255f8aa13d63ee76cda7`  
		Last Modified: Mon, 30 Nov 2026 20:06:34 GMT  
		Size: 142.7 MB (142663880 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9d7e36f67d47e9d2dd489fd1743717735464de6e1cbe8833cf03200b68311c7`  
		Last Modified: Mon, 30 Nov 2026 20:06:33 GMT  
		Size: 68.8 MB (68807765 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:861d72e7e3d16c81d0f2bf56eaa260aeb6dcaf90b3530f7d3d3930983db1c1a7`  
		Last Modified: Mon, 30 Nov 2026 20:06:30 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:6baa0583cbc9bb063869e78fa1aa6efdc5204cd3b51a9fa012f95065e10a3fc4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5302523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32ced47a038c7305de2f8b83e3234889abeae60c2ac834bb6a3d28d6b9556881`

```dockerfile
```

-	Layers:
	-	`sha256:0211daf8af15ba763d66e1223127a54cb3f2475833d086e84f18011c0b2a6043`  
		Last Modified: Mon, 30 Nov 2026 20:06:30 GMT  
		Size: 5.3 MB (5288008 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c66da519888a4c70bbf35763d1f6369c590db045931d34be5c1d3557397820fb`  
		Last Modified: Mon, 30 Nov 2026 20:06:30 GMT  
		Size: 14.5 KB (14515 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.7.1681-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:33aeaad533513cd926aa4ce64b72337cdd8486f429f866ad07b84cb6e7c2ba48
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.4 MB (240380182 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e7c4ecdc08b288f44d3c164ecac5ed5aed9bd650a239eed7fc6523da0996fd2`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:52:15 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:52:15 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:52:15 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:52:15 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:52:15 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:59:56 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:59:57 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:59:57 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:813df1bd343e278854f00bb36085daf167a513f19ca3ce523a67ebdc0b90b27b`  
		Last Modified: Mon, 30 Nov 2026 20:56:08 GMT  
		Size: 132.3 MB (132316290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af3fa10f100a5375e6fb0c93e2a3ed95c32400ea1a687c253b01a6135f69f5e8`  
		Last Modified: Mon, 30 Nov 2026 21:00:34 GMT  
		Size: 74.4 MB (74410608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ac8050669c2c9b7b5fa45b63f6fa886b72b758c799b34df7857a545bd2d8ad3`  
		Last Modified: Mon, 30 Nov 2026 21:00:32 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:e043da231269b65c90108f6eac74d5c04ae07137039532b26df77b40c2ad90d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5298583 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eccaf2ccf025f5286665e9156b5102bbab62042837da79ff44168f8a97bf7b59`

```dockerfile
```

-	Layers:
	-	`sha256:2aa3739cdc0ffd172bbed18490dcc3413e249e45763daeac0d8910fccb8a13a6`  
		Last Modified: Mon, 30 Nov 2026 21:00:32 GMT  
		Size: 5.3 MB (5284139 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3af1f923a4e1b32afb057e7dd100efa0e612a83008d0cb7f5aafb364001179f7`  
		Last Modified: Mon, 30 Nov 2026 21:00:32 GMT  
		Size: 14.4 KB (14444 bytes)  
		MIME: application/vnd.in-toto+json
