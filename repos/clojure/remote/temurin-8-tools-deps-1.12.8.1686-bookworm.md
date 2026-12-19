## `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm`

```console
$ docker pull clojure@sha256:af951d32ecee5e87c58a7f0eef93ac3fd25defac524a0e649ccf52f580dfaac2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:dad3fdd5d03e6254d42a488883f903835baaa006e9f3d2e1877a4f1294a46b30
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **181.7 MB (181748622 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:458130c44b2986a20d57edf79a3e516b9f911afcaeff003da509c8c4ff997ee3`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:11:17 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:11:17 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:11:17 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:11:17 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:11:17 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:11:32 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:11:32 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:11:32 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9dbcf20d4c801b4b9571b6ec9f95ce898731da3e57ae7ad350925da4a104472`  
		Last Modified: Sat, 19 Dec 2026 03:12:22 GMT  
		Size: 55.2 MB (55210252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a95d30536f89fb210a2b8cfd649bb1419b86f8bb75c0c85a4f3221620ff6d270`  
		Last Modified: Sat, 19 Dec 2026 03:12:23 GMT  
		Size: 78.0 MB (78003949 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58aec6ee9955a75775dfb80f79b9627376bdee49ce2524ea2203e394ed8410cb`  
		Last Modified: Sat, 19 Dec 2026 03:12:20 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:ddf09ba42ea6fb2ffee942d67da7c9af7439dc369d5100d646888f48077d2042
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7566957 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cca8d6560343355982d83f7dd0f9847c16c86fcb102929891d8b6371645bb52b`

```dockerfile
```

-	Layers:
	-	`sha256:daa51f67fd3e913390404ab7f9dce95eaa5ab9a57c5211a0bec985ccf2144143`  
		Last Modified: Sat, 19 Dec 2026 03:12:20 GMT  
		Size: 7.6 MB (7552610 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ece642e24885489a4bf2e338b796191ee63dad244f185663e6391fc0ef741d64`  
		Last Modified: Sat, 19 Dec 2026 03:12:20 GMT  
		Size: 14.3 KB (14347 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:9c6a5259df2983edd15a166324ffd667c5052ddbcb37e3a41be2e713afd9cf25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **180.7 MB (180723163 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:892fae71014d50b6cedc015ec447bcba2dbafb33c2f59d0ce0ce2824bef404b9`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:20:03 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:20:03 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:20:03 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:20:03 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:20:03 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:20:19 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:20:19 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:20:19 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9bc334a4a94bcb89bb714c613af4c39bb2bb0739422ad89a156a123cf76b28f`  
		Last Modified: Sat, 19 Dec 2026 03:21:12 GMT  
		Size: 54.3 MB (54306571 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99e5088fa95015c9c637f2e2c1d6e1c45ba9692752204f1a5685fa4feb0fe223`  
		Last Modified: Sat, 19 Dec 2026 03:21:12 GMT  
		Size: 78.0 MB (77984610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05c05161d89507b6387e495e2f2d58a0e3b8baf918670545925dff72903ae23f`  
		Last Modified: Sat, 19 Dec 2026 03:21:09 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:6573a0bcba91a9c20a2fd5b1d25ee09d62076847a1d4b4839ff4b54005621033
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7573537 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2b6a4d090d99bdd849fc820b4f5d50f4ee85107d29c05cc88e979c307b97bd7`

```dockerfile
```

-	Layers:
	-	`sha256:8ac1c2de5d0555f895d8898ced2215665157744089ac6ccad81bc739745e09cc`  
		Last Modified: Sat, 19 Dec 2026 03:21:10 GMT  
		Size: 7.6 MB (7559073 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b76c6bb3859b41c4b44f668f01ef8a319883b7da3295dc4d155ad48ec6a20d41`  
		Last Modified: Sat, 19 Dec 2026 03:21:09 GMT  
		Size: 14.5 KB (14464 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:8422b2cb18f12d712152ba0177d7fe94b803f5d38c61123244712a602b26e3c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **188.9 MB (188896605 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4fe9e69453fe48ee2ff56bbd1339c27fd93f23c478d4bff5ab380bdf6920c9f9`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 09:55:24 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 09:55:24 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 09:55:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 09:55:24 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 09:55:26 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 09:56:07 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 09:56:08 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 09:56:08 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:3ca6c6372adfd8daad98d5b6cc189a99f9807303b30f3e05015b6e191c16b9ad`  
		Last Modified: Sat, 19 Dec 2026 01:15:23 GMT  
		Size: 52.4 MB (52366796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2d5d9ecdb968da75311efe0bcc636f13e03c805cfd6338a26077fa4140b5a3c`  
		Last Modified: Sat, 19 Dec 2026 09:57:51 GMT  
		Size: 52.7 MB (52706484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2e490572d4c8d5a39a3899a6cda43fbd07a1546c34f222fc8caf2386b9a6516`  
		Last Modified: Sat, 19 Dec 2026 09:57:52 GMT  
		Size: 83.8 MB (83822682 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2780d15d6b07d0180b2167342c0b2ca14578c8b055214b31b2e79ac92522d26`  
		Last Modified: Sat, 19 Dec 2026 09:57:49 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:19b5134aa7b57b9fe53b856ee89f676aeebeaf4ffd742f0a17c119433e022cfe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7572691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45e28994eb8f88f8ccf094c9855ae58aebffe95c9042f96dbdc60101eddffea4`

```dockerfile
```

-	Layers:
	-	`sha256:0e88a35e02c8fc8d5daa0b3500fb9b7e4ec6a784083746f04ce90a6725674414`  
		Last Modified: Sat, 19 Dec 2026 09:57:49 GMT  
		Size: 7.6 MB (7558295 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6484d4be3998b56e089ec73b80855b5d54a646f155ceb5166597fabeb91dddfe`  
		Last Modified: Sat, 19 Dec 2026 09:57:49 GMT  
		Size: 14.4 KB (14396 bytes)  
		MIME: application/vnd.in-toto+json
