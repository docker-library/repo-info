## `clojure:temurin-17-tools-deps-1.12.7.1681-trixie`

```console
$ docker pull clojure@sha256:00d47ca86fb17a4f29999ef4b55f097e0319b40f32d650688c3803947e5b6350
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-tools-deps-1.12.7.1681-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:ce0f896da4983ff08805319d55a038a3be427bde5ca78df36ce604aad2e49b36
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **278.1 MB (278106811 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d1ceeb19c1e0a714e98630670e08d5cf7c9c159ab051afe191de8e3b591f9bb`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:13:18 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:13:18 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:13:18 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:13:18 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:13:18 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:13:34 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:13:34 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:13:34 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:13:34 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:13:34 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfe7d79cc82198e2002f4afb6f639567f24c7dcd98c81f65a8a3a4fbf62fa1fe`  
		Last Modified: Mon, 30 Nov 2026 20:13:57 GMT  
		Size: 146.1 MB (146113423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9eea9cd05247d04b44081ef7bbdcdf22a86969e1d1abb51936d627bb4706f8fa`  
		Last Modified: Mon, 30 Nov 2026 20:13:55 GMT  
		Size: 82.6 MB (82582560 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c56fbb3bcbd6fe334799b25d85de463732a6978486ee32330b4e14077191276`  
		Last Modified: Mon, 30 Nov 2026 20:13:51 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c3ff8d97ff06ba470c7e3515851972512c52395bbcd4c286efd52817f9ef544`  
		Last Modified: Mon, 30 Nov 2026 20:13:51 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:6c2558c214ce3dd549975e10632bcffbaa99d31cb1ecdd43c0a60e13f13c4b0b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7491923 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2cedd51b2ec58c5fd3903c163d63642de442a96f2246aba74849fa2b09143d59`

```dockerfile
```

-	Layers:
	-	`sha256:838349f3359552f042db8b9840361aef2c03cbd3751052184de386853ccdcf3f`  
		Last Modified: Mon, 30 Nov 2026 20:13:52 GMT  
		Size: 7.5 MB (7476015 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6164e8b05be4f9e4dde75f71543639595d744977ac822c2ca5d8364fc088bfd5`  
		Last Modified: Mon, 30 Nov 2026 20:13:51 GMT  
		Size: 15.9 KB (15908 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.7.1681-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:b09fa82d76cb0a8fc731ee14ad0ed439f78b72809eb2bc3f4f169f7507a4e367
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **277.2 MB (277177896 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22870a148d43ccd66f737394ce083a238d8e2d0783d319ab6befe3b0cf9feb28`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:07:28 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:07:28 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:07:28 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:07:28 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:07:28 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:07:46 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:07:46 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:07:47 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:07:47 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:07:47 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:030439f3cdba7d1b2a24fa4087ad42f5cd6c3248c62295c6114c4bb9fc3ed371`  
		Last Modified: Mon, 30 Nov 2026 20:08:12 GMT  
		Size: 145.0 MB (144994597 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e6b4e0d54ba2734378c62bdad6e903983dd29b82f3ff9f5d37873ddf7d0cedc`  
		Last Modified: Mon, 30 Nov 2026 20:08:10 GMT  
		Size: 82.4 MB (82411671 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31e32078c67ee19c6715a7b86a369a6ef447d5a4bee99daa94f82c7c258d1a7d`  
		Last Modified: Mon, 30 Nov 2026 20:08:07 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74aa6d5fc4a51b52957ad752f8a439d40186d79d8c4660e615d2915059987c83`  
		Last Modified: Mon, 30 Nov 2026 20:08:07 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:64d5aeffb35f205e2d8e87fd92b52a7e50757559e9bb934f5e2ff44cfb52b45e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7498434 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c364bab283a9f70c0eefc1afde21af043cf030bd4a0c331583ffeb3ea19774c5`

```dockerfile
```

-	Layers:
	-	`sha256:b0387ebb544f4fc2495ef28f22107665a91fa9797cb0b5083192601a5a84d642`  
		Last Modified: Mon, 30 Nov 2026 20:08:07 GMT  
		Size: 7.5 MB (7482408 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:304210c7e7d7058a210abe19423768fe43890cea7280f1b9f39fb89eb9a65a0c`  
		Last Modified: Mon, 30 Nov 2026 20:08:07 GMT  
		Size: 16.0 KB (16026 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.7.1681-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:2ccf0c0de4a09b95e18bac0d981cb773be7cbca1069fe7065ac7a169cc1fa121
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **286.1 MB (286128297 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a72393493b56526fb4ce7e2439dc4d89948d65835306b198c13a8126fe197bf`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 21:04:34 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 21:04:34 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 21:04:34 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 21:04:34 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 21:04:35 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 21:11:58 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 21:11:59 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 21:11:59 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 21:11:59 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 21:11:59 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d614f0fac375e17d3f850b37352d0d913b1b3fc5f4a01d4e34330702a757396`  
		Last Modified: Mon, 30 Nov 2026 21:08:02 GMT  
		Size: 144.9 MB (144893083 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfc8ead3af78bdd8c1c59f1be01a4c17eb43c5874c14267d38fc60b2bd5b411b`  
		Last Modified: Mon, 30 Nov 2026 21:12:43 GMT  
		Size: 88.0 MB (88003828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32b8f7c97b2783f511d1514dda30a3b7f4fe664d06624d23cf3797025cfa9f48`  
		Last Modified: Mon, 30 Nov 2026 21:12:41 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd5bb598c794fb53d0240b93ff0e5dfc1b4e98420eb27d709c20c29dc06f1f99`  
		Last Modified: Mon, 30 Nov 2026 21:12:41 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:268f4a899644b0a97abd2724f2f952876b87f973184b24a15182efa7ca2b7073
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7495139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c7090961b5db5a432756884065ce1da6f0af35710caab77417c3f09776ae261`

```dockerfile
```

-	Layers:
	-	`sha256:f1103a400ab99d79512c8e57bea6f89bed3cdecc27f633a245a6aeb09191c7e1`  
		Last Modified: Mon, 30 Nov 2026 21:12:41 GMT  
		Size: 7.5 MB (7479184 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:04b48a8368502ce027e768d4e6639adc55c0b3599894857fa6ec1c880b77de17`  
		Last Modified: Mon, 30 Nov 2026 21:12:40 GMT  
		Size: 16.0 KB (15955 bytes)  
		MIME: application/vnd.in-toto+json
