## `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm-slim`

```console
$ docker pull clojure@sha256:a16af875281f574ff4b0c2ddfb4d926cb142f87f6b1941f96f2ae22b91cf9f62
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
$ docker pull clojure@sha256:2faffd76bd6eec55de1a65cfad9fffbb54e28994aaf485653ee99c450b39ebef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **253.2 MB (253206728 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7da4393e75049143a22bbfbf3452e73a90fe9dc8aec92b75afa1b49ee5b775d`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:16:26 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:16:26 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:16:26 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:16:26 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:16:26 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:16:39 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:16:39 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:16:39 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:16:39 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:16:39 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d4b124578826f0e12f23f61806168996bdd65225679a83b1469a99e3ffe4e48`  
		Last Modified: Sat, 19 Dec 2026 03:17:32 GMT  
		Size: 158.4 MB (158440957 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac7ad8c8197249c9529396c9f2cce2a25b265426280fa742de1cd8ff900063f5`  
		Last Modified: Sat, 19 Dec 2026 03:17:31 GMT  
		Size: 66.5 MB (66510446 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a57cbe4e5d84ed945d6c4a6d4c01f60999b61e88ac9aa39500b9e22d01296e22`  
		Last Modified: Sat, 19 Dec 2026 03:17:28 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f156d81dab257614cd0a36dd9b6e2ba755087fd08b2c85c95a06728e565d39e`  
		Last Modified: Sat, 19 Dec 2026 03:17:28 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:3c75c97a8dcb6fbb5eb9723ef2567ba5328dcd0d9ad4c6df3df7828386121c7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5178935 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53b8fa279f7c8175cc08eedbcbc9bab3477919325420df821230ac04a6657158`

```dockerfile
```

-	Layers:
	-	`sha256:e7849c7aa2dc268b7f898a974d3e70f460be5021a3f1b45f75f0daeb62859ea9`  
		Last Modified: Sat, 19 Dec 2026 03:17:28 GMT  
		Size: 5.2 MB (5162946 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9f97e6dadc36c0e954b69f18d19aec8fd6abd5399935abc7989771e41175e6cc`  
		Last Modified: Sat, 19 Dec 2026 03:17:28 GMT  
		Size: 16.0 KB (15989 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:899fa344db2d09982f7f9938c6e93a50e0b1739d2a86ef09595c81637057c9de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.4 MB (251372323 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c504b6d1be3ce4ad2297b688399cbfd8fb3bb9b6c28492795876373e5912d22`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:24:56 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:24:56 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:24:56 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:24:56 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:24:56 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:25:11 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:25:11 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:25:11 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:25:11 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:25:11 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:702665680c9bb4548414b1b39ccacb90d5e87922fad8e468a34c5e88b1020776`  
		Last Modified: Sat, 19 Dec 2026 03:26:11 GMT  
		Size: 156.7 MB (156720639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:434ca61928c0f3e3ccb5dc3851f8580fb2432d676ee6614fb88a353bb8d4c94c`  
		Last Modified: Sat, 19 Dec 2026 03:26:09 GMT  
		Size: 66.5 MB (66496030 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a749cc8be0506a6eec6ca16f9d46d966fbdd666311316862dfde64fc62b1b67e`  
		Last Modified: Sat, 19 Dec 2026 03:26:06 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbe8b71afac61f6e43e6de588bcb1d85ff539b127d8ac3990d159d68fb60e828`  
		Last Modified: Sat, 19 Dec 2026 03:26:06 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:4dc631794a1fb845b38bdb8350df71be3f8a38eb6dd30a6e4817ba35e0a1676a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5184814 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d53dddc40ea4d0ae03c37d2302569e5530e91caf02c7f44e6e552c23c1cded2`

```dockerfile
```

-	Layers:
	-	`sha256:bc2e8c97635e78a6157d6673147eaaf405e195ab7aa96eee251191cae11704f4`  
		Last Modified: Sat, 19 Dec 2026 03:26:06 GMT  
		Size: 5.2 MB (5168707 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f3d9f828eac761fb567aaf00be4f17ea5c1eaff682504f9d17db05e188ba40e0`  
		Last Modified: Sat, 19 Dec 2026 03:26:06 GMT  
		Size: 16.1 KB (16107 bytes)  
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
