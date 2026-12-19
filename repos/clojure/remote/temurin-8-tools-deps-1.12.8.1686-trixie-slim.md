## `clojure:temurin-8-tools-deps-1.12.8.1686-trixie-slim`

```console
$ docker pull clojure@sha256:62f8e58aebd7bb6fcff0309bd186269efe8d17a5922ebb63525f7ebe1fb4f7a9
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
$ docker pull clojure@sha256:5e937e094668e3d76813158e02161183d5f2be11f04d6bcb8efcf7d6c2d63c7d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **160.9 MB (160868505 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d3d243faf4b6b1e31bca95fed485d990902900d74f1af413e4d7d1dc38cc79d`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:00:39 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:00:39 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:00:39 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:00:39 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 10:00:41 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 10:01:36 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 10:01:37 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 10:01:37 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01a265fa08d8ddec895e231838f2b5841a03093ad95bbd6871bec6c2f379effc`  
		Last Modified: Sat, 19 Dec 2026 10:03:26 GMT  
		Size: 52.7 MB (52706498 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bfec312e84f52ba7f983a8d62d14ccf566793c10dfb29909c2c7baa2b685efc`  
		Last Modified: Sat, 19 Dec 2026 10:03:27 GMT  
		Size: 74.4 MB (74423025 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62f35aceca78bedb46df6b7868996923ed72a0023f7287ba8d2ae9983f493a48`  
		Last Modified: Sat, 19 Dec 2026 10:03:24 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:6a339fda269e901ad869cbc5b59dbe7836197892d77f52146b78edbb99fd3acb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5455736 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab59834a91bc67e99132975659d27de0b904b6ad2ed7de6aa72e3d7593cb7d3a`

```dockerfile
```

-	Layers:
	-	`sha256:8d04776537679892fab8f9e51b20d2a28080540d3369c5077b930f371854b459`  
		Last Modified: Sat, 19 Dec 2026 10:03:24 GMT  
		Size: 5.4 MB (5441306 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bb9be50122b903e6a4a99dfa8b5aac5769ddad043447bcc9dd91b77dfe67f998`  
		Last Modified: Sat, 19 Dec 2026 10:03:23 GMT  
		Size: 14.4 KB (14430 bytes)  
		MIME: application/vnd.in-toto+json
