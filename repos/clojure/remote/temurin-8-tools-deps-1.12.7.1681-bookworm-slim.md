## `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm-slim`

```console
$ docker pull clojure@sha256:ebd375e42ca623f624647a6baa4365efb3b9dba893d62285e99fce77a1228f05
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:bc2960dd1510b229bbb4c5069aae869ac5bb32d5ec8de56fe5942a95e8b5fcd1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **150.0 MB (149967822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2cdaa1455028430da92783e76b540616fe0543a224086255817a08d0f4f7df6`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 19:51:30 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:51:30 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 19:51:30 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:51:30 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 19:51:30 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 19:51:47 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 19:51:47 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 19:51:47 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5fee8a3cb63688a20c612a7cfbfe1ffd93c2676fe47eb585248bca8ce85dd596`  
		Last Modified: Mon, 30 Nov 2026 19:52:04 GMT  
		Size: 55.2 MB (55210261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4cdd2eb2a4b8f7dfc93530195118b4c64d65dd693b3b3c2001e14d3d68c6ac5`  
		Last Modified: Mon, 30 Nov 2026 19:52:04 GMT  
		Size: 66.5 MB (66508960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8978458db46a40ada6602911bdf2b600df0b4e2f6d09899945219dbc1b221916`  
		Last Modified: Mon, 30 Nov 2026 19:52:01 GMT  
		Size: 609.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:045ac8cf57d1ba3d940c63daa1da3ec574b585976948744eb656f4442ed0e1d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5252889 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b0bd4ed89ca3229b86cb1088b25202ad5e3d4e31ec80da87eb766e830ff48136`

```dockerfile
```

-	Layers:
	-	`sha256:4994e8cb6c05fb06c251bb9996251055367a00d2b3dc6522159d8e3b8cfcfb7f`  
		Last Modified: Mon, 30 Nov 2026 19:52:02 GMT  
		Size: 5.2 MB (5238487 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:293a38f45dd029335f9d80a612b2085be9fd98f04aa097a82d03214377f00050`  
		Last Modified: Mon, 30 Nov 2026 19:52:01 GMT  
		Size: 14.4 KB (14402 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:702f2e1bf050049113e06ddf95e4e881db8bdcfe2de85d1677d05573b7a607e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.9 MB (148948661 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:291438fbfc72e4969041a5c8bb70d4f8489e6c694f2623334bae02227124a459`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:04:07 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:04:07 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:04:07 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:04:07 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:04:07 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:04:22 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:04:22 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:04:22 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24732b31bf8143c015e5782f7de321a7c883fc00264d9f875a5be556dd4babca`  
		Last Modified: Mon, 30 Nov 2026 20:04:40 GMT  
		Size: 54.3 MB (54306556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:836cb4cf1b2555dfced9f50b2accad154e9f51e16963b25699af3fd0a6244088`  
		Last Modified: Mon, 30 Nov 2026 20:04:40 GMT  
		Size: 66.5 MB (66497155 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d5cb1f8f6fd0ffc944bb4bdb7ceb553459649ac24a9f95774738f525052998b`  
		Last Modified: Mon, 30 Nov 2026 20:04:37 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:5f9c82d66ae36acd43f72d5b0aa242932279fdf808c1f0ccfa38c7e6eab94596
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5259468 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f5cc398ffc3e5bb25cab1ff6401d1e3d3db6f2fa6369faf812732b919643acc9`

```dockerfile
```

-	Layers:
	-	`sha256:ffcfb2c9038b27152ad372e4f370e38f10a2b43b25de9a4523ee130089195422`  
		Last Modified: Mon, 30 Nov 2026 20:04:37 GMT  
		Size: 5.2 MB (5244948 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8baca4953a62b602fe0734df092bc4fd10c94fb49b200ad30b0f0502f9bc0b9a`  
		Last Modified: Mon, 30 Nov 2026 20:04:36 GMT  
		Size: 14.5 KB (14520 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:6ea368a9e2aa09488f54c9d105de437e9d43fd64255d308db5e0e0ecfea11b87
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **157.1 MB (157142767 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c1cac040b4e743cb6f2ae6f76ea900d7b0d6c5a954536ed50b746aae8775c0e`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:39:09 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:39:09 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:39:09 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:39:09 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:39:10 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:40:08 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:40:08 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:40:08 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f18f5fdf76cbe5a2657aa8a7a5840693cbf0cc1cf03669f8923a92c2768001e`  
		Last Modified: Mon, 30 Nov 2026 20:40:49 GMT  
		Size: 52.7 MB (52706472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d11e3dc9a5366c7945495af1a30f38dd6a8674bf187a7a32e02e1e974c97fa4c`  
		Last Modified: Mon, 30 Nov 2026 20:40:50 GMT  
		Size: 72.3 MB (72342146 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98d47ad4adda04ac205e05bf58d31b5c77cb846d91113042c97023cb304af099`  
		Last Modified: Mon, 30 Nov 2026 20:40:46 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:c8f307ed2768d8e4a71842f132f2359a559861e090802e277bfb19e9f7be179b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5258689 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b16a72ff23663aa657624b5a220f6d85d4ec36c3b69a5c6ae3c1caed0253c04b`

```dockerfile
```

-	Layers:
	-	`sha256:2e460ad68773fd13f490161a979eab471cb084c9ffd9d1e99320dff7ad7a271b`  
		Last Modified: Mon, 30 Nov 2026 20:40:46 GMT  
		Size: 5.2 MB (5244240 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a5b0814feba5cfabaa43cb9afcd36e3ce92649896f44d301158fc54cb029c2c1`  
		Last Modified: Mon, 30 Nov 2026 20:40:46 GMT  
		Size: 14.4 KB (14449 bytes)  
		MIME: application/vnd.in-toto+json
