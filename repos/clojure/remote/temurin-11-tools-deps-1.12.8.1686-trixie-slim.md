## `clojure:temurin-11-tools-deps-1.12.8.1686-trixie-slim`

```console
$ docker pull clojure@sha256:4e5f4cd1c1dfbfd187f6730816ca78d027df72fe00b85d77cbc1ff0508e47095
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-tools-deps-1.12.8.1686-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:63a7420183bcbd01c527578f8c3ddd037e5a9f6d5576d8ed1d9d18a9aebbdf97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.9 MB (244866794 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c5a69c542cab1071df125b0b49f4c54f68f0a65ecbe7f46c506525b8f831e350`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:13:23 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:13:23 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:13:23 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:13:23 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:13:23 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:13:38 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:13:38 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:13:38 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c492682c8e92d0bd38f8def6d155bb7b9fd7cd0e928d805ff656e5fcab57dde7`  
		Last Modified: Sat, 19 Dec 2026 03:14:29 GMT  
		Size: 145.9 MB (145945779 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eee52d67bd1155e726913f2ee6c971a351673220d5d8217e74f7f969b393d970`  
		Last Modified: Sat, 19 Dec 2026 03:14:29 GMT  
		Size: 69.0 MB (68990556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdf0adabbf95fd30fa501ca64fce59608669712123ec4c004ef0c54f7f8175f1`  
		Last Modified: Sat, 19 Dec 2026 03:14:25 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:3285e2a76f62c9cc3ca6696331e63f5d074e9f670255c86a95d437861f7c0486
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5339389 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b08f599781e47ba2292f5f3058937c56f3abff6b55d11782b6a4ea4d180d28fd`

```dockerfile
```

-	Layers:
	-	`sha256:e649d6aa5fc9cf81d0cf5981482625150f0d1cb5015976d9b3f244a823307fae`  
		Last Modified: Sat, 19 Dec 2026 03:14:25 GMT  
		Size: 5.3 MB (5324994 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:28a52620f47fe943288a1d091a1531b3751f4495d750b4212d12fa011ed7e716`  
		Last Modified: Sat, 19 Dec 2026 03:14:25 GMT  
		Size: 14.4 KB (14395 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.8.1686-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:3108afca312b1bf2f23ce1cd8c59005e7364a6ebcf0bc0566a2c2ebe9e5430b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **241.8 MB (241759489 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a261e14ca0e95d1aed81c9e0cf6a3fd112dc456d0d2c078addbc9aaea71d6bfe`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:22:23 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:22:23 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:22:23 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:22:23 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:22:23 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:22:40 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:22:40 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:22:40 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00170eb43bbb534677fb0ed136a210a31eea8c5eba7782dd21abea45809c3e5b`  
		Last Modified: Sat, 19 Dec 2026 03:23:40 GMT  
		Size: 142.7 MB (142664205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a31967c37be11a816fc24f7ca2e3a8b62ddf66a5e1198852cf9df84930eb6e0b`  
		Last Modified: Sat, 19 Dec 2026 03:23:38 GMT  
		Size: 68.8 MB (68810351 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a80d00482e6de0efd15454fa51afc4e28bcf2347a734f6eed0d909790ca6888c`  
		Last Modified: Sat, 19 Dec 2026 03:23:35 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:60d47b08975b9f880d360bbe682e164dadc29822c8b1080de1ab063361d123ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5345916 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2acc24e2f1aaf4fa5901dd53a6cd0ef56427dacbcca882ddb009e022a21087a6`

```dockerfile
```

-	Layers:
	-	`sha256:1d62d094f6c4cd3bd55dd6901e2045759aeefa073a0834bb6a5b71a6853c4571`  
		Last Modified: Sat, 19 Dec 2026 03:23:36 GMT  
		Size: 5.3 MB (5331401 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:780056a4c623cc288c90dafda7e69214f49f8b0d4d037b307a04cbad06fdbf34`  
		Last Modified: Sat, 19 Dec 2026 03:23:35 GMT  
		Size: 14.5 KB (14515 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.8.1686-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:574a303bff5a85a360d8070d679143b7ad8f3155362c59f30d8c4c6ebd3cc353
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **243.6 MB (243596696 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:03d2494e6c332728773b8a316531b316a309cac6bf50f34a254f35c08ceb63b2`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 07:59:30 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 07:59:30 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 07:59:30 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 07:59:30 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Wed, 02 Dec 2026 07:59:30 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:36:48 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:36:49 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:36:49 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b19eaac82258749795d4d9c12523fd02a93dc53aa4a844f947244b082858b4b`  
		Last Modified: Wed, 02 Dec 2026 08:02:52 GMT  
		Size: 132.3 MB (132316738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c630e8bf28448515d869517d02e203a74bafb334bc0ed51c3d401c1781b8193a`  
		Last Modified: Mon, 07 Dec 2026 21:37:27 GMT  
		Size: 77.6 MB (77626676 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52dc43eb4efef95f3bb34e6d2401b88c8071723ec01ccfb0ccfc552290666eb1`  
		Last Modified: Mon, 07 Dec 2026 21:37:25 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:2f949380da973d6caacc8e7f5ef929f1b20ff9ba8e81d16b74eadf572da9524c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5298589 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0369eb59eb88d833e98529f6405ce5cb3a746f7e25b4511f9352862391905786`

```dockerfile
```

-	Layers:
	-	`sha256:f985465099c1094f6e76a6911c066542e1bcad5a05ed44617110b0aa4b7d6dc9`  
		Last Modified: Mon, 07 Dec 2026 21:37:25 GMT  
		Size: 5.3 MB (5284145 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:78cbe836fea0897a1be36137133b11c491f7998928814de972d0fec3ba3fe517`  
		Last Modified: Mon, 07 Dec 2026 21:37:25 GMT  
		Size: 14.4 KB (14444 bytes)  
		MIME: application/vnd.in-toto+json
