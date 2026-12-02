## `clojure:temurin-27-tools-deps-1.12.7.1681-trixie-slim`

```console
$ docker pull clojure@sha256:9a09ee68ccb104cf8f87f8002ae0f045916bb23d2ebb0de8cb7798fb7f848abc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:ef97e19b1813e4dad844aef661675371a8b90e3b7344e67fb24da91af4ba2009
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **192.5 MB (192483083 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:49e98f4388c8a6a7fbd5916f6e9345cedc0ba5db99c4919a94c2bbd8ee277ae1`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:36:38 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:36:38 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:36:38 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:36:38 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:36:38 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:36:54 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:36:54 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:36:54 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:36:54 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:36:54 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:755b3fd8060fc27d25248671b379638ec448fbc5ce903f37eb60128778d15d97`  
		Last Modified: Wed, 02 Dec 2026 06:37:16 GMT  
		Size: 93.6 MB (93649645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab2d3aabc0f120d9561f0ea18a06dfeff6cfa807c18f4efb5e4d193a262c323c`  
		Last Modified: Wed, 02 Dec 2026 06:37:16 GMT  
		Size: 69.0 MB (68989713 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d58595294c516e8b176e5a6a00090ffd1d351330118be0d0c0b034bdd887d31`  
		Last Modified: Wed, 02 Dec 2026 06:37:13 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d6b0af694332c5c445a18b80e2789f0c51fede985f3ea0e3af227abcc0b8461`  
		Last Modified: Wed, 02 Dec 2026 06:37:13 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:1fb7764cb2444e492744230fb5f430e6253241255d0a03409465084f906b8b43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5241718 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a71e73f9269d1956a36740433b9ddcc3e198653d94d22eefde1492d323bb1f9`

```dockerfile
```

-	Layers:
	-	`sha256:16e8d5b7e681345f54be322cf21db39e471f971c085981eb5f627baf1957f0c4`  
		Last Modified: Wed, 02 Dec 2026 06:37:13 GMT  
		Size: 5.2 MB (5225759 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c4fb596dca92c73389ff0a13c4eb247325e71f77194bc6d0c5abc138797bc2ac`  
		Last Modified: Wed, 02 Dec 2026 06:37:12 GMT  
		Size: 16.0 KB (15959 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:d0279a90305b3be1778f7999ba371ae4777bbbf6782ef21795c68103e58df8b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **191.7 MB (191670281 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:384c0a4f3c69286b9d3c66299e6c9eac06f1972410cd85149e0b075d9990b70c`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:37:27 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:37:27 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:37:27 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:37:27 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:37:27 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:37:46 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:37:46 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:37:47 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:37:47 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:37:47 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0592e58d615f727d85e95e99647e814e944014c8b121efdfbf7ae3fc4ef875b0`  
		Last Modified: Wed, 02 Dec 2026 06:38:14 GMT  
		Size: 92.7 MB (92662996 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fa483c27d4d4b237cf650c48e4edf29fbfd2521230368c79e9d97e230c092d7`  
		Last Modified: Wed, 02 Dec 2026 06:38:14 GMT  
		Size: 68.8 MB (68807714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2de8afa87131ce1123327d2995d457bee5a04fa0f9c5d5a4d996bc6ef4188752`  
		Last Modified: Wed, 02 Dec 2026 06:38:10 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b93a4be7de91ae971d58d43094a82679c8e7d49d59275d3e2bab6f7462a00cc`  
		Last Modified: Wed, 02 Dec 2026 06:38:10 GMT  
		Size: 894.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:1d7c8bf5d9cf8064876b1dd90f93292fa1d4afce49fc60ed0a22313259fc07b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5247594 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e0e57cbd65a8c480c126d8d3dc65d9cb2395a6d94b1ed6b159c09c7cd732e9e`

```dockerfile
```

-	Layers:
	-	`sha256:12d3b18adb30ee27895264c7fb3d874328fef4d440c7cfa1eb46115ffe134d6c`  
		Last Modified: Wed, 02 Dec 2026 06:38:11 GMT  
		Size: 5.2 MB (5231517 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3a03ed364b7e53bdbf9b38cfd7f5e82a999cab93c0c56b283a369f51d4c4f34c`  
		Last Modified: Wed, 02 Dec 2026 06:38:10 GMT  
		Size: 16.1 KB (16077 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:dbd632145fb571d2a314fa6043e7c8250e99137c0f55890280622def20d92fed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.0 MB (199998255 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd2341109af36907352f99912a6e052745319cf29888146cfccef4285901cd26`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 23:35:06 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 23:35:06 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 23:35:06 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 23:35:06 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 23:35:06 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:45:39 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 23:45:41 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 23:45:41 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:45:41 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:45:41 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db4eeb4d5ba4fcd11281129df60326fc55fc21b6942a21ce86a014ccf122bf19`  
		Last Modified: Mon, 30 Nov 2026 23:38:26 GMT  
		Size: 91.9 MB (91933300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:810f0e4286c23ba00c2a47298b3347d6aeec143b320e433c113a8d7a2d6c23d9`  
		Last Modified: Mon, 30 Nov 2026 23:46:17 GMT  
		Size: 74.4 MB (74410779 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:580675fe0b96d03fcca8cc6f83d5a30dec8c6cc47a2010ca4a1a79269892a651`  
		Last Modified: Mon, 30 Nov 2026 23:46:15 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e821ffa26279708fb4c7755b5950cffaa038f76c10ea661bd09f1c70e47cc4b`  
		Last Modified: Mon, 30 Nov 2026 23:46:15 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:c57db17d0f84858e4f6cd165099318883ae507e57df0d5bd14f84c932ba529bc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5228211 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:288352360b341ae51fae9637be829858fcc3f9013375f33074ce465eb5b7a0b6`

```dockerfile
```

-	Layers:
	-	`sha256:15eb923645531399de4b79d3cdd3c39d25830184a814c5ec6f7c874f3c03a392`  
		Last Modified: Wed, 02 Dec 2026 08:39:00 GMT  
		Size: 5.2 MB (5212205 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0a21cf0aa6de7e29db3fc3cf8ed78ae364558c748e91a9d7d1e48be479960209`  
		Last Modified: Wed, 02 Dec 2026 08:39:00 GMT  
		Size: 16.0 KB (16006 bytes)  
		MIME: application/vnd.in-toto+json
