## `clojure:temurin-11-tools-deps-1.12.7.1681-trixie-slim`

```console
$ docker pull clojure@sha256:f3a372d34a49810d8a8d21589b59d3ce5169d20b34e20f85795c48e2cdc00de2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-tools-deps-1.12.7.1681-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:593ce1b3fae8e56b625bc11340fa19f9973baa19d3411844fad44e8830f8bba9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.8 MB (244778576 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8350530ca7da1b3a35826eb29370866c7eb6ca0b25b7843b41194de3f8e3ab54`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:31:43 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:31:43 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:31:43 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:31:43 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:31:43 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:31:59 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:31:59 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:31:59 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e62c1b9047def2fa43e9512fd011116d9f3976c7bd98a06e938ca4c3ada01d9b`  
		Last Modified: Wed, 02 Dec 2026 06:32:22 GMT  
		Size: 145.9 MB (145945797 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f843fee34c5a27febd1ffa7a260f76c8a9ef180758f2cb1997551586abfeb7b`  
		Last Modified: Wed, 02 Dec 2026 06:32:21 GMT  
		Size: 69.0 MB (68989954 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbe5af57dec11c577428ef8743a2cf83639c809558fc9b188faec880363c193a`  
		Last Modified: Wed, 02 Dec 2026 06:32:18 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:b80937408c3b0b909decf29e7fc64dcf20ca81a60d32ee8ee65e089a0342db39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5296026 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0dbc690326ce8f3c76ebb07c51087a79c955b2cc36a5fd2c88184f58d25fbe76`

```dockerfile
```

-	Layers:
	-	`sha256:78ad4aa0cc7db2872352df3c0a9643c7cde0150414ed252058bab237ba781eb5`  
		Last Modified: Wed, 02 Dec 2026 06:32:18 GMT  
		Size: 5.3 MB (5281629 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:608d30258850d8a3b36699f96ebf2f6d91372c9e3fead5553bac2e1243983e19`  
		Last Modified: Wed, 02 Dec 2026 06:32:18 GMT  
		Size: 14.4 KB (14397 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.7.1681-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:6270ca57c8ad218f81ae80287868a42ca350d895152d523b2716e3cc93f6df3e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **241.7 MB (241670440 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f6c89ed1a4bccec8781462579df4a89fd4f95cba86bedcd9016716f18121337f`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:32:04 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:32:04 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:32:04 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:32:04 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:32:04 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:32:22 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:32:22 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:32:22 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31fde0c42fe9696c38b92aac6b2c7a367ec504fa6fcb52ffc1271814a8ec3d2b`  
		Last Modified: Wed, 02 Dec 2026 06:32:44 GMT  
		Size: 142.7 MB (142664256 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:298dc98018e4d709cfa9c14d00792720f29cfa96b5c496a0c5c4657f1d432ea1`  
		Last Modified: Wed, 02 Dec 2026 06:32:43 GMT  
		Size: 68.8 MB (68807506 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14184d93b7df10d93c174691131c18c95d2b352c33128cd18ad6bd9166973e03`  
		Last Modified: Wed, 02 Dec 2026 06:32:40 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:adecaa6c233b904947f76f89a2def1149bda7df69f5f57b7fe00139ca06393c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5302523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a95dcc6e4af305d4f1415529e763dee03bc0ede91ed610b9c0e0592be1a053a1`

```dockerfile
```

-	Layers:
	-	`sha256:959cbd58a9aa5c5be466b150a2dc463cc1f0ff17a1a30da53016b4c98fb0dfd6`  
		Last Modified: Wed, 02 Dec 2026 06:32:40 GMT  
		Size: 5.3 MB (5288008 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b18cd039d991a39df7caefe0778c5bdd0d2e6f4a12ae08d805e553559a643ce9`  
		Last Modified: Wed, 02 Dec 2026 06:32:39 GMT  
		Size: 14.5 KB (14515 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.7.1681-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:3e20bfb18c889e1ebfb51468c723d3c277662cc76919084c0261c504ad386cfe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.4 MB (240380662 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56fe7bbaa9dddc195fa473e0c031f1407f853f5a00fa5306e9aa57d8e10d8816`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 07:59:30 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 07:59:30 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 07:59:30 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 07:59:30 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 07:59:30 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 08:04:58 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 08:04:58 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 08:04:58 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b19eaac82258749795d4d9c12523fd02a93dc53aa4a844f947244b082858b4b`  
		Last Modified: Wed, 02 Dec 2026 08:02:52 GMT  
		Size: 132.3 MB (132316738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af81fbbc01afb82785de360fe7f56c9761e6e3e67ca95d356bd6ad5685185025`  
		Last Modified: Wed, 02 Dec 2026 08:05:39 GMT  
		Size: 74.4 MB (74410642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66bed1aae5a5e2267940c165fce0bd4c16fd0f6cff3453651026ed30bf43e27a`  
		Last Modified: Wed, 02 Dec 2026 08:05:37 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:49777fc538ab1ff4a58db222b8e9bc8d3fb6ada96fe391a44293e8d857e5db4b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5298584 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44a9d7091e669879121facc308a4a10eb775f411b4f82b87771c86a57215315a`

```dockerfile
```

-	Layers:
	-	`sha256:3aa7bc09f1fd862bfc8df3b76c31a2c0d564517d7eebcf5fdb66352f320200b3`  
		Last Modified: Wed, 02 Dec 2026 08:05:37 GMT  
		Size: 5.3 MB (5284139 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8b31858f405783bc60ef40a6fec71838008977f697935ffb8e3900a449919176`  
		Last Modified: Wed, 02 Dec 2026 08:05:36 GMT  
		Size: 14.4 KB (14445 bytes)  
		MIME: application/vnd.in-toto+json
