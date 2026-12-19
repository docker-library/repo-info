## `clojure:temurin-11-tools-deps-1.12.8.1686-bookworm-slim`

```console
$ docker pull clojure@sha256:64123929ab02c10a8558cad650c0850bf15d9f03f1398a3f9c699acf164665a1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-tools-deps-1.12.8.1686-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:14c7c6ae118b606ec2d1bd7a7851e8e5294295bcff8fa8173e4fa2f9aaa6b17c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.7 MB (240710891 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3709ab54c359460ed74ab2fda690dad4d052db1d30b5191d4b6a0909e0c6263d`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:12:49 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:12:49 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:12:49 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:12:49 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:12:49 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:13:04 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:13:04 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:13:04 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff7348f69b537ff23729e804705a5aa0e8aeca23f1d017d4af726035dfc52b9b`  
		Last Modified: Sat, 19 Dec 2026 03:14:00 GMT  
		Size: 145.9 MB (145945802 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94f09ce149b53b3a3f5ff55b6d0dae0c48de25fd46db4c215afd83ca93ab8e67`  
		Last Modified: Sat, 19 Dec 2026 03:13:59 GMT  
		Size: 66.5 MB (66510664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6802a6280e1f6a2a222468139ec5f95859efaa1fa1382922e9fc283255108b41`  
		Last Modified: Sat, 19 Dec 2026 03:13:56 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:64426ab98e91b1e168fd6715466e66be7472a5bf74b3cd2ad2c6ab0df330bb37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5195031 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1aba296bbdbfa74536149cc48516e53e57c947d5ba76af485de68e2da45bcc9d`

```dockerfile
```

-	Layers:
	-	`sha256:8b3058a06babecced1a101d469e99bf910edf7c722601772756dcd21e4c7bd1c`  
		Last Modified: Sat, 19 Dec 2026 03:13:56 GMT  
		Size: 5.2 MB (5180610 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:07ec895edf225fcf28676a797fa003b5d5efef7de2365ce9a8a399a4f6ebe139`  
		Last Modified: Sat, 19 Dec 2026 03:13:56 GMT  
		Size: 14.4 KB (14421 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.8.1686-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:b4c9a33f1986a91d3784ac050b90d3b126d492108d0b403f51bbfb4ccb137122
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **237.3 MB (237314971 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ba992ee79bb0eb02f1451164afb364f89ba598f55cc083d53b60264ed4ca906`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:21:25 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:21:25 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:21:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:21:25 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:21:25 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:21:39 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:21:39 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:21:39 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e644b6c233112817346c7353ea44746488823f4ec52d0e9e9c6b3b36902c3f2d`  
		Last Modified: Sat, 19 Dec 2026 03:22:59 GMT  
		Size: 142.7 MB (142664244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2ca2983143487217aa9aad411315c8cb615e12f9101cb6964a063d0e82ff340`  
		Last Modified: Sat, 19 Dec 2026 03:22:58 GMT  
		Size: 66.5 MB (66495968 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:494ab84cfb9b2e72dd79d659da2fa61d2d1749b50dea8b336b0b3e77892d486e`  
		Last Modified: Sat, 19 Dec 2026 03:22:55 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:b715edd3ed3cef850517709d0e4a79399678431dfa9d06d34aaf38785c8c6e54
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5201528 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4e2ef47cd17d659af9fd2b8b6bda0c7fd0e2d41096dccf3d33a60b3a739806cf`

```dockerfile
```

-	Layers:
	-	`sha256:364e40bea5bdea9abbd80f3c1e98dfb823e23ad6eaf1dcc952e46d87205bc4a8`  
		Last Modified: Sat, 19 Dec 2026 03:22:55 GMT  
		Size: 5.2 MB (5186989 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:009b2ef4b382d45d00582f220731e39a86891ed33c407f3efc7d693eae30c0e7`  
		Last Modified: Sat, 19 Dec 2026 03:22:55 GMT  
		Size: 14.5 KB (14539 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.8.1686-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:58720578356f0586cc3198877a90fd1b12dfb21112f7eb76d78fbdef3f255fa4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **236.7 MB (236739469 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3890eac3d147fa3fd640adf56b1f2644f8f524e8c59c50b22f7d79070ae75193`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 10:03:50 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:03:50 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:03:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:03:50 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 10:03:51 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 10:15:27 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 10:15:27 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 10:15:27 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:fbd221c38139283867b43213e565333d03e80e13ea06e98d50f7efdac0381ae6`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 32.1 MB (32087386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:565ea638035448e2580d7452273321ddb413f91ff9cd147e97c8b47983679bc7`  
		Last Modified: Sat, 19 Dec 2026 10:07:55 GMT  
		Size: 132.3 MB (132316752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b0802c2b06f264a447ff27e531493655c8bf3bdb8d5767591482da6496acd32`  
		Last Modified: Sat, 19 Dec 2026 10:17:06 GMT  
		Size: 72.3 MB (72334687 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3c01e84d9b8a8d509ab3bff07cb738297d1eaed64d823435d9fb7b0cc5427ed`  
		Last Modified: Sat, 19 Dec 2026 10:17:04 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:f228b92b83923d97b3d089c86772f1c036b4cc08598bfd75955c98930bbf8821
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5197713 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32a5100b2f3f49286b9d6cb6f50f7fea14a12a254e22aa4f13fbb0729e399a77`

```dockerfile
```

-	Layers:
	-	`sha256:8f1e3afa13bc44c005071a7cd97d692838879d291cfa34272677eae5823ac80a`  
		Last Modified: Sat, 19 Dec 2026 10:17:04 GMT  
		Size: 5.2 MB (5184199 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bfde746c9495dbed4ddd8414f2928acd6ffb8f7c0d128988861f9f43ac8aa7ef`  
		Last Modified: Sat, 19 Dec 2026 10:17:04 GMT  
		Size: 13.5 KB (13514 bytes)  
		MIME: application/vnd.in-toto+json
