## `clojure:temurin-17-tools-deps-1.12.8.1691-trixie-slim`

```console
$ docker pull clojure@sha256:0b51f1543503dfc24dd84803e3697f1cc585f6472ac1986056366799a6c8afa6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-tools-deps-1.12.8.1691-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:53cfe9a14ebc83a6fa7596e469e47af3dfc172cdff88bb10c91e35b79ae47c40
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **245.6 MB (245611357 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50321c13355b1eaa3bed44965f7866a6585bf891aadea5e1bc1efcc080ae8503`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 23:12:36 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:12:36 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:12:36 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:12:36 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:12:36 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:12:54 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:12:54 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:12:54 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:12:54 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:12:54 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2f7a73f4043dd04fac80cac556fb226c62255d2bb1f489e86ad09215b44842b`  
		Last Modified: Sat, 26 Dec 2026 23:13:43 GMT  
		Size: 146.1 MB (146114261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29d5f9cda7055d30264ec67ca9ca454cd02646594c16510091405a9422ddeb95`  
		Last Modified: Sat, 26 Dec 2026 23:13:42 GMT  
		Size: 69.6 MB (69565740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6620eedbe087a2ecbc7fd55c451305a2e855614f179f8d7012b9fc7251591df4`  
		Last Modified: Sat, 26 Dec 2026 23:13:39 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77a18615e3a668f3982edb600971589acaeacd639efc66746332f21ac1c4a5d6`  
		Last Modified: Sat, 26 Dec 2026 23:13:39 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1691-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:27122fc3fc5888dc91ea78f724c12018cbdb0c7e9f3dd2ef68ab6bac61397523
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5319597 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0d619d01e26ce48ec16c595c6c83009d09549f45713e75bf8d1389db88b60efb`

```dockerfile
```

-	Layers:
	-	`sha256:588a81aef55151ece6b162b2d4c6f6b44d8c2bd9498d7221c66c3fe5e1ac5137`  
		Last Modified: Sat, 26 Dec 2026 23:13:39 GMT  
		Size: 5.3 MB (5303631 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f313009f39c831d780ef842040c61b98199f3ad5a654955eb5a9601e15932796`  
		Last Modified: Sat, 26 Dec 2026 23:13:39 GMT  
		Size: 16.0 KB (15966 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.8.1691-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:d01ea18149de409fa66095492a57afb8fd52abc6a679a0f1d8e1a79ba0d2ecf1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.7 MB (244673585 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a51d6da147ca96fe26edab1026421a09e6ab9c728a0303c4899ba566438c4ba4`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 26 Dec 2026 23:19:15 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:19:15 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:19:15 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:19:15 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:19:15 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:19:34 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:19:34 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:19:34 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:19:34 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:19:34 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5bb53a95ce33ed7c8921663e57cfe54933ba6cce3b69ab8406cea74d33248328`  
		Last Modified: Sat, 26 Dec 2026 23:20:25 GMT  
		Size: 145.0 MB (144994596 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e205ae53ea5d8853c94010d75383f8be236e3dc19f467d6116c59298615112a1`  
		Last Modified: Sat, 26 Dec 2026 23:20:24 GMT  
		Size: 69.4 MB (69393157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfb0114e3302b7567a709318b05a4d3f61276cb5eb7cda12b5ae2ffa62990990`  
		Last Modified: Sat, 26 Dec 2026 23:20:21 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db3c24f9aa89ebfb21e7d99cc21f28fad95e894b89a7d65933e7cccd9cf4758c`  
		Last Modified: Sat, 26 Dec 2026 23:20:21 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1691-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:6d7bad16b6b778ebe301c23913afdb5e48a26298a12b83bc6bd89486d369aedb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5325504 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:73cfddbefc5c463b4a1ef7cdba6f4a1cf64f088ccfef427d8e6fde5722c028b9`

```dockerfile
```

-	Layers:
	-	`sha256:6ee29f2fc5bad8c56afc596031e6f4ea12b20f3070509f8c9b80762e3b314eb8`  
		Last Modified: Sat, 26 Dec 2026 23:20:22 GMT  
		Size: 5.3 MB (5309420 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f24e37e5555e277b929452f35a7a6f5a799c00ad58a63dde1fd3d666d9f7c5f`  
		Last Modified: Sat, 26 Dec 2026 23:20:21 GMT  
		Size: 16.1 KB (16084 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-tools-deps-1.12.8.1691-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:cefc957b0908f720f1ee49298feb1849ebf51906fd0a27fe2b8e75cf6156d421
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **253.6 MB (253616871 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6177de3fb4f8b295180e512ad2fee016962daf74fc4160bee441b8c2dfb9d064`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:23:26 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:23:26 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:23:26 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:23:26 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 19 Dec 2026 10:23:26 GMT
WORKDIR /tmp
# Sun, 27 Dec 2026 00:01:55 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sun, 27 Dec 2026 00:01:56 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sun, 27 Dec 2026 00:01:57 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sun, 27 Dec 2026 00:01:57 GMT
ENTRYPOINT ["entrypoint"]
# Sun, 27 Dec 2026 00:01:57 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7c6d91b3bb31e9f9856af580f3ff6b923dbb8d45e174849f944d54863e88f86`  
		Last Modified: Sat, 19 Dec 2026 10:27:31 GMT  
		Size: 144.9 MB (144893028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94331c1616e7d5c6819585f22d4c95e12fca9499dfc37e5f6135fc6b5fd25037`  
		Last Modified: Sun, 27 Dec 2026 00:03:45 GMT  
		Size: 75.0 MB (74983965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c43c71edfd3f75b73991e3de2a273dae57f820dcf1642267e87c0d9dfd08caae`  
		Last Modified: Sun, 27 Dec 2026 00:03:43 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:792d66f8b0414ab12de6aea5260d95107ba599d8fef90eb6122324af84974802`  
		Last Modified: Sun, 27 Dec 2026 00:03:43 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-tools-deps-1.12.8.1691-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:69a8e6431c3a3b5708a91a4f1a553a18058f402f41822950f2b84a10f92ebe23
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5322103 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e2e168291c65037ff8574c1ff3bce36bd73670ac53ab47707220fdbe8e4d59f`

```dockerfile
```

-	Layers:
	-	`sha256:be02f49a012af339a79ca4462c476957e5f4d0b1ac42d56ecde6f221f3cd239d`  
		Last Modified: Sun, 27 Dec 2026 00:03:43 GMT  
		Size: 5.3 MB (5307044 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:64ca60191e09a12195d08af365a277847a84183d4e753fe44672064c503da96d`  
		Last Modified: Sun, 27 Dec 2026 00:03:43 GMT  
		Size: 15.1 KB (15059 bytes)  
		MIME: application/vnd.in-toto+json
