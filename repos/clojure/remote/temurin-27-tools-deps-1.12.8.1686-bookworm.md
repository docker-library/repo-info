## `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm`

```console
$ docker pull clojure@sha256:fa24756d6b3a3a678e04a5dfd1d8de239918352e4f2248950449f2a9d06cb513
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:4e55f3ab77404650bb9cf2997b75afe345fe6a30f97f37b47801d2cfb2ac6d86
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **220.2 MB (220181604 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22569c04b314b6e58cee6fd8364a9563eee7105608f68f6bbccdf30acfbf4d95`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 07 Dec 2026 21:31:01 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:31:01 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:31:01 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:31:01 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:31:01 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:31:15 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:31:15 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:31:15 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:31:15 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:31:15 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf44d4f8e1a1260a4ca359e872592ff63f849857cebe4cd38bee3374f0f76cb7`  
		Last Modified: Mon, 07 Dec 2026 21:31:36 GMT  
		Size: 93.6 MB (93649636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c4093b811d7219a57506c8865e588f89c9ce912cb3f56b8798a42294462e048`  
		Last Modified: Mon, 07 Dec 2026 21:31:35 GMT  
		Size: 78.0 MB (78004049 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4621b7feeebe10beed0e91fe399795c541b03976814da89e81665f394d0de1a`  
		Last Modified: Mon, 07 Dec 2026 21:31:32 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e8d5ae73056cf51df95042e4d013edaa49a3c74736f7c11d63e70dcfd56aca1`  
		Last Modified: Mon, 07 Dec 2026 21:31:32 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:94c6e4b445f83b66e2c84569a0accf281bc787f7cc5dfef62f2046869e8c5311
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7359600 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3c45c15d01609c31ebcec0bad5cd69e00305210e2debb71804b09dae15be877`

```dockerfile
```

-	Layers:
	-	`sha256:967ad4635672770b31203f18e7b171cc216a22622018ede854f341e12d15dcae`  
		Last Modified: Mon, 07 Dec 2026 21:31:32 GMT  
		Size: 7.3 MB (7342991 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b30a5e3ca1919012123116caea07a9a0e4f3e516d6b143c677e1e56548f165d2`  
		Last Modified: Mon, 07 Dec 2026 21:31:32 GMT  
		Size: 16.6 KB (16609 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:769ff741e219ff20db33e8123d8b77f8e6fa2642ad3133ce910a814b6f521dd7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.1 MB (219061358 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:517acd26c0f2adb958c12b42e9c8872450156f54ffb3471ce9014e61ee009789`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 07 Dec 2026 21:30:59 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:30:59 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:30:59 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:30:59 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:30:59 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:31:13 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:31:13 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:31:13 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:31:13 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:31:13 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a7b3c2def4be21beab904c65b00e9e8d5e9993e18f0ef4223d95274e82843b4`  
		Last Modified: Mon, 07 Dec 2026 21:31:35 GMT  
		Size: 92.7 MB (92662988 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb5aa6099d9c76de7ee8d6c5600e5bf055abcf29671e3b239f75460cf81bf10e`  
		Last Modified: Mon, 07 Dec 2026 21:31:35 GMT  
		Size: 78.0 MB (77984569 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4dd0c9773532867b6acdee87b9caf711d851f171730e1dc34d928b978489ac9`  
		Last Modified: Mon, 07 Dec 2026 21:31:32 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eca1ea938e69b38a8a538b2f813db22e0f0a2180865fd07b200479e1b7120e11`  
		Last Modified: Mon, 07 Dec 2026 21:31:32 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:8f71610d90a256a5dadd387f4e4cdf9e6d22d4d674e6b84989a58c7d8e17333d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7365525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d609600d0daf4c3047440e7fef7c2d2bfb7d69a1874838cadf7dc192ed23ffb`

```dockerfile
```

-	Layers:
	-	`sha256:7eef672621a6a9cf20d10648769463e884d0c3c4072eb5a05eb736e934cf45ac`  
		Last Modified: Mon, 07 Dec 2026 21:31:32 GMT  
		Size: 7.3 MB (7348775 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:08112e234c1e72cc0fbe31304ddd1e8d18b390fa4d12382191e4329635e6ccf4`  
		Last Modified: Mon, 07 Dec 2026 21:31:32 GMT  
		Size: 16.8 KB (16750 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:30981185c20246b8a5f0f60f7f86966f3fecd5ccb5a2690bca3f75b72daa78ea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.1 MB (228126435 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:193e23f9e8302b73f76828c1e95a17dc916fa3a5fe7d9b3c20e3d51e80bd9d4f`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 23:21:28 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 23:21:28 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 23:21:28 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 23:21:28 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 30 Nov 2026 23:21:28 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:50:21 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:50:22 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:50:22 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:50:22 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:50:22 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9c4c53f4227f64b683d481e800a3233283b5b820980db9cd50a40e6cd7167c0`  
		Last Modified: Mon, 30 Nov 2026 23:24:18 GMT  
		Size: 91.9 MB (91933301 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff4a1663f601c8fb1945c8d8895142719f871ebc35f4f10568ab6d0844d2bebb`  
		Last Modified: Mon, 07 Dec 2026 21:51:03 GMT  
		Size: 83.8 MB (83823086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6af3a6fb6f3aa372e4b76b7386ca48c47bf88ac8c9b4a8902d622c8cebc2da2e`  
		Last Modified: Mon, 07 Dec 2026 21:51:00 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4728e0e8fce904198e2cc4f1068e46ec5c09071fccf3153d1ca01cc4303be8b`  
		Last Modified: Mon, 07 Dec 2026 21:51:00 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:7fa92b8648bc68f82a724df77626fa1063157a29ade3a1d32e9d8538c8f00a30
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7346958 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:055930dbc9b69e466e3d0d161839549b63349ca8dce88eeb6a31c36c745e0a5c`

```dockerfile
```

-	Layers:
	-	`sha256:d9c59696539183cea4ccc7cf042dbd5e7e1f49ac70ba452869ef42419a22acde`  
		Last Modified: Mon, 07 Dec 2026 21:51:01 GMT  
		Size: 7.3 MB (7330290 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:51361da79c21c87c535480f1d1e870137162e69382f5f4dcd935025c749a1a71`  
		Last Modified: Mon, 07 Dec 2026 21:51:00 GMT  
		Size: 16.7 KB (16668 bytes)  
		MIME: application/vnd.in-toto+json
