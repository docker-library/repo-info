## `clojure:temurin-17-tools-deps-1.12.7.1681-trixie-slim`

```console
$ docker pull clojure@sha256:d60fc86581b9cda26ac01ac877166779b39949d15373faf1143d19742e9facea
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-tools-deps-1.12.7.1681-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:6298ca210e8fb89a542dfd3cb35b036f34752c343a0ede8f1698499818781fd6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.9 MB (244947096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:742841c044fbac2a01caa38705e6ad95daccb5f98392503b143036692737c24c`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:13:26 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:13:26 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:13:26 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:13:26 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:13:26 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:13:42 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:13:42 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:13:42 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:13:42 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:13:42 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9ef38f7b0a1273bb21a0982e4d05f708427674ed6a665cb1ec2fa354cd7ad67`  
		Last Modified: Mon, 30 Nov 2026 20:14:04 GMT  
		Size: 146.1 MB (146113371 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5e83af9db7a8b9b9fcc0756867ecb4a91502e8772a01b7cf749a18820abbaf8`  
		Last Modified: Mon, 30 Nov 2026 20:14:03 GMT  
		Size: 69.0 MB (68990001 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:392c6eee0c98c2bd99ad734cce1caf9657ce3d314c39bc582c712a8ecc3e0fb8`  
		Last Modified: Mon, 30 Nov 2026 20:14:00 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c12b3eb0aff2324ebd9fa928a0b2dee97d7dff0c85590c33db95202b4d1dddb7`  
		Last Modified: Mon, 30 Nov 2026 20:13:59 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:66f8af51ddeb7c6fb4aaa437abc4241058e616b3a471af74acb51608efc2b3e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5278079 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a74df5e19ea2e760e6e5dbe2759988b6f61cea5a4996d15e69c97173b931cc92`

```dockerfile
```

-	Layers:
	-	`sha256:b51b3e1f378a296ad68dcf276638efcff91a421038c043bc7fb6c73d24db2b1d`  
		Last Modified: Mon, 30 Nov 2026 20:14:00 GMT  
		Size: 5.3 MB (5262113 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e2bc40284f6686c82e6e0258f0bb0d148039bb6f118cf52518ce41699f48ed69`  
		Last Modified: Mon, 30 Nov 2026 20:13:59 GMT  
		Size: 16.0 KB (15966 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.7.1681-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:460be00f71236c889c2aa9b999e305fb3b205a39e5d2fc62d7652ed84a14a75a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.0 MB (244001781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a14980e82bad1f01c4e06b35f3e337242725148a6e39a8d608159f6bd5c8ba5`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:07:29 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:07:29 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:07:29 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:07:29 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:07:30 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:07:48 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:07:48 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:07:48 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:07:48 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:07:48 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9435873088bc8cbe3830a5145daf0d574f2c048630232225b6e48c9d1be0df5`  
		Last Modified: Mon, 30 Nov 2026 20:08:10 GMT  
		Size: 145.0 MB (144994621 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41ad4b3f27d1d647c4fa93168a4805e821906fd815d7ff7737a6bd5517ef1def`  
		Last Modified: Mon, 30 Nov 2026 20:08:09 GMT  
		Size: 68.8 MB (68807582 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e449b94b45bcc458f693176b96298f009ab5a462721722991b274090d7f0ec6`  
		Last Modified: Mon, 30 Nov 2026 20:08:06 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a97eac561d6f7c1085719ccbed94fc44e7bfb48a4b7419429c66e5f8d065026b`  
		Last Modified: Mon, 30 Nov 2026 20:08:07 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:438dea2389d54e9ff4e987187bd0e64d82de77675f61cbe420c1f6fe55c70fe3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5283958 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c4c9c55085089a5b470b641108e5b16b88d2c895d99e54695e07e12f65ccbded`

```dockerfile
```

-	Layers:
	-	`sha256:be459fd288877cd2e24599c656d3b3fd3d01bb29fc4e082f6e1e630d6c0e0452`  
		Last Modified: Mon, 30 Nov 2026 20:08:07 GMT  
		Size: 5.3 MB (5267874 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3982363c2a7a90c58355dbd4997b4373d50a119046464cfb5df7e0f09cb78aa3`  
		Last Modified: Mon, 30 Nov 2026 20:08:06 GMT  
		Size: 16.1 KB (16084 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.7.1681-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:a207c97e67cacc56d6ed1fa2afcf7995df46d5c0a8429d386774500de719a4a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **253.0 MB (252957906 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e2d5ac9c77076ab847c505682225b9fac41345e396b00d7136f45bc9d00273f8`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 21:07:12 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 21:07:12 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 21:07:12 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 21:07:12 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 21:07:13 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 21:13:04 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 21:13:05 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 21:13:05 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 21:13:05 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 21:13:05 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63b590bd41c94ecb8a4890e83b8a2e999862d9c65e3ed11a6b79d7e0231a6874`  
		Last Modified: Mon, 30 Nov 2026 21:10:43 GMT  
		Size: 144.9 MB (144893055 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c204f0cd95da73564c758a03dfbfc8c097456612d4d9f0a6da0b8eb66925642`  
		Last Modified: Mon, 30 Nov 2026 21:13:43 GMT  
		Size: 74.4 MB (74410672 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:611ed17e1cb57c3f21eb4db952c4c2acad1c9aa82e1a1cae271a9c215a79b821`  
		Last Modified: Mon, 30 Nov 2026 21:13:41 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f221e40531bbe5f6574342902f405e7011167f34808cd857aa0c788d3d370bd5`  
		Last Modified: Mon, 30 Nov 2026 21:13:41 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:b3598b4983c612591424accb80ceeada559f8c4b40cf0ebb02dbb606291dacd8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5281252 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1b0c5a7315483a92116bb5d9983895db17112e513bd9ad2988e4eb07920ac0dd`

```dockerfile
```

-	Layers:
	-	`sha256:4ef0d9d8ab64f955d0b01b3447272c0dd356aceb259af4d6ea0eac7445045b8b`  
		Last Modified: Mon, 30 Nov 2026 21:13:41 GMT  
		Size: 5.3 MB (5265238 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2c6d2fa29799bdfb3be32883658e9ee1b1b4f3effea47b0fff70d2581eff06fd`  
		Last Modified: Mon, 30 Nov 2026 21:13:41 GMT  
		Size: 16.0 KB (16014 bytes)  
		MIME: application/vnd.in-toto+json
