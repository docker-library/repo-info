## `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm`

```console
$ docker pull clojure@sha256:42a764fbd1c8582595baddba1d933e119cb80771dc20d29134840ebc97484184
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
$ docker pull clojure@sha256:340cbabb3762bf1796377d857b4bb68ea92703fc91561077a5f8f380db97028a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **272.6 MB (272646169 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f4e0273ccb9bdc96f7347d1b8117e24856eb41488e8272164d8d65fbb03d6472`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 07 Dec 2026 21:29:43 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:29:43 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:29:43 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:29:43 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:29:43 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:29:56 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:29:56 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:29:56 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:29:56 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:29:56 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e0db066ef2e7f69f98a7e1556e79dcf78f343ca1c8f05fe673044b2db8533a7`  
		Last Modified: Mon, 07 Dec 2026 21:30:18 GMT  
		Size: 146.1 MB (146114256 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b31f73d4d972ed6ff1f28783cb1750291d7ead1bc2f35f4b576b93b8a66b9c77`  
		Last Modified: Mon, 07 Dec 2026 21:30:17 GMT  
		Size: 78.0 MB (78003992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de0846c560b099eb204c67a7c0f21ddd7a55d09a6a01213e31ded0d817a4b172`  
		Last Modified: Mon, 07 Dec 2026 21:30:14 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2712fc7511a40dc46c7f121d6f067bd11d76fce320d470aa32cc2a58d3e49e7`  
		Last Modified: Mon, 07 Dec 2026 21:30:14 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:3c682ab7964ede69333aea94f637d7e993b7f44cd8500c46c2f08c14e1e54752
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7394591 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:545a9c5ceb3d60b000a5f120e5ff7bebbca77efd0f3a53a883e5f7d47fa6bcde`

```dockerfile
```

-	Layers:
	-	`sha256:cbbb2f2dc943bbe108e3be4ccd6fffaa74135803f3388ad69731efa77dfa6fc7`  
		Last Modified: Mon, 07 Dec 2026 21:30:14 GMT  
		Size: 7.4 MB (7378661 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:81714383a9399d23aec8338a911fbb2581b6e80fc002ed1cd3432dc2d7d5999a`  
		Last Modified: Mon, 07 Dec 2026 21:30:14 GMT  
		Size: 15.9 KB (15930 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:ea7efaae5acc4ad10988026efeeba66ea6c94c683c2efec3de2f3c57b1877a3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **271.4 MB (271393094 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3bbd9ac9b7acccc7474e4e63d8a89e3e829521050be0fb77c4e90b34f6ec009`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 07 Dec 2026 21:29:22 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:29:22 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:29:22 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:29:22 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:29:22 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:29:36 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:29:36 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:29:36 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:29:36 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:29:36 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55939aafc63cc511c65f0a30b48ff55613f56b9ad0ba7ae4069f793897c50369`  
		Last Modified: Mon, 07 Dec 2026 21:30:00 GMT  
		Size: 145.0 MB (144994559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67e734e955a8b1db2d0693fb1f76936eb35aea205fb527677082b1b83b2cb868`  
		Last Modified: Mon, 07 Dec 2026 21:29:59 GMT  
		Size: 78.0 MB (77984735 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df72b5c7e185e18588f39144de226588c08ea53840b35b109a0c61bed75f4555`  
		Last Modified: Mon, 07 Dec 2026 21:29:56 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d279abe8f5bae52565f84925210f2118d341c8703f222d3c7d4c9c8cfc3bc38`  
		Last Modified: Mon, 07 Dec 2026 21:29:56 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:da443d2b37cc181208284976c1d92947364fd04d170f42e5b8cff0fc28079fb5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7400474 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87929036d066dbd0d0a935d1562b6c4ad7a99d50c4062057dba9ffbb316fb760`

```dockerfile
```

-	Layers:
	-	`sha256:ea37256dcd7b7c95745426af8979f7bd389034685833c20f0f1c3c28c3b764a8`  
		Last Modified: Mon, 07 Dec 2026 21:29:56 GMT  
		Size: 7.4 MB (7384424 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cb8a0c625383d59c4a6c642bba94cfea9f6e4237a4c1f160baf2616f54e71ce8`  
		Last Modified: Mon, 07 Dec 2026 21:29:55 GMT  
		Size: 16.1 KB (16050 bytes)  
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
