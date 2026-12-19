## `clojure:temurin-8-tools-deps-1.12.8.1686-trixie-slim`

```console
$ docker pull clojure@sha256:00a5435c26b9dc19be7f4224a6998b4b96380ab5f6ba17b2a4e0974ec594137f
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
$ docker pull clojure@sha256:4dbec929d4088784c7df811c075abc02e715f399ed414f0a269d0b04075797f8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **154.1 MB (154130929 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d363281e26e6b3031edcb536ba5d42bc7b2017b66cc0dae4fa960f5aced3207b`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:11:48 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:11:48 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:11:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:11:48 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:11:48 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:12:05 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:12:05 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:12:05 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:343296b6347bc172983930f2f6040bc5a7b9b2df7b5b4eb8acf602384298f241`  
		Last Modified: Sat, 19 Dec 2026 03:12:53 GMT  
		Size: 55.2 MB (55210262 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f57714acb8e90f0e2f8d066e3144060dc51c405e651319dde1f5f346c6b7a1f6`  
		Last Modified: Sat, 19 Dec 2026 03:12:53 GMT  
		Size: 69.0 MB (68990208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94fa76a27489592dd7855702e21f6d870f1c64f76b25ba9941f75dff588ec9b5`  
		Last Modified: Sat, 19 Dec 2026 03:12:50 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:b2692568f710dc94c20c8c766a3dc93411556cd16c092449f420f09ca0e08ec3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5450848 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dcc2ed063fc92471c3ced764e76e40862c015781306f929808230797c36fd91f`

```dockerfile
```

-	Layers:
	-	`sha256:d4af0174da3aa17c9bdde3dd4b57025c876845dfae23d0db9e7d3cf6765fd899`  
		Last Modified: Sat, 19 Dec 2026 03:12:51 GMT  
		Size: 5.4 MB (5436466 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:091212bcd7eb8d70838c82d8c31c65100f13a18f1fcec1ccb1eae16e6f2ee28d`  
		Last Modified: Sat, 19 Dec 2026 03:12:50 GMT  
		Size: 14.4 KB (14382 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1686-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:3feb6f2f1ff3918e5e32bebe651b43071bc4dcfdcdba26a17b60766c9d76a252
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **153.4 MB (153401691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f51d579f22d1a61e412d4b46e7b3364ae97190597e4db46497298d5b87116d12`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:20:47 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:20:47 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:20:47 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:20:47 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:20:47 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:21:07 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:21:07 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:21:07 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b668a1f25ecf311893ded4c0b7318c74ba11ca34a60254cf616cf3c0d19d70f`  
		Last Modified: Sat, 19 Dec 2026 03:22:01 GMT  
		Size: 54.3 MB (54306538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51bb43a2d57e2c227258c36829bc8d861c52f25a51b4c19ae22b8252bf914df2`  
		Last Modified: Sat, 19 Dec 2026 03:22:01 GMT  
		Size: 68.8 MB (68810218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d44b23c9d2445549316e22ef60501f35e2fff4dabc21d8e43965a94bf2202374`  
		Last Modified: Sat, 19 Dec 2026 03:21:59 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:d0921d15794a7555a57466615bf4296d8100b1f7d0b43dc6c2b7a5a1ecc07fa2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5457455 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9cb11b3e386c9f8e7a3b368cc1685b462f7c276f806214250d0bc4a006a2bfb0`

```dockerfile
```

-	Layers:
	-	`sha256:e4672fa89bd293abcb774e30c1a10ff9d755df04467e22a1905202bd5d00f23a`  
		Last Modified: Sat, 19 Dec 2026 03:21:59 GMT  
		Size: 5.4 MB (5442955 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2a13e987f58517c8ba87fd920b217cf988ee9aafa4b364b6d2b67fd3ac65e861`  
		Last Modified: Sat, 19 Dec 2026 03:21:59 GMT  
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
