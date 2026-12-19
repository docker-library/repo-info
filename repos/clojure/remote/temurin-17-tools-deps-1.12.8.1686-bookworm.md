## `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm`

```console
$ docker pull clojure@sha256:9cca887a839dcbc7ca8bbd1f8d65fc1c3c6011abf33b97488e18848f17843ccc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:ca257c188899bf2db828075fd0ae2185aa1e0ca8b9ec716f0c4d9918058184d1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **272.7 MB (272653976 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55099c21362be84514c792868d0e6f94922084af395d859a3a9fd1d9fb267e77`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:14:34 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:14:34 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:14:34 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:14:34 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:14:34 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:14:48 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:14:49 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:14:49 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:14:49 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:14:49 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9289b88b3d61bf632afc97cbf18b60bb02485517a3e0f3b620767261876215a`  
		Last Modified: Sat, 19 Dec 2026 03:15:36 GMT  
		Size: 146.1 MB (146114255 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35c7915945c6bd54a6ffcd3267b46e8c491b9ab79019dff08a167203049851dc`  
		Last Modified: Sat, 19 Dec 2026 03:15:34 GMT  
		Size: 78.0 MB (78004407 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b0f0037419b42ad163422b0357d7903304f31ac2eecdad8b0bfcbcd3ec4e617`  
		Last Modified: Sat, 19 Dec 2026 03:15:31 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8f6f32b8631a40047dafe7851e1532520be6a19a99ac9d14e515bcbd10a3597`  
		Last Modified: Sat, 19 Dec 2026 03:15:31 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:426a11be392adda85ec754156038dd6ab53f9d384c75be5795fa1e8ade8fb1cd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7437554 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:23bd44e7ba63a13557994003ba982b32b62886c95e00297d804858a1b0f8c084`

```dockerfile
```

-	Layers:
	-	`sha256:56956c9cb533ff642bdc21926bbb2c08a5833e658a31a910d2133d9e289a22a3`  
		Last Modified: Sat, 19 Dec 2026 03:15:31 GMT  
		Size: 7.4 MB (7421622 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b881e3438fa18db45e9cf1da2f537e7e519073baae14969177f7358efec69def`  
		Last Modified: Sat, 19 Dec 2026 03:15:31 GMT  
		Size: 15.9 KB (15932 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:fea2afff45bfc8f87b138c39b750d869b3308b6e82d43880299d0174d4f99137
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **271.4 MB (271412605 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a726c8c001ed521bc278d836cf01b133587c2366a09fb607845b081ebfa5bba`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:23:20 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:23:20 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:23:20 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:23:20 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:23:20 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:23:34 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:23:34 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:23:34 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:23:34 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:23:34 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e0420957825363f9815bedefe51fd04781394ab6cf0d3e0b4424c8eaf860a0b`  
		Last Modified: Sat, 19 Dec 2026 03:24:29 GMT  
		Size: 145.0 MB (144994587 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7330482f80ea0e4cdfad23dad44f4d05e3f2276e8f2b3853a749a988daf179fe`  
		Last Modified: Sat, 19 Dec 2026 03:24:28 GMT  
		Size: 78.0 MB (77985139 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30c13c6cd3838b60448fea1d3908f166e529aa476c48f5a2d340e88a18aa503b`  
		Last Modified: Sat, 19 Dec 2026 03:24:25 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d20e6583914a175a59aa3dcdbe74d895d2bfc1165b330469cc4d2868a4d40378`  
		Last Modified: Sat, 19 Dec 2026 03:24:25 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:656f55477319126a8e452428efea74939b7e059d7fd89acb7a0a3b21f0318c3f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7443434 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:54ac87c8e2354ef118b879a3ca3a7205d1aae6c306c8fa981c25977740bce1ac`

```dockerfile
```

-	Layers:
	-	`sha256:c60fcca04906493869d59b053d2ecb2f1d8c7ff9d1b2b2ecc5993f81046942b5`  
		Last Modified: Sat, 19 Dec 2026 03:24:25 GMT  
		Size: 7.4 MB (7427385 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e7ec76e69e4a43389b1c9d258b65d509a3f67eb4b5eac4bc3a4b86e49a2d1e06`  
		Last Modified: Sat, 19 Dec 2026 03:24:25 GMT  
		Size: 16.0 KB (16049 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:e5b28187efaea694d99f9d1394580db192487c62e145dedb58cd1280e0fd4df4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **281.1 MB (281085734 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc6077fb4b9b07c935e90197c3fcb226b9b6fe0c4c269313a7f43ca02b4678c3`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 08:05:27 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 08:05:27 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 08:05:27 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:05:27 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Wed, 02 Dec 2026 08:05:28 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:37:33 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:37:33 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:37:33 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:37:33 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:37:33 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab9faf326baa0b75e714ccd8fddf6ea2dda67789ae545ecf7f746a2968bd0b88`  
		Last Modified: Wed, 02 Dec 2026 08:08:28 GMT  
		Size: 144.9 MB (144893060 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9b5186fe2ce578160343a0cfaf10a4b4ad0652c5dd7174130b7fe4b99948b98`  
		Last Modified: Mon, 07 Dec 2026 21:38:14 GMT  
		Size: 83.8 MB (83822628 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31029e7a808ad1b812fcc236fb2ba4a8ef8b4384146d8d7b352f7fabf38a9ef4`  
		Last Modified: Mon, 07 Dec 2026 21:38:12 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a4115c283b7b16e875bd21a4376e3ea099b7bff68937f58e304a8ef405b4f99`  
		Last Modified: Mon, 07 Dec 2026 21:38:12 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:2cd60512d6d60cc0ea4eeac00c3a5600560cdbf38413a3b781be431861d97508
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7398607 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c58069fdbd4a826e78fef0943cc3b6f9547f46886d7f0f2e6529fff7e1b2ab3`

```dockerfile
```

-	Layers:
	-	`sha256:4b5a7b08e6ca2969977382639853f18f9ae56149c541a9dbdf06bee4013fe85f`  
		Last Modified: Mon, 07 Dec 2026 21:38:12 GMT  
		Size: 7.4 MB (7382627 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0190da76465b06000c523c2050c9a91cb6a395c095900c23246399ebaefd19dd`  
		Last Modified: Mon, 07 Dec 2026 21:38:11 GMT  
		Size: 16.0 KB (15980 bytes)  
		MIME: application/vnd.in-toto+json
