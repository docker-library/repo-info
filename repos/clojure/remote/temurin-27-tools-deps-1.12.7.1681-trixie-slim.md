## `clojure:temurin-27-tools-deps-1.12.7.1681-trixie-slim`

```console
$ docker pull clojure@sha256:a915a16f370fe1fa17ec1af7bdc57f201207c039b431cf91abe0fe468e3f89b4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:14c23d4fb5e7b9b3be99fadb0cb465a0a5e130708780697c250b971d5d359185
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **192.5 MB (192483305 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1eaff3295d143afb45d90937c571c1a02365a5845eee94e39b971d8a050af863`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:16:27 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:16:27 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:16:27 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:16:27 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:16:27 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:16:43 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:16:43 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:16:43 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:16:43 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:16:43 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1bf3b821e2833a4bfb95e28ae0afd7717b4a458d24f3dbe05ae93042d9c5b89`  
		Last Modified: Mon, 30 Nov 2026 20:17:03 GMT  
		Size: 93.6 MB (93649635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:796a2a7deabb644273d8bb8a526d2d0b948654feeb28d58b466f01cd91b639b1`  
		Last Modified: Mon, 30 Nov 2026 20:17:02 GMT  
		Size: 69.0 MB (68989947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2acd5a93eee4885dd456313e7e1d7be8996cff5a2364e8923c3eb4d5cde5525d`  
		Last Modified: Mon, 30 Nov 2026 20:16:59 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b45032f2245cb4874f15e281ebb47348285bf6cce50778c9400e033e04d8ff7d`  
		Last Modified: Mon, 30 Nov 2026 20:16:59 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:60bfbaddb8cc9e18b8136106a183806173c4d9caf60c978b9acc184cdeb6191e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5241718 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fec750c9b3ab6913d4f23891b37af46af0ce101cac6ea33e00acd39d6503205`

```dockerfile
```

-	Layers:
	-	`sha256:a6f4fefe2c3854c60ca26457769dd9c55eaadd18b188c92cb22857960d939091`  
		Last Modified: Mon, 30 Nov 2026 20:16:59 GMT  
		Size: 5.2 MB (5225759 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:45953f3e085dc20921810dcf7f9e01389d374060fec1fe98fb3d74ee03efc610`  
		Last Modified: Mon, 30 Nov 2026 20:16:59 GMT  
		Size: 16.0 KB (15959 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:5a7405b5c2cb581a94bafe8fa668406779cd7057f3abb6493805c58b2b62b824
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **191.7 MB (191670283 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:558b22d8a15b4b0e38bb23e05556edca124c39d14d53a2b4e758efe65284f8ed`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:22:36 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:22:36 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:22:36 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:22:36 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:22:36 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:22:53 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:22:53 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:22:53 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:22:53 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:22:53 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4397e0e43338188c9eec897be0369769929ac026e336ffa049e0f63de44cc4bc`  
		Last Modified: Mon, 30 Nov 2026 20:23:16 GMT  
		Size: 92.7 MB (92663004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:649c74ddd323c6258e480784d4b5634f36e7303b35dafcfb92228f79b2e24cbd`  
		Last Modified: Mon, 30 Nov 2026 20:23:16 GMT  
		Size: 68.8 MB (68807708 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:346c38ba7e6470046d516c12096d511cee920cae31fd0d4e3496cccd21b823cb`  
		Last Modified: Mon, 30 Nov 2026 20:23:13 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70e4e981d38fbc5bbd5b87babb51bc77e985755351caff654b27df9921f53ea3`  
		Last Modified: Mon, 30 Nov 2026 20:23:13 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:5637b1724943017cc5fc6b33424efcfd705222d8dd0ac0627d9541601c528ccf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5247594 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:31cd4a3e288a4571a1b21446f8d914eae287276376da617ffbaec9a3fd644492`

```dockerfile
```

-	Layers:
	-	`sha256:8aefb902e5e24f36a44a2ad9443ce03e5e12e5ae1d9eff25100189ef2887e205`  
		Last Modified: Mon, 30 Nov 2026 20:23:13 GMT  
		Size: 5.2 MB (5231517 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:abb2dd75538806a170c16e3ca1b25af0be7b2fe2a419593bfb94350ecbac3f33`  
		Last Modified: Mon, 30 Nov 2026 20:23:14 GMT  
		Size: 16.1 KB (16077 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:5fa18050de99065a24d52752d9b9bec3fafe56085f4ccb01ff6ef82675c017cb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.0 MB (199998255 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd2341109af36907352f99912a6e052745319cf29888146cfccef4285901cd26`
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
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 23:35:06 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:45:39 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 23:45:41 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 23:45:41 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:45:41 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:45:41 GMT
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
	-	`sha256:810f0e4286c23ba00c2a47298b3347d6aeec143b320e433c113a8d7a2d6c23d9`  
		Last Modified: Mon, 30 Nov 2026 23:46:17 GMT  
		Size: 74.4 MB (74410779 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:580675fe0b96d03fcca8cc6f83d5a30dec8c6cc47a2010ca4a1a79269892a651`  
		Last Modified: Mon, 30 Nov 2026 23:46:15 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e821ffa26279708fb4c7755b5950cffaa038f76c10ea661bd09f1c70e47cc4b`  
		Last Modified: Mon, 30 Nov 2026 23:46:15 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:5a651b0b462f31114eb37f2cfddef75b0ab2154858ccf776ce3001d3aa7a9769
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5228212 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:228e52a2fbd3ff30048d29b362d64e40675dad19c457a315734c025c2cd8f784`

```dockerfile
```

-	Layers:
	-	`sha256:c156f89bd5e290c62336ec2a683fe7e9275e9d1a96c39003abac046ee8b42bf6`  
		Last Modified: Mon, 30 Nov 2026 23:46:16 GMT  
		Size: 5.2 MB (5212205 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:02539667a7d134554319182cfd0ca8890f3593eb19915ab0b82ec8719897c682`  
		Last Modified: Mon, 30 Nov 2026 23:46:15 GMT  
		Size: 16.0 KB (16007 bytes)  
		MIME: application/vnd.in-toto+json
