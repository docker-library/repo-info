## `clojure:temurin-27-tools-deps-1.12.8.1686-trixie-slim`

```console
$ docker pull clojure@sha256:6e4143d72e14cd6143547100fd1091398a6ce94fa4619275ce50a16bc2d72d7e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:7085b6107b0cf5aecc4e444d4ada1e2589bc401841e058297745bd44c860a502
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **195.5 MB (195462325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:911033fef436ba08a38fe9ee6bf4b73993755c073241f08e0b5d0fdabb1a68eb`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 07 Dec 2026 21:31:21 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:31:21 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:31:21 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:31:21 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:31:21 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:31:39 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:31:39 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:31:39 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:31:39 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:31:39 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67cbe41a0678a8e147c446e50575fd3b1216fdeca59167aec442f9204ddceb94`  
		Last Modified: Mon, 07 Dec 2026 21:32:01 GMT  
		Size: 93.6 MB (93649636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5030eafddcd70df2febf70f3f374a43804bf519a2625663993ea1065279d620`  
		Last Modified: Mon, 07 Dec 2026 21:32:00 GMT  
		Size: 72.0 MB (71968969 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1216dcf13c78608ec2713f41cc1a80c5a2a2400da1a21e19cfcdcf816bf57ab`  
		Last Modified: Mon, 07 Dec 2026 21:31:57 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4993d82bf60d645486b7d9c5cdea1fc55761d096afcb45068ff29a666b59d3b`  
		Last Modified: Mon, 07 Dec 2026 21:31:57 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:7ad126933b85b78e3125a459dea83cf4e804b79c22f28ee4f4ca272b3812ec1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5241724 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4d534f091a4b2e37cd80e0aecf78b8b5197164fa618acccc96866fbe30de37f1`

```dockerfile
```

-	Layers:
	-	`sha256:5cd271a431259dbd3df1a1718e57c624fa5cccd5d3a5aea831dc6efe0e3d5dcf`  
		Last Modified: Mon, 07 Dec 2026 21:31:58 GMT  
		Size: 5.2 MB (5225765 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d04fbaf5f211d8b82b1b49406c5fbafd9799337977ec0fe64600e0694fc67d51`  
		Last Modified: Mon, 07 Dec 2026 21:31:57 GMT  
		Size: 16.0 KB (15959 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:6e67b150d99827b2a95780501b6990299a73ba2564843528ee95753450cd3f01
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **195.0 MB (195007651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0bf84ac3556486f8dda3d13b9161b17f80ad707aef40cf7c845df33d8113533e`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 07 Dec 2026 21:31:12 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:31:12 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:31:12 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:31:12 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:31:12 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:31:31 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:31:31 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:31:31 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:31:31 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:31:31 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a45b64a531ea623b155afc0708c7d6ddb22f0978c8285a970051d2cb8e61ed2`  
		Last Modified: Mon, 07 Dec 2026 21:31:52 GMT  
		Size: 92.7 MB (92662980 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:436c42a685e5572c6b77850e77dc7aaa7656d2450130f1f81b8ceffafd416f0a`  
		Last Modified: Mon, 07 Dec 2026 21:31:52 GMT  
		Size: 72.1 MB (72145096 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7930e0a6c80bde0177bf51307d45397c66663c27afbfc71f6ba37b19a7f80b0`  
		Last Modified: Mon, 07 Dec 2026 21:31:49 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2fa49fc5e78432ee2c714ef007497ae806f71a74f257ab89253a415980c7337c`  
		Last Modified: Mon, 07 Dec 2026 21:31:49 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:025caabfed61d401df9924015a21cf4a8a96712dfddc26bb3a434a89aa0e15f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5247600 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0fdf78240ab9ad40ddc51c767405bf45d57419704eba5ac84939cadce0c966e2`

```dockerfile
```

-	Layers:
	-	`sha256:71aff8fe5f3729d1d38a916f8651eade8fac72f4ee3b132c4fbcdbb087afaa34`  
		Last Modified: Mon, 07 Dec 2026 21:31:49 GMT  
		Size: 5.2 MB (5231523 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f5ee37e65d4ff3f2db85178cca64c3d60814720014bb99283d8d096a77accf3`  
		Last Modified: Mon, 07 Dec 2026 21:31:49 GMT  
		Size: 16.1 KB (16077 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:c43e873446dd8da4fedc9ee6659356ce40b7c7f9ceb0695e5e42cbf659388953
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **203.2 MB (203214162 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e324d2db122c9c835b5460e9cd4b9766002c3d7ba1b221c93d4dd0338d73cb52`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 23:35:06 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 23:35:06 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 23:35:06 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 23:35:06 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 30 Nov 2026 23:35:06 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:54:29 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:54:30 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:54:30 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:54:30 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:54:30 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db4eeb4d5ba4fcd11281129df60326fc55fc21b6942a21ce86a014ccf122bf19`  
		Last Modified: Mon, 30 Nov 2026 23:38:26 GMT  
		Size: 91.9 MB (91933300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a5ea16f5fd304b953c8e1e7e7bbebd290d12914419d733220c7b50a29d966cd`  
		Last Modified: Mon, 07 Dec 2026 21:55:09 GMT  
		Size: 77.6 MB (77626682 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:321051c0cc9121937cad3d21a861bd8e16eb7243d183953903b9e436b3be40e3`  
		Last Modified: Mon, 07 Dec 2026 21:55:06 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0003312be2090c194d6b3b690622beb44fafaffad05bca00f8b202b15c5a3294`  
		Last Modified: Mon, 07 Dec 2026 21:55:06 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:33972f2091078b6675b6523fedb7e6eaf49f66960b6995b6d0cb8cc62cc23e40
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5228218 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98774a51b502494a1f04149baa9b592f7a91ce7b88e93306a334ea259e7811f6`

```dockerfile
```

-	Layers:
	-	`sha256:2b06cfc2f609b59e62c78797ed8ee369a53f22d9ab0f61373720564d33ecb02b`  
		Last Modified: Mon, 07 Dec 2026 21:55:06 GMT  
		Size: 5.2 MB (5212211 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:edd62a418bf757143ac00acb23ef18ce8e1fad4270f4cf3a98ff449468aed736`  
		Last Modified: Mon, 07 Dec 2026 21:55:06 GMT  
		Size: 16.0 KB (16007 bytes)  
		MIME: application/vnd.in-toto+json
