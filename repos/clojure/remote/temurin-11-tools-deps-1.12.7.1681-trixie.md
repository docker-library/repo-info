## `clojure:temurin-11-tools-deps-1.12.7.1681-trixie`

```console
$ docker pull clojure@sha256:ac2720b8ec04dca9f858582f6404f41c4130f131eac9d338a0beee0eba789290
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
$ docker pull clojure@sha256:4afba573a9e579089a1d7109970d15f139aa82aea80de83a0247e104bb2ed695
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **277.9 MB (277938036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e2d9a2a300ff6caf1192f0cbaa9a5804f4b592b96b647f439bfd36840504069b`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:11:59 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:11:59 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:11:59 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:11:59 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:11:59 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:12:15 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:12:15 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:12:15 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df2af6a993104bc558fc04ede6bc03906fe366738d33505212cf4e5ba79bdd13`  
		Last Modified: Mon, 30 Nov 2026 20:12:41 GMT  
		Size: 145.9 MB (145945506 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6495df42337cb50ade64a7ebdbc77b0a76da9c72ee151866ede81ffed3fc3705`  
		Last Modified: Mon, 30 Nov 2026 20:12:39 GMT  
		Size: 82.6 MB (82582600 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a6bf77e5ec8868585857768f74e8316988cb875e6bf93973aea49ddda832994`  
		Last Modified: Mon, 30 Nov 2026 20:12:35 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:aa108f95366d13f0528c8b2b8dc08307bdc56ecee50748c81f3c547dd8489d4e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7509870 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:329e56d0fce3391ce6846d8f6c7d93b85f6c64c62b79f40a84ef2a0fd0074d12`

```dockerfile
```

-	Layers:
	-	`sha256:2aeb551a04048c900cf4fb68d1420ac204dc4eb059f510d68f010d5dfc1c94c2`  
		Last Modified: Mon, 30 Nov 2026 20:12:35 GMT  
		Size: 7.5 MB (7495531 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1c7ad3df8fee16fb6fbd176b0830158a87906f9265ab8ee6b44cf6fea0649cf9`  
		Last Modified: Mon, 30 Nov 2026 20:12:35 GMT  
		Size: 14.3 KB (14339 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.7.1681-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:82908a44ad13a1f03a41a41ebe86642a9aa7b76212dc56a72c3f37095b241162
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **274.8 MB (274846383 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5118b684c21af1ae697fd1c4337f240e19feae570ce0b82aa864d7e925e3f95`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:05:44 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:05:44 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:05:44 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:05:44 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:05:44 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:06:02 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:06:02 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:06:02 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5f9fd8c76e4e7ccc9401fa71974fd5c11c53bf5a3c1b82bd4a900a65187a64e`  
		Last Modified: Mon, 30 Nov 2026 20:06:25 GMT  
		Size: 142.7 MB (142663889 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0dce5b1b5e7b36f621d656dd80ca718628d5a0d0348a922cb4c30dba028dec5`  
		Last Modified: Mon, 30 Nov 2026 20:06:24 GMT  
		Size: 82.4 MB (82411764 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:084244c58960e0ba1852962746135eb12913eb179c5a0bc8d07cfafbdbc91ea9`  
		Last Modified: Mon, 30 Nov 2026 20:06:21 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:65b34e2bc2be8a8ca844acafd41d651ea5c9d29b6e95de3d7800d0696d39a531
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7516999 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f706cb0281d72e6f2753444996ba782aa4d34f06794464e0840e2e7bcbd4437`

```dockerfile
```

-	Layers:
	-	`sha256:6859e425cf97a0c1599290bc8fbdcc6f0ae6a664abdae99cdf4ef7b5a138b3ac`  
		Last Modified: Mon, 30 Nov 2026 20:06:21 GMT  
		Size: 7.5 MB (7502542 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2219deaa7ae840341bf764045d092d5d49c42ddf31661f7801eeba90071224a8`  
		Last Modified: Mon, 30 Nov 2026 20:06:21 GMT  
		Size: 14.5 KB (14457 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.7.1681-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:f94ecc20ac9dce8988222d23e833d87120408d2bf6fb7380caaa71f30d4a67c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.6 MB (273550404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bcb700959a5c9a467b6eb8368d22930ce7a6fec8941a5dbb9af4122b7556094`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:52:08 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:52:08 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:52:08 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:52:08 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:52:09 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:59:57 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:59:57 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:59:57 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e69f27bfafc8c2281be41d4778580394020ed5f59030b8a5707da47729d05089`  
		Last Modified: Mon, 30 Nov 2026 20:56:13 GMT  
		Size: 132.3 MB (132316290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33dbef0e580ec92d5d649bbdeb65dda4bf3f5bd33a6e9b9651e91e29113acf7d`  
		Last Modified: Mon, 30 Nov 2026 21:00:41 GMT  
		Size: 88.0 MB (88003624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6deac07c1d7303bd1aaea46dabaf7c706bf4a3606f5e0a7c725975664aff586`  
		Last Modified: Mon, 30 Nov 2026 21:00:37 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:8e6054c3542e0b25c738e7adba0e0c5958d614603bb58a7decb8560defe22b90
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7512472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:58a13bc3c935bb2f10975015f7f6709a05bc5a33b910ef176e7a6cac94a65648`

```dockerfile
```

-	Layers:
	-	`sha256:e23038d495148d0eec8b62382011522f292cc9ec7559011703e98a06ba6cfb13`  
		Last Modified: Mon, 30 Nov 2026 21:00:37 GMT  
		Size: 7.5 MB (7498085 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c407a9598a67d2c990a15551ab55bf58343201db0ec3e2956af1fafdc814de4b`  
		Last Modified: Mon, 30 Nov 2026 21:00:37 GMT  
		Size: 14.4 KB (14387 bytes)  
		MIME: application/vnd.in-toto+json
