## `clojure:temurin-21-tools-deps-1.12.7.1681-trixie-slim`

```console
$ docker pull clojure@sha256:41c1b63eebec9a0699d85f3d6e213824e6cb1698e3a7d947f0e6c2818b08ceac
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-tools-deps-1.12.7.1681-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:cba9e155c6eaf2c40c33b380419b3dfa018a0594f325b3746f50d5486777e43a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **257.3 MB (257274604 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:546a5df1bad4edb9c1a3d0e7dbc3a40319c0f4e834e07cdf48576ccbe209ee8b`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:34:06 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:34:06 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:34:06 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:34:06 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:34:06 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:34:21 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:34:22 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:34:22 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:34:22 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:34:22 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aeabf011131c2fa2f6ee000b0024e008fdebf45a621eb69e46cf95e7290c2472`  
		Last Modified: Wed, 02 Dec 2026 06:34:45 GMT  
		Size: 158.4 MB (158440950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5ed4ba69d72da802f430163aab32daf7260767b12567e3c4035c7520b4d5a91`  
		Last Modified: Wed, 02 Dec 2026 06:34:43 GMT  
		Size: 69.0 MB (68989932 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:719c7225397a9831963fea9fc77cd5fb43ac8591d6d3d63e66d739ca00c9cbeb`  
		Last Modified: Wed, 02 Dec 2026 06:34:40 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c05cffbf061eb091ea66c3b2779565523ce0149ea6948c89ebc8c7fa7d30e34e`  
		Last Modified: Wed, 02 Dec 2026 06:34:40 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:723705b841c5aed1cdf322b21ca16d352f5a8749364a049f73d78cec4a5142af
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5279931 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f4fdc285018f9645bf9e21676b8e87273cc561c02316c923fb6e892d5188bad`

```dockerfile
```

-	Layers:
	-	`sha256:6e3956f9e911e2a381c4c8e979cc6fda38cefce0bbc78faaf3545941641db119`  
		Last Modified: Wed, 02 Dec 2026 06:34:40 GMT  
		Size: 5.3 MB (5263965 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5d73417bb09a5bb2def988ce7faf05b4ec62ebdfbcd6ca0c7b8219a6238d94f6`  
		Last Modified: Wed, 02 Dec 2026 06:34:40 GMT  
		Size: 16.0 KB (15966 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.7.1681-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:26837e4af682a78ab908fa9db57ac69313ae44190e0afa995b335e70b483c4af
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **255.7 MB (255726688 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4342ca59dd4b4f247aab653b8d62fa7559b645ac03b0490eba887a144e7b8ae9`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 06:34:27 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:34:27 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:34:27 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:34:27 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Wed, 02 Dec 2026 06:34:27 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:34:45 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Wed, 02 Dec 2026 06:34:45 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Wed, 02 Dec 2026 06:34:45 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:34:45 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:34:45 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01b3c14bd633a5cb8e67d25ce4f9829faa3b714fc70a42fb78d104ebb84f31a8`  
		Last Modified: Wed, 02 Dec 2026 06:35:10 GMT  
		Size: 156.7 MB (156720668 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8f86c15085d6fbaeb277a195463cdf4a0c1cb42229d998bff146878293978dd`  
		Last Modified: Wed, 02 Dec 2026 06:35:09 GMT  
		Size: 68.8 MB (68806448 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:47d1a4d87d54d4a723957e78bc657345b297ce19023dce3df7cdd9c2350bb2d8`  
		Last Modified: Wed, 02 Dec 2026 06:35:06 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31af2b1355b7ef124b7cde00254b783b670a7aabdda3782902eeafc1d3422bdb`  
		Last Modified: Wed, 02 Dec 2026 06:35:06 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:ec0a9fc224cf6dcff1e10930d7c186cc95fafa0952d57872e2136f7a4e795e05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5285810 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:661ff1bc66d5f0e888ccf00096707ec9b94973a388d26f62b32f72946c70bc13`

```dockerfile
```

-	Layers:
	-	`sha256:5b44b04de27a39e5aa6c568f8626821e74227c28bda6f2454f766012a61bfd24`  
		Last Modified: Wed, 02 Dec 2026 06:35:06 GMT  
		Size: 5.3 MB (5269726 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c86946b95d414154a72e6ff85316ea56914d9abf4f2857b1bb1529f4f43b78ff`  
		Last Modified: Wed, 02 Dec 2026 06:35:06 GMT  
		Size: 16.1 KB (16084 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.7.1681-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:add574fa279b658766adbb31f160b6f9bef98c44c894a12fcd8f7f9c6cd918c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **265.7 MB (265661207 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb813600d4ab68c5e68c4d129f1b0b3f259c14c0f0caba6068b2147ba195602f`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 23:01:43 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 23:01:43 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 23:01:43 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 23:01:43 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 23:01:43 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:15:33 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 23:15:34 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 23:15:35 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:15:35 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:15:35 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19ab13fd8982888e64be1861fdc42359a17784799782c6bbb677b856aab43cee`  
		Last Modified: Mon, 30 Nov 2026 23:06:44 GMT  
		Size: 157.6 MB (157596457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed6a2b89fa82cac8754a84ee2714f994cce8535264debbb5aac5a9b40935e17a`  
		Last Modified: Mon, 30 Nov 2026 23:16:15 GMT  
		Size: 74.4 MB (74410569 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:940fba3ee0dd164e6e2a9e670f3999265a833cdcf22960ebba3b311c1967c54f`  
		Last Modified: Mon, 30 Nov 2026 23:16:13 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e15467b5fe8d038b356017c591490e9f55b67548fc854b2d25f6e8c0645a9a63`  
		Last Modified: Mon, 30 Nov 2026 23:16:14 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:e64dea604a349aefc1c716307b9985d4baf5df6ed404b5b8568b82b6f13247a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5283104 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9396b846b9057d2a5129a86f8b9aa1f398f80abf698dd946d7b803193681cdd`

```dockerfile
```

-	Layers:
	-	`sha256:8e131df58b4025b26de118e9ed5742147b3705c5fedf52a427504bdeb27a4eb1`  
		Last Modified: Wed, 02 Dec 2026 08:22:07 GMT  
		Size: 5.3 MB (5267090 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:676be4f7a2f46d1b21661a738d0e99762fe2298ecb3e3bb6250759e1f4cb97c1`  
		Last Modified: Wed, 02 Dec 2026 08:22:07 GMT  
		Size: 16.0 KB (16014 bytes)  
		MIME: application/vnd.in-toto+json
