## `clojure:temurin-11-tools-deps-1.12.7.1681-trixie`

```console
$ docker pull clojure@sha256:c4e8aa773ac4a1c765fa2de1de938ff6c8d9939e07a42c2d656359dc00e989be
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-tools-deps-1.12.7.1681-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:3d4a10c8a0c0730b8f350223dbc4d19ceb5e659e9752cd7de4cbc400d096c0b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **277.9 MB (277938472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:891f1734fdc0929cda674af43ef90938c3346e12ee9a7b77de30c497d02ca2f5`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:31:08 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:31:08 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:31:08 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:31:08 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:31:08 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:31:25 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:31:25 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:31:25 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e1e374b6547a04ff723dbc6e31ab9b6697d3bd85f7d2e8036d4864bf97db536`  
		Last Modified: Wed, 02 Dec 2026 06:31:48 GMT  
		Size: 145.9 MB (145945795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f976c9452002dd9e8f59ac042ce12d526235d757a6ddfcc35c6c3ecb19ae622c`  
		Last Modified: Wed, 02 Dec 2026 06:31:47 GMT  
		Size: 82.6 MB (82582747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06e693cde49028d2094322996219224c6a1f18217b2c9f776fdcb5948da4e1a8`  
		Last Modified: Wed, 02 Dec 2026 06:31:44 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:37e0d1b8ab43c230f1978dcbdd9d59c5b480a809161d606d35cec39cde0297fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7509870 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1489b8218cbc7020c9ca2e7cc4f4cb8742d7664fe1b1b7809663f84557c5d200`

```dockerfile
```

-	Layers:
	-	`sha256:83a486f29ccfdfb9095cbbafd165e24da5102469f499c33ecd6df3de4463e6f8`  
		Last Modified: Wed, 02 Dec 2026 06:31:44 GMT  
		Size: 7.5 MB (7495531 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6083c1142abbe4f09b3c35c45c1b3150bf4fe19fe39110e9d681a0a8cdbc4402`  
		Last Modified: Wed, 02 Dec 2026 06:31:44 GMT  
		Size: 14.3 KB (14339 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.7.1681-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:e9c7daff3134ea676f48bb9ceb266c5e16a777436f0d1592d731144b77f5a16c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **274.8 MB (274846694 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8bdc948808d6ee56bd0a1d8fda4bc00d7e238c6440c22f905e245201e190c0e`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:31:27 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:31:27 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:31:27 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:31:27 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:31:27 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:31:45 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:31:45 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:31:45 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4681393232e14fd525d225e247d9761481396260c8634cc0484ead6d72c3076`  
		Last Modified: Wed, 02 Dec 2026 06:32:08 GMT  
		Size: 142.7 MB (142664283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d51982a796e51602aa4bf297d099e0e9e48e36e640ad7f83198be07f943cb013`  
		Last Modified: Wed, 02 Dec 2026 06:32:07 GMT  
		Size: 82.4 MB (82411682 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe67771324e56d7f53a6c489b8f831454fcb521e223bf7586374bd0957c268f7`  
		Last Modified: Wed, 02 Dec 2026 06:32:03 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:18a8de4bb634afb19bd1fe6571caac90e802c1eda9bf19e740b54d3dd8d73951
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7516998 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea06af43577701ea9b6ca6446207971311db3cd82cfa27a1e0f41935e3275e3a`

```dockerfile
```

-	Layers:
	-	`sha256:34f07faeb066311c9b6377fcdacb04b9ab6b8468ec681b9d695823afe8e1ae29`  
		Last Modified: Wed, 02 Dec 2026 06:32:04 GMT  
		Size: 7.5 MB (7502542 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f7ec0b46b88079758dec06c393d4e0cc3398189c14058fa94ccf797822e71aaa`  
		Last Modified: Wed, 02 Dec 2026 06:32:03 GMT  
		Size: 14.5 KB (14456 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.7.1681-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:23f07737c0c7a3da88a6bda8ea9bce90a4abb20ea6d3d3e87efb0c025fc7ff46
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.6 MB (273550866 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee1af4f0a7055e1265096c705d62e0e2052a074a69de8c733757be5092a8b7d5`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 07:57:18 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 07:57:18 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 07:57:18 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 07:57:18 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 07:57:18 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 08:04:29 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 08:04:30 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 08:04:30 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a82844c8b61c7b59de1c2c65cff7e9b55eb3a4784b0719d75c60fed14ba55260`  
		Last Modified: Wed, 02 Dec 2026 08:00:40 GMT  
		Size: 132.3 MB (132316738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed5233f3eed9f38c13a03423056197ed7d7ec978908408f21edfb783e992eacc`  
		Last Modified: Wed, 02 Dec 2026 08:05:11 GMT  
		Size: 88.0 MB (88003639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7bb896f027b913ace9fea921634440c742cb12913cfcd9831d08513cc4bc1c4`  
		Last Modified: Wed, 02 Dec 2026 08:05:08 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:41d2f56f87a1aa2860a67c8beade19eb494725ca782b9d297305c3367ad93bd5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7512472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ffad2f65e0f0ee816aeab675a9000773c013fe9a85c6cb71236cbe6c9d3ed08e`

```dockerfile
```

-	Layers:
	-	`sha256:a88df92b823c78d7a3e8088fe7a9d29280bd1d6ffe2ad2f7bbabaed95507ca1c`  
		Last Modified: Wed, 02 Dec 2026 08:05:09 GMT  
		Size: 7.5 MB (7498085 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5cffef9559ef6332a1924cabd3e588afd6a2f0b5189fc0a874ffd71b8dbd122a`  
		Last Modified: Wed, 02 Dec 2026 08:05:08 GMT  
		Size: 14.4 KB (14387 bytes)  
		MIME: application/vnd.in-toto+json
