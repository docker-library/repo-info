## `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm-slim`

```console
$ docker pull clojure@sha256:bfc5a805faf51ea514cfb93438d301f54a03e2b890d97342d94257e5390709d3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:579415163691b31d22bf9046892eff0297f124fa517912e9d4c3cabf63ec74f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **253.2 MB (253199277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:543bf558b27b0b0d827f87febb7f041c796f2e0b47f39c506733e6e33bc96ab3`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:14:16 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:14:16 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:14:16 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:14:16 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:14:17 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:14:30 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:14:30 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:14:30 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:14:30 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:14:30 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bc8e243e5579f156e23d4806cad504915fb045b2a393b3ffaa37f9c88daf8cb`  
		Last Modified: Mon, 30 Nov 2026 20:14:54 GMT  
		Size: 158.4 MB (158440885 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3261cb74a4d62862e66b9a9d3100462bc756320e9e9160f6fb451e05a9ce392`  
		Last Modified: Mon, 30 Nov 2026 20:14:52 GMT  
		Size: 66.5 MB (66508890 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:884f7a20eda35af0aa734132533a8fdcb113095a3dde19a0823d6f53c57fbfb2`  
		Last Modified: Mon, 30 Nov 2026 20:14:48 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd71ac5e741d6f40ed7b8f31c1ea866da540aba55c26cc34f47ad0c09c0426bc`  
		Last Modified: Mon, 30 Nov 2026 20:14:48 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:bf20293c66659d3c44b6025dfcb69b33a7bdaad12ff9eae548ca9c1ac6df77b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5135974 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a13af37f29b7a986cb11a7292abbd24c4d6492fe1bf8cdf76d08ac12619d99c`

```dockerfile
```

-	Layers:
	-	`sha256:1134c1ae12cf9c7c0f06283422977cd0d2bdd55891b1ded304d2c73fdd1a3afc`  
		Last Modified: Mon, 30 Nov 2026 20:14:48 GMT  
		Size: 5.1 MB (5119985 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8214dca209c8975b2dadd3bb7c492da8e833ee2bae74b4be795139ca3cf6e16d`  
		Last Modified: Mon, 30 Nov 2026 20:14:48 GMT  
		Size: 16.0 KB (15989 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:a201f3c9dd5f6b11c0ebd493c2bed817669e2dd1f13793e210093132bd1ccf11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.4 MB (251363518 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3502a3a061146118ac1a8479a97895b449cd3554a488e6857929c3763dd9bee`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:08:26 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:08:26 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:08:26 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:08:26 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:08:26 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:08:41 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:08:41 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:08:41 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:08:41 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:08:41 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5edbfdf31d07b0fa3aaa6ed8d1c34d41fdb734adeb3a6ac1bacce215d0ea3f34`  
		Last Modified: Mon, 30 Nov 2026 20:09:05 GMT  
		Size: 156.7 MB (156720678 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4da9e634742f0f869961fda40eb8e99e37f0edce9d1080050878ffaf3f209fab`  
		Last Modified: Mon, 30 Nov 2026 20:09:04 GMT  
		Size: 66.5 MB (66496997 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9930116cef669527117a62a6dd4cb23579ad0c59029736d92b98a8c18e1ff141`  
		Last Modified: Mon, 30 Nov 2026 20:09:01 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5bef2f40ee633db7336a9d096723125349af1a7b98ded235f51b44f3987cd167`  
		Last Modified: Mon, 30 Nov 2026 20:09:01 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:249d00bf31d549e0ea68599237eb0050a02024ff54025c815fb0c6d7bddb9aa6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5141854 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee255742c60e33dcd5ddedcc7b50eae4299b15405b26465eb8e0738cdbb8db05`

```dockerfile
```

-	Layers:
	-	`sha256:071dc1c8aedd7246260c811e75d925d2d00062f3dca828d5b6da6b52b02f7a98`  
		Last Modified: Mon, 30 Nov 2026 20:09:01 GMT  
		Size: 5.1 MB (5125746 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0826b46372b695789767fd80762bf469ae8a65cfdc100723d6756168e1c2403f`  
		Last Modified: Mon, 30 Nov 2026 20:09:01 GMT  
		Size: 16.1 KB (16108 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:d1f2d8dd73b1e95709fbb92359243f623973923ec011a4bf5b3f971287567976
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **262.0 MB (262033887 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:feb3b7d0dc9021cb6c617c02f5d189e92bbd7f01f04ad92a23884ddeab3bcd57`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 22:47:01 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 22:47:01 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 22:47:01 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 22:47:01 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 22:47:02 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:09:27 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 23:09:27 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 23:09:28 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:09:28 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:09:28 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b0eceb121731e51f92a26c4612289c4659679c177fcfb6f9abf5d28637835ee`  
		Last Modified: Mon, 30 Nov 2026 22:50:10 GMT  
		Size: 157.6 MB (157596500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:513265c89bdd25950d877e502701d82aeaaa4030d97c4dbc919dcfc46c759e6e`  
		Last Modified: Mon, 30 Nov 2026 23:10:03 GMT  
		Size: 72.3 MB (72342345 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83825bd9c108cf4d4f98a209131e5a7beb35219e8e82009af211d828b1f6f915`  
		Last Modified: Mon, 30 Nov 2026 23:10:01 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d36b82ba832b8d468f3ea32e66a2f1acfcaaeaadc363e5c2a976731a62dd857`  
		Last Modified: Mon, 30 Nov 2026 23:10:01 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:d479ddd48ad1beea1330d9a1d22eed42000da874cefbe7248ae081206abc04f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5139934 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59f4a6cef346edb2074887b3de4660873aa5bda243035df90de07f1bcba49865`

```dockerfile
```

-	Layers:
	-	`sha256:c6328a9e19b59360bfb9e4cd98f30a2c1140cc1e935e8156d853cebc377b0724`  
		Last Modified: Mon, 30 Nov 2026 23:10:01 GMT  
		Size: 5.1 MB (5123897 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:47e6e98eaf0747868bb0e3d0819a88c5fc4211f90b023ae5629f6251c69dc94a`  
		Last Modified: Mon, 30 Nov 2026 23:10:01 GMT  
		Size: 16.0 KB (16037 bytes)  
		MIME: application/vnd.in-toto+json
