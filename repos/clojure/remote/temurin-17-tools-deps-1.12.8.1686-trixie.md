## `clojure:temurin-17-tools-deps-1.12.8.1686-trixie`

```console
$ docker pull clojure@sha256:107313e3d24d16be70d783b2e7f6dc3bc93e8db74b8c37fc02e51921d6f4e8d3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:0aea4a12e69312970c42fbabf519a1d93ac73ae01a775e0577ee72779aa9316f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **278.2 MB (278214991 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68ce779318d001ff5641c3929c7c9168fe69d52835ac0fbf120cea92401e3be5`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:14:43 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:14:43 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:14:43 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:14:43 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:14:43 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:14:58 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:14:58 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:14:58 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:14:58 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:14:58 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcf4048edbbc6c87c56aa11d98dd2f4e474c5476d732db293d0c9705535da26a`  
		Last Modified: Sat, 19 Dec 2026 03:16:03 GMT  
		Size: 146.1 MB (146114255 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3242e90a84feb35508c2222977776a6d7880e4bbb2aead209e9e86b82551ecc`  
		Last Modified: Sat, 19 Dec 2026 03:16:02 GMT  
		Size: 82.6 MB (82595201 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b975d2a19d3e697542959f60e885c9e18eeb9a438cf3ba8ebded21d1f59d93c8`  
		Last Modified: Sat, 19 Dec 2026 03:15:58 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5e84fb6a021b5684263dc3d6755d77682e7868f32616abe136530b60ce762c6`  
		Last Modified: Sat, 19 Dec 2026 03:15:58 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:ff7fc76793867d7f2f79a992eede5504e2b26c20b952de946135a99717668664
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7535288 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:161e0467b79154698e2f6e9fd0beec0df3623edae687b66fe7b0015bf47edd80`

```dockerfile
```

-	Layers:
	-	`sha256:520c62b8c3015d1445f890547218eb7a2b77a39988e9a2f2455da7500ec9679a`  
		Last Modified: Sat, 19 Dec 2026 03:15:58 GMT  
		Size: 7.5 MB (7519380 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e04d71060663f37cb0ba8726f3176739065337b3ad93bcad959572cc77aa2916`  
		Last Modified: Sat, 19 Dec 2026 03:15:58 GMT  
		Size: 15.9 KB (15908 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:e7d7bbabab309ef812d02db6795f421f5f4e89d9248ff903a9d12485206da413
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **277.3 MB (277278895 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c118cc58229ae05b579416322e074ca6aaae060470c9ae5f39ec91534b59812a`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:23:25 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:23:25 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:23:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:23:25 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:23:25 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:23:43 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:23:43 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:23:43 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:23:43 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:23:43 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cafe50574d1e73b915f0286edfeb30623d1ff6c421997e70e51c2a6c5de920a`  
		Last Modified: Sat, 19 Dec 2026 03:24:42 GMT  
		Size: 145.0 MB (144994632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f473c88121fa2f6c358e9e976b17d1ea541c7baeb5cc44a0875bc2382fa6ace`  
		Last Modified: Sat, 19 Dec 2026 03:24:41 GMT  
		Size: 82.4 MB (82414658 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55dbed800cf55d9a01dd092541ae828bc4c75f6f10423aa714dc205512a38772`  
		Last Modified: Sat, 19 Dec 2026 03:24:38 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b3e9228664aa0cf1e70fc1789a5556769978b0fcb60303b4d6edf6b0137e200`  
		Last Modified: Sat, 19 Dec 2026 03:24:38 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:28b3912b6a335ca4efa060ccfc29c42e85981639d75ac32ecee93aad7f36b2c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7541827 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65e36b197741fb5932158bc2e72b91fe461e753c2fbb76a68623011f51888b31`

```dockerfile
```

-	Layers:
	-	`sha256:3c6f3d137ecc51fcf64f4caf5de748daab1e672c2e3e8c03c7df936b41427f1c`  
		Last Modified: Sat, 19 Dec 2026 03:24:38 GMT  
		Size: 7.5 MB (7525801 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5debb365f37e8c75600485724e4d6c383501225556c13b5368dd62bacc3b192c`  
		Last Modified: Sat, 19 Dec 2026 03:24:38 GMT  
		Size: 16.0 KB (16026 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:9cb37abf0abc22ad7ad71d5f6a1f5a8586def03896344681d73981f08d78ca24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **289.9 MB (289933509 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b1751649c7fb3ee9ef23c71e513003315dbd464dfde03e7e75b105af8ad0ae42`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:09:12 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 08:09:12 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 08:09:12 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:09:12 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Wed, 02 Dec 2026 08:09:13 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:40:37 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:40:38 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:40:38 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:40:38 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:40:38 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3be4136c16389a999318e1e0c082c544bcd961db14cb25d03790a664a6a5e666`  
		Last Modified: Wed, 02 Dec 2026 08:12:23 GMT  
		Size: 144.9 MB (144893050 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:828c0a8798b6762fe1dca445370bad444f4eb535aa18ca8ed91bca6f61542bbb`  
		Last Modified: Mon, 07 Dec 2026 21:41:24 GMT  
		Size: 91.8 MB (91809073 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69293283c8ae95dba5b75f401cc4131b98a979a24b77a6beb7d8e292b598396c`  
		Last Modified: Mon, 07 Dec 2026 21:41:21 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9def831c6ca7bf005ee29fe21915f339d677960df775494b05473cb70a8b4f26`  
		Last Modified: Mon, 07 Dec 2026 21:41:21 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:bd669dfffa1170b9642e7ef0dd63431dfe8faaae447324d2235bd9d90f8eeec8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7495146 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:746181b2a71743e4a7cea3642de203f9ae2007918c29d6f3e82b3b696330318c`

```dockerfile
```

-	Layers:
	-	`sha256:e415152f976587556bb238ad24e493cdbd82fe530e99ea35ae88a46535d5ee0a`  
		Last Modified: Mon, 07 Dec 2026 21:41:21 GMT  
		Size: 7.5 MB (7479190 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:106a2f189efab096f250ed4949eea42b7102e9c9c976d010d90932851cb5e2d9`  
		Last Modified: Mon, 07 Dec 2026 21:41:21 GMT  
		Size: 16.0 KB (15956 bytes)  
		MIME: application/vnd.in-toto+json
