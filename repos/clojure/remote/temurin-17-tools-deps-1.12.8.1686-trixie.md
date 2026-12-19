## `clojure:temurin-17-tools-deps-1.12.8.1686-trixie`

```console
$ docker pull clojure@sha256:9de5784d75781eae09bcd7cff4beb834367eb2a2a642d95ea89009f17b834780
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
$ docker pull clojure@sha256:3c22d0328e3d46d83eddfe55da7b54e2e5442d337415791e6f201ffeeb18ee14
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **286.2 MB (286229013 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bc4399e107917ece0e7b433f17c9e07f7e652691d97c5820eacabbe35cc0adc`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:22:05 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:22:05 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:22:05 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:22:05 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 10:22:06 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 10:29:05 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 10:29:07 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 10:29:08 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 10:29:08 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 10:29:08 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3088b4d739964053a820eb3703c25b621edb06782c5084d70c8c0aa02edbafb4`  
		Last Modified: Sat, 19 Dec 2026 10:26:06 GMT  
		Size: 144.9 MB (144893052 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5a09c48bb12f29c78b4ec808f8c5bf8abc0ee9b3c250c2555777ea11a07e28a`  
		Last Modified: Sat, 19 Dec 2026 10:30:23 GMT  
		Size: 88.0 MB (88021424 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e46b3d7f28c76dbdf8a73924e90ba2e1b746a3ec9722fdb336d2860178638e72`  
		Last Modified: Sat, 19 Dec 2026 10:30:20 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec2b043d5b69612b5bbb361e2f91f0b174cab3216b754badd6ce48ba8d949cf7`  
		Last Modified: Sat, 19 Dec 2026 10:30:20 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:5bffe9f690c4be027191659a48c30b15c987faa89f6d67a65404caa4271f6d49
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7538793 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c376abeb7a5b1f429465e565cb16e3f577bba6480bd815aa77d1e6e27605633`

```dockerfile
```

-	Layers:
	-	`sha256:47f96d56accbb38ffb033c329a8f6d1198ef2dcd7f7aef693094db6b11b43d3f`  
		Last Modified: Sat, 19 Dec 2026 10:30:20 GMT  
		Size: 7.5 MB (7522837 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4030d8e8ed4dd9b31e2f67a0f1e2cdee20fc4d6afd25b86c6f3cecad5e46beda`  
		Last Modified: Sat, 19 Dec 2026 10:30:20 GMT  
		Size: 16.0 KB (15956 bytes)  
		MIME: application/vnd.in-toto+json
