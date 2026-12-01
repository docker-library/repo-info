## `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm-slim`

```console
$ docker pull clojure@sha256:27bd9b7576ace90a30c8ff25f6aeaa59d5ffa575b0bf33540d7e0e1e67d2227e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:8402f33752920f4f6e275ba6c473fbbaba319fc45fe11d41dbe882fe7574944d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **188.4 MB (188408205 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a0fc38ecd81f7f12ce60f792eca3e088d7255d6895fc0741519c0659144b61fa`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:15:46 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:15:46 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:15:46 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:15:46 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:15:46 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:16:00 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:16:00 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:16:00 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:16:00 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:16:00 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:815a3f241f4dd096b91475576d1e967082238e3a18e5b5a3dc31ce4a170925ca`  
		Last Modified: Mon, 30 Nov 2026 20:16:20 GMT  
		Size: 93.6 MB (93649624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebb10718a66d081c98379b5481b8c1f3298df21b521f99ea6959f78a3673f1a8`  
		Last Modified: Mon, 30 Nov 2026 20:16:20 GMT  
		Size: 66.5 MB (66509081 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:201bffe091236ee88895ade994187c7f96a166e759b62e0639abd6e823489057`  
		Last Modified: Mon, 30 Nov 2026 20:16:17 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0eecafcde3210aa32653cb245355008b71a223a5771444edf168d4b2159f847a`  
		Last Modified: Mon, 30 Nov 2026 20:16:17 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:c2e6ab6b472a753d54bc2447b5eddf6c8521025fa42c560cc03b02abf9036eda
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5097762 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6dd97a3bc0db3ce7e91125d4e7658bc73afd94931daea78e1233f2de2fdb53c6`

```dockerfile
```

-	Layers:
	-	`sha256:208fabf38ed73013bbb601ea3118a65ac691a726086d95a9d811eda9f161a17c`  
		Last Modified: Mon, 30 Nov 2026 20:16:17 GMT  
		Size: 5.1 MB (5081779 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:119942fd84ce566132df72fad30a52809c785cee5293a75c47ac287bcee9f54c`  
		Last Modified: Mon, 30 Nov 2026 20:16:17 GMT  
		Size: 16.0 KB (15983 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:84765479d6848ec2a020221e5c1e3ad6905e9437001500a2765b560e9aeb4498
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **187.3 MB (187306017 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c1d3e15b6b0570c701740c91bee4019b8902dedf4339386157c9de8757fd37fa`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:21:45 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:21:45 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:21:45 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:21:45 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:21:45 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:22:00 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:22:00 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:22:00 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:22:00 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:22:00 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d87680ab84749aa65a82e52940b205f91764269538bd8eba7d8b38c710319377`  
		Last Modified: Mon, 30 Nov 2026 20:22:23 GMT  
		Size: 92.7 MB (92663005 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c59bbc41832da872bd5c2794dad718e6334e8fa2fb5c1cc9ae9ae0a4469be374`  
		Last Modified: Mon, 30 Nov 2026 20:22:22 GMT  
		Size: 66.5 MB (66497169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f57ea6878528a7df64e6813c754eb8ca3844df36ec2de6c1eae8dec61dfc07aa`  
		Last Modified: Mon, 30 Nov 2026 20:22:20 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2018e59609ecb81a2e5798483b12b71ed31270f306762e98c898605ee0d4324e`  
		Last Modified: Mon, 30 Nov 2026 20:22:19 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:92415e93e5d86e1b7104122dc5fac45d7561d49d88a9e20d4f6d3485f929099a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5103638 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63e76a75936c0f64ddba6da5550158bf2c65058c7619d09151ab0ddbe8475d8b`

```dockerfile
```

-	Layers:
	-	`sha256:f435b900cf9b83dacb7e91b07c4322f30d05b3ed38c736bea2269d87334ab523`  
		Last Modified: Mon, 30 Nov 2026 20:22:20 GMT  
		Size: 5.1 MB (5087537 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f7885ef53f70b68b342cd02c987d4a9d33d9f418da12d8d2d302006d537b973b`  
		Last Modified: Mon, 30 Nov 2026 20:22:20 GMT  
		Size: 16.1 KB (16101 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:657a2dbbb4117bc0aa04b30bece64004a86dc087379d8b5263a07d1617c883a4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **196.4 MB (196369950 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d67eabf99c85dc8d4f7c8cd356bb0de6556f4bc7463325c1dbbe4a7983021e99`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 23:24:33 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 23:24:33 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 23:24:33 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 23:24:33 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 23:24:33 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:40:40 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 23:40:41 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 23:40:41 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:40:41 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:40:41 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84ada467e15cfebf01bdaba8cddd0a4b267eefadbe3fcbec0e179b4711d3dea1`  
		Last Modified: Mon, 30 Nov 2026 23:27:30 GMT  
		Size: 91.9 MB (91933301 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:778135bbaaf4abd4720261ab6d46e3247c7155ebcd97010ba1637f7dabd4412b`  
		Last Modified: Mon, 30 Nov 2026 23:41:16 GMT  
		Size: 72.3 MB (72341608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5c1bb297979d0424a9657a16a414660e4538afd60d08f48ea352b632f7ddd09`  
		Last Modified: Mon, 30 Nov 2026 23:41:15 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:886025a6c14c4788a769854e15ea6d0c41a60f5073095c30e68e7482c16bf12d`  
		Last Modified: Mon, 30 Nov 2026 23:41:15 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:de8453a8b36387c75cf220c497118c556e8a44e205f27425cef5b45d9c2f5c67
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5085043 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:733227371e9af513cb3a45880eb4f5c2af5456eab40f7a8d374872b96599acbf`

```dockerfile
```

-	Layers:
	-	`sha256:ae74f5439967d691655e19d78ef4028f6f8c0a015b82b655f904b5e9323b9445`  
		Last Modified: Mon, 30 Nov 2026 23:41:15 GMT  
		Size: 5.1 MB (5069012 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fb89c90e5d024ee67f08654182462fd2e81f222cc0b9dba25f060eafab209633`  
		Last Modified: Mon, 30 Nov 2026 23:41:14 GMT  
		Size: 16.0 KB (16031 bytes)  
		MIME: application/vnd.in-toto+json
