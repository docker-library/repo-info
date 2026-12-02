## `clojure:temurin-8-tools-deps-1.12.7.1681-trixie`

```console
$ docker pull clojure@sha256:4488dd75bc230f64689859aeee1ccc2dbc95be16afd38ce7741deccd736a9fd7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-8-tools-deps-1.12.7.1681-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:86c455f7935a7be670dc34f75b0f10783d10559d31f9c667608727b6fe2a7d54
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **187.2 MB (187202531 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8eab8d13c89101e12509980421b02c6551a9e5251100b4e9f14b871e42325b0`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:30:12 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:30:12 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:30:12 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:30:12 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:30:12 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:30:29 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:30:29 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:30:29 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d567bb3dfd164c842e976bba4ad8134091912e5cf921827751c69adaad44519`  
		Last Modified: Wed, 02 Dec 2026 06:30:49 GMT  
		Size: 55.2 MB (55210262 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:599663b17b3628926cfaad0845dbe8ab349a033c0b4cb6bac33d37f06ee9f75c`  
		Last Modified: Wed, 02 Dec 2026 06:30:49 GMT  
		Size: 82.6 MB (82582336 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2c0733ee080a18d3ddaaa089bfeae3ac80390bbefb471630d3091e620ce9ba4`  
		Last Modified: Wed, 02 Dec 2026 06:30:46 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:84c4f2a8c49fc5d99a4c1a9cccb397dbc07af1dc51e237a1ae891eef95831177
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7610693 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:587bfd9d9d9b6e5918e8529088eb9741a443f3c6a3976c4fa5139fca6e1e61f5`

```dockerfile
```

-	Layers:
	-	`sha256:480f181dd5b81cdcf8eb3a08787abea07155d142622a8d181f8abe30efc5df5f`  
		Last Modified: Wed, 02 Dec 2026 06:30:46 GMT  
		Size: 7.6 MB (7596369 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3c24d98788068c069d4f3f47442e52772cb4749c74709b3b403d0fc923bbc4d8`  
		Last Modified: Wed, 02 Dec 2026 06:30:46 GMT  
		Size: 14.3 KB (14324 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.7.1681-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:985986f23ca9873d8eef9211ab3c44fc4ea641b0bc723928be967a6df7cfecc6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **186.5 MB (186489100 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9e0b27e25cc7a3b7335be71ecb23292462b3507a3a7caf6571dbd83ead62e3a9`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:30:35 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:30:35 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:30:35 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:30:35 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:30:35 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:30:54 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:30:54 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:30:54 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9997d1b38e1811bb8d3dd4b25225e3af3a4769dce06a199daece943dd66c1186`  
		Last Modified: Wed, 02 Dec 2026 06:31:13 GMT  
		Size: 54.3 MB (54306553 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc2fca13e01b1857e4a70ec8ef6e0edba709ea60ce8e23d2d6a4d5ee3d99c976`  
		Last Modified: Wed, 02 Dec 2026 06:31:14 GMT  
		Size: 82.4 MB (82411818 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eaafb46b94d00ebf35bd1b987e0b8c816c5e7039f672de48a58602059ded1e5d`  
		Last Modified: Wed, 02 Dec 2026 06:31:11 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:869dfa7e16b96ff5e3d2f4ab31d5c554cfeadb372596819c76f1204e0d4ed987
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7617904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dbf4b7238705dfe4f4da0d668eea56466c22b415f918f7d80a3884d4984e2bc0`

```dockerfile
```

-	Layers:
	-	`sha256:242f814dc14133a7687469787edfb9dcaaf2fa9575418817657d0c31d969c708`  
		Last Modified: Wed, 02 Dec 2026 06:31:12 GMT  
		Size: 7.6 MB (7603462 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6394aefdacb1efa8499fd5892476f9a1f2809673a2facce78fbaf3755d43d3d1`  
		Last Modified: Wed, 02 Dec 2026 06:31:11 GMT  
		Size: 14.4 KB (14442 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.7.1681-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:8ff30c61ea0589bea735f2b1f4e406aa67c25f835fb1ff04633400d6bc455137
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **193.9 MB (193940958 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ccf319670e855a5a14906084e73967bc67519fb522b931157db0bb0e02f5a5f`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:42:18 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:42:18 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:42:18 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:42:18 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:42:19 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:43:22 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:43:23 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:43:23 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fab7fc39017fba5491163604143f6da49ecf28c513bcdf5dd5aa99676de3f75`  
		Last Modified: Mon, 30 Nov 2026 20:44:18 GMT  
		Size: 52.7 MB (52706494 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f36a29dd781497884dd2b620f2d7867da9f052562f0d4a621f6c1ae796c9c977`  
		Last Modified: Mon, 30 Nov 2026 20:44:19 GMT  
		Size: 88.0 MB (88003974 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2832d0a36dafe302d0d251275e3b1c148c04ea9e77035c5fe656d5dc2c249e0d`  
		Last Modified: Mon, 30 Nov 2026 20:44:15 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:583d3fe4220d45563418a061f32a0b5a3fe298b62e788a9f7818691e497b10a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7615751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1bc879d4b115b5db6da68848993fc58231b3245f5d8e4b11399723a0df5305c7`

```dockerfile
```

-	Layers:
	-	`sha256:82b194dc28a81b6f30ae1a3593add540cc6698c9954f3b7cd27d473e0937aaba`  
		Last Modified: Wed, 02 Dec 2026 07:52:57 GMT  
		Size: 7.6 MB (7601379 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2b0019e9c83bb21622dac18983f23fe97651d0deb0d9e7f71630791bca90aefb`  
		Last Modified: Wed, 02 Dec 2026 07:52:57 GMT  
		Size: 14.4 KB (14372 bytes)  
		MIME: application/vnd.in-toto+json
