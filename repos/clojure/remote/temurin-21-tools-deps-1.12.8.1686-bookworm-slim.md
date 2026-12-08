## `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm-slim`

```console
$ docker pull clojure@sha256:54d9c6dfccfab60e4eb81fb6255b2af30bf509c00a8703f8da2e50f9a55d7363
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:308769150bba05ac5706db4e976536ef5c0c262a13d1ad2007ff6b31181b6f8e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **253.2 MB (253200882 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a161da60a0d6c199560cc028b70d72850a5a076d086d54ab1ce93c746221a026`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 07 Dec 2026 21:30:05 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:30:05 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:30:05 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:30:05 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:30:05 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:30:18 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:30:18 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:30:18 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:30:18 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:30:18 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:668604d354f96cd604535791f671f99f1ca87d2bbb4ae8944946a3b841e2a94b`  
		Last Modified: Mon, 07 Dec 2026 21:30:39 GMT  
		Size: 158.4 MB (158440962 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36f54f03f213d978901e6956eda3e3c3e1c60ecc9703261de92b001171bdc251`  
		Last Modified: Mon, 07 Dec 2026 21:30:37 GMT  
		Size: 66.5 MB (66510421 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08ef21fa1753a070c2ce8a3a773db17a5b966c591342600ab9fc6e1e5b153925`  
		Last Modified: Mon, 07 Dec 2026 21:30:34 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00427939ad4a3523ae8e14e724794ef9e8139da93f85b9a41a9d2ebaccbc4c09`  
		Last Modified: Mon, 07 Dec 2026 21:30:35 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:da2f68b83ef6ba699b3b4f04641605ddfa7d7c14ebe859e76cb1fec2824116df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5135974 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d319f4d7ebc16af47a5acea1f5628db8674f011d0b478c9a9cadaccc2848f402`

```dockerfile
```

-	Layers:
	-	`sha256:f2b27c28f47034e1496124057d421afd7ad36278583da29d7a2d02def21a0975`  
		Last Modified: Mon, 07 Dec 2026 21:30:35 GMT  
		Size: 5.1 MB (5119985 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0265c34b6e557d0adb5a0a5410119b4ceadf98d98a4d9e773b39cc1512b4be86`  
		Last Modified: Mon, 07 Dec 2026 21:30:34 GMT  
		Size: 16.0 KB (15989 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:45b5ccb2253465240c6f689b8632720856a69604963a2e36d9de493418474c80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.4 MB (251362600 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec8191071236682c60f364a94a0a0c1cfa76b433f366518b1623046f0cc2409f`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 07 Dec 2026 21:30:10 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:30:10 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:30:10 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:30:10 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:30:10 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:30:24 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:30:24 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:30:25 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:30:25 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:30:25 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3126c37d6ffb9caefe27e5990dfb131ad70893eef309d5800307c5cb4ac40d6`  
		Last Modified: Mon, 07 Dec 2026 21:30:48 GMT  
		Size: 156.7 MB (156720669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68cdcc3d74b84ff25b2ba8ce34d91579703747aebff52bee27805e971b24975f`  
		Last Modified: Mon, 07 Dec 2026 21:30:46 GMT  
		Size: 66.5 MB (66496089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9191abbe79087fc6ec113ae4f5abd8e1dce7cee753cd208e21ab1a81c4d2e9e`  
		Last Modified: Mon, 07 Dec 2026 21:30:44 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8a72a6db9095fd1ee5660cbcfd36ab0af7e7a8ac61a11162f02d173322eb5a0`  
		Last Modified: Mon, 07 Dec 2026 21:30:44 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:152faaba9639bf8d24d39e7dd72dd5f7c0268038697c998fe2e1812e50b9719f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5141854 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b45c8e27ec4ccd40c1d01fabc224caedf7a2bc626f481f58e49a3be872e96859`

```dockerfile
```

-	Layers:
	-	`sha256:31952eb7deedd566869a5f9e756534072a6bfe310fad6af8b5ffd003a5165a57`  
		Last Modified: Mon, 07 Dec 2026 21:30:44 GMT  
		Size: 5.1 MB (5125746 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a27b19013f0615ef8e075cf5d5fd6cead48acb2d3bb92494a71ec7eacafc7027`  
		Last Modified: Mon, 07 Dec 2026 21:30:44 GMT  
		Size: 16.1 KB (16108 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:14e4e71a770a3c614dd537f1feacf8ecc3d24ebb6dfb939c164a9c9583d10aac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **262.0 MB (262026415 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a93e245d209620c506d05eb910ee135920d73d5cad3c561f5c6aff928071e5b`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 22:47:01 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 22:47:01 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 22:47:01 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 22:47:01 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 30 Nov 2026 22:47:02 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:42:39 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:42:40 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:42:40 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:42:40 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:42:40 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b0eceb121731e51f92a26c4612289c4659679c177fcfb6f9abf5d28637835ee`  
		Last Modified: Mon, 30 Nov 2026 22:50:10 GMT  
		Size: 157.6 MB (157596500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ea0e5eaedf8cdc4c6e1f6526a1c1ffbe9eafd3236e3c57d1c7a659835d032c9`  
		Last Modified: Mon, 07 Dec 2026 21:43:24 GMT  
		Size: 72.3 MB (72334870 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:113ba5008c0c7c188cc04c9334e1249c31783ae7f47aae47253ad9caae355298`  
		Last Modified: Mon, 07 Dec 2026 21:43:22 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13fabd1cb1504190db387c1a856cf4df6a64fbfabe97f1f71ceb8e0f7f782b17`  
		Last Modified: Mon, 07 Dec 2026 21:43:22 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:d4e423c740b6f6ad9f4dbaf51bfac757ca9ad2d2be9fe904d3e46f42daa66751
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5139935 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:15aab0d61233cf533358e8c2562ebe733f88995882cc49ea0ae98d461227afa1`

```dockerfile
```

-	Layers:
	-	`sha256:c0d9a0802bfe902bea18b19539c3bd467e98e05731331a2ffcba7130c217e637`  
		Last Modified: Mon, 07 Dec 2026 21:43:22 GMT  
		Size: 5.1 MB (5123897 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5154207f561c07d22a31ee555825d255b9902b56fda13b3f901eaf6c302150ed`  
		Last Modified: Mon, 07 Dec 2026 21:43:22 GMT  
		Size: 16.0 KB (16038 bytes)  
		MIME: application/vnd.in-toto+json
