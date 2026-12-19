## `clojure:temurin-8-tools-deps-1.12.8.1686-trixie`

```console
$ docker pull clojure@sha256:ffe00fdba62986aa6f6b090e8e9724a704390b27c39fa4f71595a4aa02e2325b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-8-tools-deps-1.12.8.1686-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:8374ea310eb3a8e49a97284abccd819c1e63e4590f6fbbf51e800b23be4e2d68
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **187.3 MB (187310213 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:127d9833a66b6f53b426fd7e137336f64dd445b74482f1fa75a0b4bc5561ff3f`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:11:52 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:11:52 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:11:52 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:11:52 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:11:52 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:12:07 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:12:07 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:12:07 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2113ac86e89d36115cb9a77ea232ecaa18a65a694607e8d3b60347eafe4b5753`  
		Last Modified: Sat, 19 Dec 2026 03:13:01 GMT  
		Size: 55.2 MB (55210229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3781928200eec4843d59b4a90faaa46b6967206e230f910a78cdcd0c507c6fb6`  
		Last Modified: Sat, 19 Dec 2026 03:13:01 GMT  
		Size: 82.6 MB (82595348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b82a99c01034bad92f4feca033a34122fe44460cfc2a9549ee46250b37f6dc91`  
		Last Modified: Sat, 19 Dec 2026 03:12:58 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:29c0a47016c7396f12cad75b4a7a73ffb72562995c1d21df95afe26413c9bde0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.7 MB (7664692 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f91f2b8aba2cad26472dd382de1b671fe3057b8343de1f86fa4503c2d2fdd63a`

```dockerfile
```

-	Layers:
	-	`sha256:40f5538857a5bb0aa7a44c4ee3f4ef3aa9e306d36ae17edf6a52af16a1d435f4`  
		Last Modified: Sat, 19 Dec 2026 03:12:59 GMT  
		Size: 7.7 MB (7650368 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ef617262d1564850a3f089ee97a93e75013d33feb64df2162671c74e599802c4`  
		Last Modified: Sat, 19 Dec 2026 03:12:58 GMT  
		Size: 14.3 KB (14324 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1686-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:da49cc49030ce42a5fccb8f7dac7a67e3057d8ccd8d750b393bafffeaede489f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **186.6 MB (186590043 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:878a72012c9238bbce11ae065e0fd5847da68ffe526c424a0e357dfdde13ccea`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:21:45 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:21:45 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:21:45 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:21:45 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:21:45 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:22:03 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:22:03 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:22:03 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01fb47ce6aba5e03fe13c7daba5ae3f68caa466f69c359a769f2bc98a52643ea`  
		Last Modified: Sat, 19 Dec 2026 03:22:56 GMT  
		Size: 54.3 MB (54306538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e0ad06d5040b477ea05813dd46a9268c27ae3c541b140bb7a6783ac9138fbfd`  
		Last Modified: Sat, 19 Dec 2026 03:22:57 GMT  
		Size: 82.4 MB (82414794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe07f7d5f8b84e10328070c38c6eccb9c7e016dd334f413bc26d964413df7bcf`  
		Last Modified: Sat, 19 Dec 2026 03:22:53 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:ea99607412f3ae8b1df3b47a4c277b651b44e7bbd215294ffa8e90500fc294b5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.7 MB (7671931 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dab586d757232edba49b0fe282c1cdfb72d3c7961ac3db3fb51e36ead591d558`

```dockerfile
```

-	Layers:
	-	`sha256:a89ba69924b803f71f81f4205394a72dec0fb376871f98d1722ecbe3ac03cb79`  
		Last Modified: Sat, 19 Dec 2026 03:22:54 GMT  
		Size: 7.7 MB (7657489 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5b0cf7a84fd2f7d274c48aa44c2ff9f4c7bbf7f47c47ab75e14bffb2ceeb721e`  
		Last Modified: Sat, 19 Dec 2026 03:22:53 GMT  
		Size: 14.4 KB (14442 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1686-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:47f52c3450ba5f6dc219d6ea6c5428ef8fb8414e792d7c07a35f0e55859ba6e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.0 MB (194042128 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08c70691010839cfcee9de71c1848f48192bd974034ba667e8309f095067913e`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:00:40 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:00:40 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:00:40 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:00:40 GMT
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
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01a265fa08d8ddec895e231838f2b5841a03093ad95bbd6871bec6c2f379effc`  
		Last Modified: Sat, 19 Dec 2026 10:03:26 GMT  
		Size: 52.7 MB (52706498 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d571fff6a395e6cda3ba2e08a5fadf935e9dee288814623243a98f7eebff2fc`  
		Last Modified: Sat, 19 Dec 2026 10:03:28 GMT  
		Size: 88.0 MB (88021985 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ebafc09324a68ca1a7a9d9bef9bc34f0181c68b18882bacbcca765655394bda`  
		Last Modified: Sat, 19 Dec 2026 10:03:25 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:c39d50d3edc02177d9fe5be859bfe416eefbe832a3713a42aa8d5a6c016fb735
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.7 MB (7669624 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ab278fff5c9dab02a84721723fd5abfe48207c7781d312901bfba62273d1867`

```dockerfile
```

-	Layers:
	-	`sha256:2b7dbc333a08d6356e8d0c5aaebfeaeb1a25936c4fc95eb1f1ae82572041f4fe`  
		Last Modified: Sat, 19 Dec 2026 10:03:26 GMT  
		Size: 7.7 MB (7655252 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d9b739a677cf2c4e8371a58a0cc43b7217fc2cc4d4ab95ab5c27839a69dbabc3`  
		Last Modified: Sat, 19 Dec 2026 10:03:25 GMT  
		Size: 14.4 KB (14372 bytes)  
		MIME: application/vnd.in-toto+json
