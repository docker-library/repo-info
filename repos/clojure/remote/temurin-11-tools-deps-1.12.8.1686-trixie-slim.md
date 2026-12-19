## `clojure:temurin-11-tools-deps-1.12.8.1686-trixie-slim`

```console
$ docker pull clojure@sha256:b3f58747a4d5d555eea01653e7266f81ea29435a51926934bcbc3cb758f97a16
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
$ docker pull clojure@sha256:48298188a16a1261575bfd3d73ecc13b0bd3ee2ab4318e2a358085d05ce19e50
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.5 MB (240478006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98969de29bd3da27dc3d424eae663c0829a8ea81c2d7da58b48a4dd33654abd8`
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
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 10:08:24 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 10:18:01 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 10:18:03 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 10:18:03 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f99a83c65270ca7d0fe31c76f4ebd05fc487bc5a2b2b30c64aef3c925ec44058`  
		Last Modified: Sat, 19 Dec 2026 10:12:56 GMT  
		Size: 132.3 MB (132316753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b213388e81d646f9fe0ebdef707e3e14cf00c35fef9ba9956e30d4593fd74be`  
		Last Modified: Sat, 19 Dec 2026 10:19:18 GMT  
		Size: 74.4 MB (74422270 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fa73604e531088cae96899dd73577080ba6343835fbb21dcb167c068a405d4e`  
		Last Modified: Sat, 19 Dec 2026 10:19:16 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:c7bfff20f995f6ec207702d4f0fa59704e02fbd0414b627d466af11afaa4408e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5341282 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bddbe9ff20c29f4776bac783d57598d451cf903a05365eedc0dea5a065ffd4cc`

```dockerfile
```

-	Layers:
	-	`sha256:3230e6dd0b5f9f40d4dd0ce7a96d0a71189c07c600fffa72091bf8ba07016f2b`  
		Last Modified: Sat, 19 Dec 2026 10:19:16 GMT  
		Size: 5.3 MB (5327792 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:49478a5cc4a8ae1be41204c6ded31794ad3d15f433da7c4c5c34a2c18fc7ed86`  
		Last Modified: Sat, 19 Dec 2026 10:19:15 GMT  
		Size: 13.5 KB (13490 bytes)  
		MIME: application/vnd.in-toto+json
