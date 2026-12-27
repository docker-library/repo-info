## `clojure:temurin-11-tools-deps-1.12.8.1691-trixie`

```console
$ docker pull clojure@sha256:8aa3856fc32c6c05266a897c1c815bc54d3af561462ae95fbcb900958e1eeec7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-tools-deps-1.12.8.1691-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:002e2d3c6796b5a28ad5e6cee2952916f9d71a89c091697acf1354ff0065872f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **278.6 MB (278617282 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e5b5bcaeb7b102cab2ccafee2cd79db37d8f6546dce5888b70304e318373b66`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 23:11:15 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:11:15 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:11:15 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:11:15 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:11:16 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:11:34 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:11:34 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:11:34 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e994e1398ada9197cbc5ea1c1dd7526b7bc2bc8b5e8421308669f79f9bd1b30`  
		Last Modified: Sat, 26 Dec 2026 23:12:22 GMT  
		Size: 145.9 MB (145945779 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0370bbc2563e66b5917918dfb10100d2f058c5a2854bbef9bebe0f6227d8bbe5`  
		Last Modified: Sat, 26 Dec 2026 23:12:21 GMT  
		Size: 83.2 MB (83166865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9dae3724fba81cbc0e5294c5c06c31924d4f72f3ec8e8d92744b85f9f220bfb8`  
		Last Modified: Sat, 26 Dec 2026 23:12:18 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1691-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:463ad32a25780dada716544211e6a239bff4e7004af711936fe1471f96617a08
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7551388 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:362a35e7b03848d026b8725000bedcc805132b74f1b6f92ed66795f3dfb71f4a`

```dockerfile
```

-	Layers:
	-	`sha256:ce8d1ff9ca67620b9d9c9121dd1ff3e9c1c257f6092c256ae39f27c1d42bd2df`  
		Last Modified: Sat, 26 Dec 2026 23:12:18 GMT  
		Size: 7.5 MB (7537049 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d201a909b57021079c6ad2887331e33bbc00397aac8d76184d1636779ba865ba`  
		Last Modified: Sat, 26 Dec 2026 23:12:18 GMT  
		Size: 14.3 KB (14339 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.8.1691-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:35aa3290f3e258bb049a31855a9f20fa533acfac95dc563b90c70cbc29083b2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **275.5 MB (275532435 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e89b481b6d62c7d0c168728f468599eddc4dcdf04edb5f028e5b676131df5e23`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 23:17:45 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:17:45 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:17:45 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:17:45 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:17:45 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:18:03 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:18:03 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:18:03 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de76cef4355f1220d79f9f8cb65f73d0275a9f96d37b2dffccf27bcfc6f3279e`  
		Last Modified: Sat, 26 Dec 2026 23:18:56 GMT  
		Size: 142.7 MB (142664243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15d17b7bd9e34dead0628ec5e6e1e9055defeda97405b464ac1c0bc85b5d78d9`  
		Last Modified: Sat, 26 Dec 2026 23:18:55 GMT  
		Size: 83.0 MB (82999485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77fc119b2edf46af314e660363f5d689073bec0af975f9fea6ae4cde280d765e`  
		Last Modified: Sat, 26 Dec 2026 23:18:52 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1691-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:2a84901046f9ec59c9abf7bffb09f7c2a7086b4dc1b7627b67bb5ad667d2afe2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7558545 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1d775b7011307171d6b8b0bce98e730d55f2b01ce3e43388e9ac821beef37fe`

```dockerfile
```

-	Layers:
	-	`sha256:e33aa4b9b0f4cd38ec8eaab1e33e58d0679197df042b12270b67d2f849ba015c`  
		Last Modified: Sat, 26 Dec 2026 23:18:53 GMT  
		Size: 7.5 MB (7544088 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:27ecfb55d985b70bf05aeaf87755fb32f0a38b11b7dcc583836bbbd072b72627`  
		Last Modified: Sat, 26 Dec 2026 23:18:52 GMT  
		Size: 14.5 KB (14457 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.8.1691-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:99f498e2016171f7038febc9897ab7d52c1010f0b5e8aeef004a3d1e1b6756cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **274.2 MB (274209965 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7599107a58eb90e5853c6a75f4677c4a2d1ca62af1c5922a3edd5946ee560b69`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:08:23 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:08:23 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:08:23 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:08:23 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 19 Dec 2026 10:08:24 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:51:46 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:51:46 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:51:46 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f99a83c65270ca7d0fe31c76f4ebd05fc487bc5a2b2b30c64aef3c925ec44058`  
		Last Modified: Sat, 19 Dec 2026 10:12:56 GMT  
		Size: 132.3 MB (132316753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4dd75782c1d1c8829ea34f05f6b539bd3d846042f34480335d743e997786fa4`  
		Last Modified: Sat, 26 Dec 2026 23:53:29 GMT  
		Size: 88.6 MB (88579569 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:878a229a28294a13cacb122975b61c92923f74354140716047b1512fab0a4370`  
		Last Modified: Sat, 26 Dec 2026 23:53:26 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1691-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:7029778e99cf49e415b1ca72a5770d0ec8a6a55a264c70d4668088eef0716798
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.6 MB (7553322 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7bb183da6a7d949c41f8e03195d72b312ffbfefdf9f89a206d0f0951e4d97372`

```dockerfile
```

-	Layers:
	-	`sha256:e07a001eda25a4f8141be1151537eb73115d40b7073435edc3cd55f977e84639`  
		Last Modified: Sat, 26 Dec 2026 23:53:27 GMT  
		Size: 7.5 MB (7539891 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7e418d38a09f1d6ea112e59bcba553d0e52eba2354b764baa31906f5db183667`  
		Last Modified: Sat, 26 Dec 2026 23:53:26 GMT  
		Size: 13.4 KB (13431 bytes)  
		MIME: application/vnd.in-toto+json
