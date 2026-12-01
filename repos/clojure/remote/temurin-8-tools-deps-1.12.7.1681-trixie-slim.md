## `clojure:temurin-8-tools-deps-1.12.7.1681-trixie-slim`

```console
$ docker pull clojure@sha256:3d9ba473b6d200b2c04e952ad01584e0f3514d4bee59bca25e337799216a7321
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-8-tools-deps-1.12.7.1681-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:3c6773046a46a56acd61fff93bfbf57833ad6197539700b3ad2b1a63091951b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **154.0 MB (154042938 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79d87ea6e495f2d4d08a0fb6f6dead21067811b4b2d3c768556db5b861d629cc`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 19:51:53 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:51:53 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 19:51:53 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:51:53 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 19:51:53 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 19:52:09 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 19:52:09 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 19:52:09 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8402ba25d3e7da5d5697e4b935204d3bcf021bba7e3e1c7db4df393a01a1ea7`  
		Last Modified: Mon, 30 Nov 2026 19:52:27 GMT  
		Size: 55.2 MB (55210261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d86b117ede344e428214132f53518f49d76f49c8ca464399cae4ab953ff679d`  
		Last Modified: Mon, 30 Nov 2026 19:52:27 GMT  
		Size: 69.0 MB (68989852 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:552b2b561b87b39022f98247fbf5a4941550f92b9da98428ef9b835aa9b1a895`  
		Last Modified: Mon, 30 Nov 2026 19:52:23 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:a64329e77a8e2731f2389d85cde5ef76d6e88d6614baec0f11f8bff7208ca821
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5396849 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2ad2d3a31f0fe0d46086c36323c2aa1fdbe2ff7afec353cf706ade2b74e31757`

```dockerfile
```

-	Layers:
	-	`sha256:e11a74581ed992d6e6e94921fa420ad3f4adfa3c231ad764d0ce7db1bf25f204`  
		Last Modified: Mon, 30 Nov 2026 19:52:23 GMT  
		Size: 5.4 MB (5382467 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e363fafcc462dce25515aef9b9163aeb9e3917d9314c4e39923f49ef7cd05da4`  
		Last Modified: Mon, 30 Nov 2026 19:52:23 GMT  
		Size: 14.4 KB (14382 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.7.1681-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:6a7e30e15ca552312ec7de6bcbfccce073923d0d688b6b8251adb16f29743195
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **153.3 MB (153313088 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0161e8602f689d4eda07ebd73afd69d0b7356a702e8f71e4bb77f1ac076fb81a`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:04:17 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:04:17 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:04:17 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:04:17 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:04:17 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:04:35 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:04:35 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:04:35 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83c57a38dfb28e65e0a3ea0f0a9c02e8583e3d1d0f79b31b49cc6ebf1c31055c`  
		Last Modified: Mon, 30 Nov 2026 20:04:53 GMT  
		Size: 54.3 MB (54306553 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21c2c86e241956c921a8f981833467cd78b8ac19239e767a2cf29d50ea881459`  
		Last Modified: Mon, 30 Nov 2026 20:04:54 GMT  
		Size: 68.8 MB (68807857 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d001736942d8c90ee79f7628063bc86ea8ca7801d5d47520dd9ac40f0f67a57`  
		Last Modified: Mon, 30 Nov 2026 20:04:51 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:19402a04ff616fd34d4db0c4813bcf448e6474017f82f8cae692215f8b0d4edf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5403428 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c8e5938337ffd69dbfcf31fd9528e58a3f1d7722b1a2246e24796c0484f83c4`

```dockerfile
```

-	Layers:
	-	`sha256:c16df2eabb8b006f13b30f9ff6f3ba3683766fd3be98de0fd3b495283f447eee`  
		Last Modified: Mon, 30 Nov 2026 20:04:51 GMT  
		Size: 5.4 MB (5388928 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:be6bbec4e8fdd03dbb2da714a514b791a5462d976931e15a2b55f74d94aada6d`  
		Last Modified: Mon, 30 Nov 2026 20:04:50 GMT  
		Size: 14.5 KB (14500 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.7.1681-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:1de2670389c7602d516794d08e80a6bed9d0ab1213eef1d827b4829bf6dfa78e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **160.8 MB (160770362 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11f9eb2e1b4aa66bd85bfa5abe78374c261a443126496bfeb96e4f409fa5acd5`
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
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:42:29 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:43:23 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:43:23 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:43:23 GMT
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
	-	`sha256:2d90a9ddb1409c7ec92dc93659835402a669d748f40a7ea38cd8d44005c4fdcc`  
		Last Modified: Mon, 30 Nov 2026 20:44:11 GMT  
		Size: 74.4 MB (74410594 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83aff790e8589250029fb64d53a9abd30d9ee5ffa8859b9a0e5d0d76714c6dc4`  
		Last Modified: Mon, 30 Nov 2026 20:44:08 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:39c17cde98cc5c3754cce45cc69fb3e6aecf0b37c26089094ba9bf6a7e4178cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5401863 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32fb5550450b1323c9513bef334d2f19cfec46c209a719e2d5bf52abb5beb579`

```dockerfile
```

-	Layers:
	-	`sha256:57dbf02c6fcde85681917b198549802f54ddac6b4733c893236ce7d405a40faf`  
		Last Modified: Mon, 30 Nov 2026 20:44:09 GMT  
		Size: 5.4 MB (5387433 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f1583a9f8ad8bb36b9d5c206641482badcbec3f129b1688a3c47eba6eed6b01`  
		Last Modified: Mon, 30 Nov 2026 20:44:08 GMT  
		Size: 14.4 KB (14430 bytes)  
		MIME: application/vnd.in-toto+json
