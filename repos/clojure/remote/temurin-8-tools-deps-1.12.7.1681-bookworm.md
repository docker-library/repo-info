## `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm`

```console
$ docker pull clojure@sha256:af18c03dd06159cf3e2efda2620ad05aba7fe470fdb7e69d3ab9e541e8518d28
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:d212ed447af7dcda2ec950addd6f722950c860851bafd86f48490c66e7de08e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **181.7 MB (181741470 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:726a8f945554dd31eb3424ca35fb2d8e15f9384481fb28393a0555a60e9152b3`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 19:51:33 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:51:33 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 19:51:33 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:51:33 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 19:51:33 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 19:51:47 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 19:51:47 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 19:51:47 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5fee8a3cb63688a20c612a7cfbfe1ffd93c2676fe47eb585248bca8ce85dd596`  
		Last Modified: Mon, 30 Nov 2026 19:52:04 GMT  
		Size: 55.2 MB (55210261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cda315b3fffcff7e43cb2732a12ba8f124d73f18c5598622b2fcf86930aa6dc4`  
		Last Modified: Mon, 30 Nov 2026 19:52:05 GMT  
		Size: 78.0 MB (78004187 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17af1e490cdfe306906aaa143e1da1e818d9ef78ecb2eb3c18c3dfae53db5480`  
		Last Modified: Mon, 30 Nov 2026 19:52:02 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:a6a767f617e2f958f192b7ed0b1c21b63a16bb17b1ad36933fbf4846d05bf41f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7513363 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ebfbe03deb2096a8ed4e8ecbe56481fbd9f5825cb280a05ca9b3261eb4ecdec`

```dockerfile
```

-	Layers:
	-	`sha256:0725bfbc82557e7b3344345249209789fc01d37e1541b9e3ddb30d62771d3493`  
		Last Modified: Mon, 30 Nov 2026 19:52:03 GMT  
		Size: 7.5 MB (7499015 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5ee828bafe8605fda2b91adf045c0229f96b997714b3d78564e1ea89c4786def`  
		Last Modified: Mon, 30 Nov 2026 19:52:02 GMT  
		Size: 14.3 KB (14348 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:1f4481a2ac55e7760797c696b9f14660774e1f37dc00590e6c73ab0114382cb4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **180.7 MB (180705341 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8123e1b8646538e1cf9605932e161464f70a8f9f8a5b389a3c40798bc5c5fdf5`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:04:02 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:04:02 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:04:02 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:04:02 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:04:02 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:04:19 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:04:19 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:04:19 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73c2a31f5589886b721966952db1b2bb4ba0dcbf66dc0617005456fa32bf048e`  
		Last Modified: Mon, 30 Nov 2026 20:04:37 GMT  
		Size: 54.3 MB (54306556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6964f19020b347484362cfa745919e64727820e9ac64b96660e20dd9e1a29f91`  
		Last Modified: Mon, 30 Nov 2026 20:04:38 GMT  
		Size: 78.0 MB (77985882 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b50fd4121d726f8ab5fd4002c3f8ea2d031d59187c9621397d928ee800bc226`  
		Last Modified: Mon, 30 Nov 2026 20:04:35 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:15f76d961fa46beebb21eee0c11c89ab0d2563d177cf6d8baaf18e1fbdd4725e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7519944 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ec73ee63f5ef15bfbd4ddad0a759af902352a9c4a035c5c2f842fada043f00d`

```dockerfile
```

-	Layers:
	-	`sha256:37904a61f4d0f720ab59a5b4f7757397740e634504dfa1b0ad54357cee66a3f5`  
		Last Modified: Mon, 30 Nov 2026 20:04:35 GMT  
		Size: 7.5 MB (7505478 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7936dd34ca0d8efb962174dd0720778ffffd8401c70ba3b507535e63edaf9cb7`  
		Last Modified: Mon, 30 Nov 2026 20:04:35 GMT  
		Size: 14.5 KB (14466 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:221beaf391441fb4a1257a196a8dd6d1c681682dc9361f08a61df7fce7cf56ed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **188.9 MB (188907408 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ef5671eb058daee6130db1c3b478577e916add891968162f2a8745ae47b0caf0`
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
# Mon, 30 Nov 2026 20:40:07 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:40:08 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:40:08 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f18f5fdf76cbe5a2657aa8a7a5840693cbf0cc1cf03669f8923a92c2768001e`  
		Last Modified: Mon, 30 Nov 2026 20:40:49 GMT  
		Size: 52.7 MB (52706472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efc23da53d2d8560fcea32f74eabca6ee5b5cfbe849062a865c854161ff6bb2a`  
		Last Modified: Mon, 30 Nov 2026 20:41:00 GMT  
		Size: 83.8 MB (83831787 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98d47ad4adda04ac205e05bf58d31b5c77cb846d91113042c97023cb304af099`  
		Last Modified: Mon, 30 Nov 2026 20:40:46 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.7.1681-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:2aee03af120025b350899edac0b73a8c92a01827f4cf4bb836e3283f4ee88286
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7519218 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a4df80b9c2168f7f369bbf75b59ceaec06f84db864b20d7d979dacd60d86555`

```dockerfile
```

-	Layers:
	-	`sha256:cbf3d66cd68674beba2a2dc93583ba96b8e59f171457b5bf33f1e4c8dde24254`  
		Last Modified: Mon, 30 Nov 2026 20:40:58 GMT  
		Size: 7.5 MB (7504822 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:726e789e45e8a406359e44ff2653a83cd1c2c16d8f7b3b6f97d6a1ae96f2eab4`  
		Last Modified: Mon, 30 Nov 2026 20:40:57 GMT  
		Size: 14.4 KB (14396 bytes)  
		MIME: application/vnd.in-toto+json
