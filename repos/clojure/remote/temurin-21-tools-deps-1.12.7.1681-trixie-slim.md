## `clojure:temurin-21-tools-deps-1.12.7.1681-trixie-slim`

```console
$ docker pull clojure@sha256:dd39426e261801d3eba2b014130b030db55fa832bfd2491082e7b07b7c12ae6c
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
$ docker pull clojure@sha256:5f6d3c6e4b758d2425dbb0383822352e89e244244d49c968622544766a6190f8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **257.3 MB (257274629 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e97ce038a13b8f4cd115e9fca9c2f78264f1db0db25c46f8e52cd8584cbff586`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:00:37 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:00:37 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:00:37 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:00:37 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:14:51 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:15:07 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:15:07 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:15:07 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:15:07 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:15:07 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42e3c868d9eeb5fc812a22adec6aba8603330623faf44a37a212cc8b6e17b1fe`  
		Last Modified: Mon, 30 Nov 2026 20:01:44 GMT  
		Size: 158.4 MB (158440914 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66107dab285c6868d79e2bb9cd6fd058747af350d424cb33cb890152289382d9`  
		Last Modified: Mon, 30 Nov 2026 20:15:26 GMT  
		Size: 69.0 MB (68989998 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf7304468efa82b8d9b1f9b3748dd6f29f7d4362b1111e147dca410bc58c80ce`  
		Last Modified: Mon, 30 Nov 2026 20:15:24 GMT  
		Size: 609.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2255eba3ea099fdc19c651d23cea6bcdd5483def993dbfd161860b6ed9c37e3a`  
		Last Modified: Mon, 30 Nov 2026 20:15:24 GMT  
		Size: 894.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:e25efb8c26921bc5fe7548e4aeb4528f855ceec6a8156f6e67ae8a44241354ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5278976 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:39eda46039fdca673ce6892262182f37db6081054beb1057f57bbca59c4efeac`

```dockerfile
```

-	Layers:
	-	`sha256:15808af91910ee47cf186665b247259b6132c3a5aa2ab244041c6983453b3e7b`  
		Last Modified: Mon, 30 Nov 2026 20:15:25 GMT  
		Size: 5.3 MB (5263965 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1e66ffc241ca9ed8a1f39b4262a971bbe6608a86dec3a1a24e8c0089e0c03eb7`  
		Last Modified: Mon, 30 Nov 2026 20:15:25 GMT  
		Size: 15.0 KB (15011 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.7.1681-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:a02fea8ae66b07fb771e23b1446e88939f85b6f6a345f22c583e3c9983011eed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **255.7 MB (255728173 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7a678eab65468b7da4ac93424b33b062be4a5c03d8b8d7d07b2d614cf99c5b4`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:09:16 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:09:16 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:09:16 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:09:16 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:09:16 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:09:34 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:09:34 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:09:34 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:09:34 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:09:34 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2d3a46ee8e8b1cd38c8c54d9b6a740b15c65e76ee73fa531c1b86dee904f55a`  
		Last Modified: Mon, 30 Nov 2026 20:09:59 GMT  
		Size: 156.7 MB (156720633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:494e9cf50b5497d7cd8f50c5116b8d8cdc860096d1d16cf61e4ab8e506c60347`  
		Last Modified: Mon, 30 Nov 2026 20:09:57 GMT  
		Size: 68.8 MB (68807966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ab3074190c570097f952a3661dfef7d25e853a98c9b471bd605f084ee794f58`  
		Last Modified: Mon, 30 Nov 2026 20:09:54 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d05fb029d89dd33d911f51a6cb4e6f8dc28a2a1d8693a956b08235d0ea32812`  
		Last Modified: Mon, 30 Nov 2026 20:09:54 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:ed1b36beea28f31cb757bd7563b9ac00284a2640569d150ddaa7506d447126c7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5285810 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:361c8d29a049617331ed517e6d99f516d6426c70e9010740986bd19c7c192ff9`

```dockerfile
```

-	Layers:
	-	`sha256:541583c2c2bce524335b3f891f28397471074332b418f1b99462b56a6c766f1d`  
		Last Modified: Mon, 30 Nov 2026 20:09:54 GMT  
		Size: 5.3 MB (5269726 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eb3ef4e09c3083e31441e3a1db0a4fc994785d63c3f51d0e7af06f2d073282e9`  
		Last Modified: Mon, 30 Nov 2026 20:09:54 GMT  
		Size: 16.1 KB (16084 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.7.1681-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:a46ff6d5288e7d70a9e53b8dca45792a9ed3ff54d1718407b2ea597ae0eab1a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **265.7 MB (265661281 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:466c9545715ec4a0833317bf419d88dbae625bffe1410c7e84d50d0d752e1113`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 12:49:21 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 24 Nov 2026 12:49:21 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Tue, 24 Nov 2026 12:49:21 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 12:49:21 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Tue, 24 Nov 2026 12:49:22 GMT
WORKDIR /tmp
# Tue, 24 Nov 2026 12:56:13 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Tue, 24 Nov 2026 12:56:13 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Tue, 24 Nov 2026 12:56:14 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Tue, 24 Nov 2026 12:56:14 GMT
ENTRYPOINT ["entrypoint"]
# Tue, 24 Nov 2026 12:56:14 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12647cb1982acab35a32331eceb3b091af09b3fb9e99410816786802b8882a0b`  
		Last Modified: Tue, 24 Nov 2026 12:53:40 GMT  
		Size: 157.6 MB (157596453 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7181ab422b1a12cb0022e696b4ad464fa2e73703af73e8a38813bd840a390b8`  
		Last Modified: Tue, 24 Nov 2026 12:57:06 GMT  
		Size: 74.4 MB (74410651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d6d749a033c1b2105be3ab0fa0c0c214e16d21e7e149ca5f832814dbde1d6be`  
		Last Modified: Tue, 24 Nov 2026 12:57:04 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fdf2bf11a1cbc039f3af26bdd9fdb14ad1c9c60d87eb601eb6794a6ddd501da`  
		Last Modified: Tue, 24 Nov 2026 12:57:04 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.7.1681-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:afb9a3efcd6400720ded87260254eeca8ae07f2e628773411dc8e4174d79e6d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5283104 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b32b9b93e6238c58842b4aab33e6cbc139447135b0d672966f3837140fce0348`

```dockerfile
```

-	Layers:
	-	`sha256:44d0db28d5b1eaf353111c9e42f7ac5aa569c55b99dfb0608823d94216201e15`  
		Last Modified: Tue, 24 Nov 2026 12:57:04 GMT  
		Size: 5.3 MB (5267090 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3c0b299f259d2468a9e410406f605f9b5a2cdb6c8a1a684872fd74101a38f4f9`  
		Last Modified: Tue, 24 Nov 2026 12:57:04 GMT  
		Size: 16.0 KB (16014 bytes)  
		MIME: application/vnd.in-toto+json
