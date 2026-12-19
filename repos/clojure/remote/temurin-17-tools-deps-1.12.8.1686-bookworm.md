## `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm`

```console
$ docker pull clojure@sha256:2391687255ff28bcb50734daf7c1321b84bc8a8bfbf6c33e86a2b176c226d240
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
$ docker pull clojure@sha256:2a3e2069ae7e789b3a9b2fe059e48f5c2512d3811ae77f88f4997d36ef3c4a93
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **281.1 MB (281083985 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:51a35eb629f21e26f392132ea06090500543f20ee82739f170527fbb1b544a04`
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
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 10:17:53 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 10:26:49 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 10:26:51 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 10:26:51 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 10:26:51 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 10:26:51 GMT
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
	-	`sha256:9914f57e40ec0afe9128f2bb843c4bab42cb457959bcda2ebf4f3eeb2a174064`  
		Last Modified: Sat, 19 Dec 2026 10:28:14 GMT  
		Size: 83.8 MB (83822617 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dc1c3b82a7699c749ecf033f640fc62a0b5b6386cf6c7d541563f6a779266b4`  
		Last Modified: Sat, 19 Dec 2026 10:28:12 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6b163efbb39bf7852dbc059990a44f4a3a7f558980a2ea9e142aa9d7453d0bc`  
		Last Modified: Sat, 19 Dec 2026 10:28:12 GMT  
		Size: 894.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:aa34b05ed5e40b7d8783c64c1bd62de58aea1928f6b42eb0bff525f12d9ebbfd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7441860 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb42967ce72193249a7478f23441e302384b92c8c4902d5dbc17ec409d59f918`

```dockerfile
```

-	Layers:
	-	`sha256:63f106853337f5f6ab927e47918cdf68c1951415d75fe2773f2783c89f532e48`  
		Last Modified: Sat, 19 Dec 2026 10:28:12 GMT  
		Size: 7.4 MB (7425880 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e65ec82eb72a9905014945269d33f094d13be53c38224a29142151e9e7b28c09`  
		Last Modified: Sat, 19 Dec 2026 10:28:11 GMT  
		Size: 16.0 KB (15980 bytes)  
		MIME: application/vnd.in-toto+json
