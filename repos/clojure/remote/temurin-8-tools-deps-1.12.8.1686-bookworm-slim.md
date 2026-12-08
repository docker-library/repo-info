## `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm-slim`

```console
$ docker pull clojure@sha256:2b814809385fe1b11946078186c3bde02bb3fc1348aad06db7acf3239d38df5c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:a6518bdd7e313ef114b7bcbcae364e9f73c2b527d2c5169a9fb474e70dd2a802
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **150.0 MB (149969020 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1745ad4dd2e821777b916d3ed67b24a42039de11e68d6fab384e010a522a64ac`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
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
# Mon, 07 Dec 2026 21:28:43 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:28:43 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:28:43 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66edc232f48a9b8bfcdd60488e72d3bd83f7f18e77cb36a396bf77f8a6db0b12`  
		Last Modified: Mon, 07 Dec 2026 21:28:59 GMT  
		Size: 55.2 MB (55210252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99ed66ada1e9845118cd81f025ab75bed1092cf90c664a73880cf25104657119`  
		Last Modified: Mon, 07 Dec 2026 21:28:59 GMT  
		Size: 66.5 MB (66510165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be960097d48336763d633a3600405481efd9d8a540ac17d994fc8054ab2b25cc`  
		Last Modified: Mon, 07 Dec 2026 21:28:56 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:3d1945c9d3455ced9c2091eba166a6ac1394cc3d1fe3e8930a9c74f1717617b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5252888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4dae62c015b0ec48d0ad523686b3244d1d4d0f45a08a871af223ba1854c9578`

```dockerfile
```

-	Layers:
	-	`sha256:ef036beb6c6d8d4d69f5dbf16849821e3460de14bba133ae2127ef80aaf9be95`  
		Last Modified: Mon, 07 Dec 2026 21:28:56 GMT  
		Size: 5.2 MB (5238487 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f9cc82c7f8b4c386b893ac9c57246d5b67a02a88acf397b437a2b114033926fd`  
		Last Modified: Mon, 07 Dec 2026 21:28:56 GMT  
		Size: 14.4 KB (14401 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:249bc864a39a6ac8bdb7e2f2f88b3b626a332d3e9b766ea980e3e8d5626e5ce0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.9 MB (148947458 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2e0ce00740d34230769db47072085407cfd25b7444d23d473e7321eb4588ebe`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 07 Dec 2026 21:28:36 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:28:36 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:28:36 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:28:36 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:28:36 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:28:50 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:28:50 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:28:50 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a510c3f808cb6efaf44ecf9e303a64eb2765db63f49a22c9ed34e60b24289373`  
		Last Modified: Mon, 07 Dec 2026 21:29:07 GMT  
		Size: 54.3 MB (54306538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c5d0cb1dcaf2e4999481b6ef02eaeedda3ea0bf78655ba62b6885a1d5d000c6`  
		Last Modified: Mon, 07 Dec 2026 21:29:07 GMT  
		Size: 66.5 MB (66495969 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b05b6feb456e9a649b7844ee4d1339a23187c241cd33b2cb89c32bbd21c7f07`  
		Last Modified: Mon, 07 Dec 2026 21:29:05 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:d1f7d0b07eef758d9d09a5592f8108b7d793382069081e52ca67417cf2566d68
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5259468 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:321aa13b376d9100ce77b74aa5fb0b2f37e52619276fb90ea19dffb2ab9bc36d`

```dockerfile
```

-	Layers:
	-	`sha256:20aaf1a1980be1029c29981bd4ffab1f7299c0b073521df66dec4c0241972dfd`  
		Last Modified: Mon, 07 Dec 2026 21:29:05 GMT  
		Size: 5.2 MB (5244948 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bea327239eea6d6c7da7b60c2a0eaef05f3c4b9ba44a481f42507b11f20b254f`  
		Last Modified: Mon, 07 Dec 2026 21:29:05 GMT  
		Size: 14.5 KB (14520 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:8b7958a89c5e929ca9e5653f0ee42410aa4830b2b09b9272b17ed7d0b61f2d52
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **157.1 MB (157134946 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b016036906280ca23c11ae7f7f69219083578031e2b87a16b81a563f6c41e589`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:39:09 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:39:09 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:39:09 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:39:09 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 30 Nov 2026 20:39:10 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:29:00 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:29:01 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:29:01 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f18f5fdf76cbe5a2657aa8a7a5840693cbf0cc1cf03669f8923a92c2768001e`  
		Last Modified: Mon, 30 Nov 2026 20:40:49 GMT  
		Size: 52.7 MB (52706472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f25e626f755803b2416cb34535df1921c420c6f7b41b5cee5548cef76f4cf03`  
		Last Modified: Mon, 07 Dec 2026 21:29:41 GMT  
		Size: 72.3 MB (72334325 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f1f1b02d688b341d914670782c7cdc45139343f41c29c14ac11b9fdae418d3f`  
		Last Modified: Mon, 07 Dec 2026 21:29:39 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:17b485989887bc83b52b9105c14e1ea1ca74bce98248ea065d5511dfc4020fac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5258690 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b473f79fe9e784a591496559b3294458d43fbae1476534cc75137c53814a6078`

```dockerfile
```

-	Layers:
	-	`sha256:e2e8e2b2ad57761587bae50d6d64e47e9133bd521228afa84eefe8ee1d1d9f89`  
		Last Modified: Mon, 07 Dec 2026 21:29:39 GMT  
		Size: 5.2 MB (5244240 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b8341e3ccfe43e80d7eb1e082580aec726f02f4a1fd390146971bd4d27f3c8c8`  
		Last Modified: Mon, 07 Dec 2026 21:29:39 GMT  
		Size: 14.4 KB (14450 bytes)  
		MIME: application/vnd.in-toto+json
