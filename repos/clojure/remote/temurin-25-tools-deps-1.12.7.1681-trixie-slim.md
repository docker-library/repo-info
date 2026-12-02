## `clojure:temurin-25-tools-deps-1.12.7.1681-trixie-slim`

```console
$ docker pull clojure@sha256:8460e1c9f01c7aa682f598a5b02e6c181f90b00638afb23f4ec80ffbe76c6eb9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-25-tools-deps-1.12.7.1681-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:12121f97615fe87f69929a24542ee7bf12c997ff650777340e5ddda48e9915f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **191.4 MB (191447875 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:725609b4ee3ce964d61d612c1edc56ac6bd366fb425a75d210618e939fce5bca`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:17:49 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:17:49 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:17:49 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:17:49 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:35:33 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:35:49 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:35:49 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:35:49 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:35:49 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:35:49 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b48b33db674d328d6da75cb93e4fa3910a8f2ed99da280b10d721c0d3e52973b`  
		Last Modified: Wed, 02 Dec 2026 06:18:46 GMT  
		Size: 92.6 MB (92613958 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7fc65231f4f289ea64dd1aa93a435f09e79a24fd29c17946286df2983d61b36`  
		Last Modified: Wed, 02 Dec 2026 06:36:06 GMT  
		Size: 69.0 MB (68990195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:833fc7e7ba6212928eddf827d1d71cd44b143ed05dcd0224e2a784abd0d53744`  
		Last Modified: Wed, 02 Dec 2026 06:36:04 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92b59b58ece5386c2c0f9c41b5164d192d5b53660f7d7a74e22c9cde4215689f`  
		Last Modified: Wed, 02 Dec 2026 06:36:04 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:2d48374549ec694b94c665ace162befe497606ddf4efbec5a451e708c9e7de49
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5245891 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d7e1ffdc4db46bad5209a6e40ec873374c5b0ca076b71c937071c4bcde0edb1`

```dockerfile
```

-	Layers:
	-	`sha256:81ec19c6f18f481807473e07e7c67923871f350b990141f58965eb7ebbb7ce66`  
		Last Modified: Wed, 02 Dec 2026 06:36:05 GMT  
		Size: 5.2 MB (5230197 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:93d4525b724d815e0a5d51eba109c725a58b4f77ed225f0d277ab1b91a830199`  
		Last Modified: Wed, 02 Dec 2026 06:36:04 GMT  
		Size: 15.7 KB (15694 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.7.1681-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:6e307da9cd851b9f6d64ff15bebbfd0ab821eaeba153ed42b022cce9b20520e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **190.6 MB (190561083 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc5165c7528913dbb0da75856d95a76c1a1db77c579059cf4b73438304750349`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:35:58 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:35:58 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:35:58 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:35:58 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:35:58 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:36:16 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:36:16 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:36:16 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:36:16 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:36:16 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99b88f9e9fe23484a1a27799a5d63009747ea292703179fd39068a21bf146773`  
		Last Modified: Wed, 02 Dec 2026 06:36:39 GMT  
		Size: 91.6 MB (91553947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92a712e98b504d156bda9e42e2a2d65474a445b9daadb90c8875d48c0f0c2098`  
		Last Modified: Wed, 02 Dec 2026 06:36:39 GMT  
		Size: 68.8 MB (68807570 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:878509aaa33a1739204277c52435cdf3ef924b2eb37f4ea35fbfe75d24382333`  
		Last Modified: Wed, 02 Dec 2026 06:36:36 GMT  
		Size: 606.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df314530520ce9b6c66cc4c0148ee6049238737a0718cbc020c620a6d09cb8f1`  
		Last Modified: Wed, 02 Dec 2026 06:36:36 GMT  
		Size: 894.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:ec67632caad6523e067d5f16f50c521ce4dc901ea5de82abbee4931a5b330cb1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5252768 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe25dea2105aa1f3afd2be0924a253f9edb4fe1729e19b97f6b4a3641f76ef18`

```dockerfile
```

-	Layers:
	-	`sha256:dfc51f6791f1c47241d638973fae44d19bc9c5920c3b62e8d4ccd47fea3d89aa`  
		Last Modified: Wed, 02 Dec 2026 06:36:36 GMT  
		Size: 5.2 MB (5235979 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:34746528b578a167cfc3902885414afe9862b62f0ef8305568d2d0ba6cb6fafa`  
		Last Modified: Wed, 02 Dec 2026 06:36:36 GMT  
		Size: 16.8 KB (16789 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.7.1681-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:3d96663a0217589753b4f6e9fa0dbe12ea40399c376c58566ea0b7759634cf64
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **198.2 MB (198184511 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:15c845a8b9f60a1df50afa7183969e7f27d22775caef2810671a9735e2113274`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 08:25:50 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 08:25:50 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 08:25:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:25:50 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 08:25:50 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 08:33:45 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 08:33:45 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 08:33:46 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 08:33:46 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 08:33:46 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3334fafbc70ce717a47f7bf04544e8782fb459bb67d06de6ac748b92f223855`  
		Last Modified: Wed, 02 Dec 2026 08:29:42 GMT  
		Size: 90.1 MB (90119598 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5282411042edeb535389ebe92aab029123e296db845b5073589bd13aa417e106`  
		Last Modified: Wed, 02 Dec 2026 08:34:26 GMT  
		Size: 74.4 MB (74410735 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e80dd7841e0c922071c6246442877f88b54f7f2cb0ee4afab8dac6a3c47638c`  
		Last Modified: Wed, 02 Dec 2026 08:34:22 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab1066be6b633eceed0ed715674bbc04a589b64f1e94bbd5a587e4e2233c36f4`  
		Last Modified: Wed, 02 Dec 2026 08:34:23 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:9c5e9468104055a6be4319dfce39fa56318af8f4fe33459cac7d10f0e5142fcc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5232738 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:530e8a77b0b0e250c1f3436f28718ed8e9153704c318d9a1d42d3a03290e4e5a`

```dockerfile
```

-	Layers:
	-	`sha256:622042e987aca4ab7129b7b6ae165589dbf76880b1c3b1415786ec668236a1cb`  
		Last Modified: Wed, 02 Dec 2026 08:34:23 GMT  
		Size: 5.2 MB (5216031 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c1eccdcbde06cfe1b3410611e676d6d28a042f26a755f8a2e90448530064b678`  
		Last Modified: Wed, 02 Dec 2026 08:34:22 GMT  
		Size: 16.7 KB (16707 bytes)  
		MIME: application/vnd.in-toto+json
