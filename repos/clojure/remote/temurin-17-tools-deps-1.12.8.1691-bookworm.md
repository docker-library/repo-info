## `clojure:temurin-17-tools-deps-1.12.8.1691-bookworm`

```console
$ docker pull clojure@sha256:a67d56ee41bbf35ece8b13b9a753424a6ea65bbb3c96f04e1672ad8ddc474a48
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-tools-deps-1.12.8.1691-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:141a5994b1e4e91b3fed727a9bd5f94c62955f435e59519563cbb571e644487a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.2 MB (273212354 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:068f5f554e81ac8b26cadba5e9d3a3c9151c44f9e1fa12f2f992990482bcc5fa`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:11:42 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:11:42 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:11:42 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:11:42 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:11:42 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:11:57 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:11:57 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:11:57 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:11:57 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:11:57 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7858db3be5a91bca55db2ec285d8369046f26d61b4a24c5cce149ec43b93f13d`  
		Last Modified: Sat, 26 Dec 2026 23:12:45 GMT  
		Size: 146.1 MB (146114286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d0ec69a14f95d5887dfd7b7ef22c1a925280dda06714ed8eee60fa95b99dc88`  
		Last Modified: Sat, 26 Dec 2026 23:12:44 GMT  
		Size: 78.6 MB (78562751 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e73875b54138a0b5335da4d0d58333e9b07741369b8fc1fb6faa98857bfb450b`  
		Last Modified: Sat, 26 Dec 2026 23:12:41 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de0268d5bf8dbcf27203fd482b8ff5554c0ba2dadd6e2871877b58323025f1c6`  
		Last Modified: Sat, 26 Dec 2026 23:12:41 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1691-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:7dce7407630071bf07eb6153b88e736e514a03e6e90391967fc23fc6e40b5fed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7435707 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:23ad503d6adb615a675f7503b960da8f4993e91def715801461e63bafcd7b583`

```dockerfile
```

-	Layers:
	-	`sha256:1d3169718f7840bd68151f678343526ccebb84ec188f4b663298b6b416a3456f`  
		Last Modified: Sat, 26 Dec 2026 23:12:41 GMT  
		Size: 7.4 MB (7419775 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:947926e5a9709ed615fdbff4458ae77f47460a2cf4de62d0a7ef220c0a0151b5`  
		Last Modified: Sat, 26 Dec 2026 23:12:41 GMT  
		Size: 15.9 KB (15932 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.8.1691-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:e0700d6334dc2acab9285294f68547f9b0151d75aa2bfc4668ccbe809c965a31
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **272.0 MB (271987150 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91a8cee73a8cf74de1242e737357b4621aeca43e2ba4be7565e83a09c3381437`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:18:03 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:18:03 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:18:03 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:18:03 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:18:03 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:18:19 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:18:19 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:18:19 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:18:19 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:18:19 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17c9b62157e6fd494e402bf8622c3d8c36072d4aad3eb3503ec2a4a40fe2d896`  
		Last Modified: Sat, 26 Dec 2026 23:19:09 GMT  
		Size: 145.0 MB (144994562 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f749d9d5c1aa563ee1fa763272aa78b86378f762f43cc533552eb13eb4fab18b`  
		Last Modified: Sat, 26 Dec 2026 23:19:08 GMT  
		Size: 78.6 MB (78559711 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7698fc6247ae8222d1cbbff3286e4c9265a2f0cbf1be103300d91a79d0bfe480`  
		Last Modified: Sat, 26 Dec 2026 23:19:05 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f98b069b410023df5c314d98f3236b80c4e50de1b27fba735f4c0a6cf32becd3`  
		Last Modified: Sat, 26 Dec 2026 23:19:05 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1691-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:16b5c56d4b2dfe0a6708d42de64a8fa9010a2f4aec832048204cac454534ec48
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7441588 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:46759337cb2ad0c34a4bada448dd171af4323e5257684dec18d81ebba7f1374d`

```dockerfile
```

-	Layers:
	-	`sha256:a85ae3f161a26d0a2e7da7e7041df57d9a6da427b22f5032cb6b44ba3d5bf2b0`  
		Last Modified: Sat, 26 Dec 2026 23:19:06 GMT  
		Size: 7.4 MB (7425538 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d89732fa7158b76e2b19d73c559765c24bbac5a68afebb34dc799003dcee007f`  
		Last Modified: Sat, 26 Dec 2026 23:19:05 GMT  
		Size: 16.1 KB (16050 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.8.1691-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:f2fcbcad5fbe9958c050bec950b259d5dd37688dc56f84c60dfba5977282bafb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **281.7 MB (281663371 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca320fdb67c5d623cfadef3575667af0d74e4da9d0d6e218e4353cc02448e728`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 10:17:53 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:17:53 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:17:53 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:17:53 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 19 Dec 2026 10:17:53 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:54:12 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:54:12 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:54:12 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:54:12 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:54:12 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:3ca6c6372adfd8daad98d5b6cc189a99f9807303b30f3e05015b6e191c16b9ad`  
		Last Modified: Sat, 19 Dec 2026 01:15:23 GMT  
		Size: 52.4 MB (52366796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56dbed5f0f627b3cd928a1718a87373e57fcd0fc86817d45b5a112e7f874d132`  
		Last Modified: Sat, 19 Dec 2026 10:21:49 GMT  
		Size: 144.9 MB (144893034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd9f91acb9540081c30fcdb9b74f13b613810dfbb20cb59c31601f98aa391b23`  
		Last Modified: Sat, 26 Dec 2026 23:55:36 GMT  
		Size: 84.4 MB (84401999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5dfb827bf819ff84ff36402bc509b8b7a598f415e500a170024abe0d4995af93`  
		Last Modified: Sat, 26 Dec 2026 23:55:33 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:427896cab68b5748a4c98545519d384195cfd11ad04d44f9dfede37fee878dc7`  
		Last Modified: Sat, 26 Dec 2026 23:55:33 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1691-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:4de4dfd3eba6921f6e39711926d4e3fb3e1d2c38ea3136135c5aa4cd693cd6b0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7439058 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2003678f9e74b89dbf76f44f909ec3f091e98a1484fe491d7fb2ce66a3ae4758`

```dockerfile
```

-	Layers:
	-	`sha256:b0d84f14922daca02b7982d49b842917ea718865e2481e3987818d4422ce211a`  
		Last Modified: Sat, 26 Dec 2026 23:55:33 GMT  
		Size: 7.4 MB (7424033 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f96f03415c5605e671544ec76de6665ee90a7f519c228b960b1a226fb31d9091`  
		Last Modified: Sat, 26 Dec 2026 23:55:33 GMT  
		Size: 15.0 KB (15025 bytes)  
		MIME: application/vnd.in-toto+json
