## `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm-slim`

```console
$ docker pull clojure@sha256:6f1894c17fbc58f55e1da383674e9c51f04e5733bb5d14be1ae3dee16995ed04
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
$ docker pull clojure@sha256:976d3b0653118606fb8c8f764cee3f272c4b4da0655e1e2b2ba75467e6d2cfd2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **262.0 MB (262019970 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d90c9570d0ab49d03b6aaf8d5b9791ec8632131d2292369d5a03fcd36a23bef`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 10:32:28 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:32:28 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:32:28 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:32:28 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 10:32:28 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 10:41:45 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 10:41:46 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 10:41:47 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 10:41:47 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 10:41:47 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:fbd221c38139283867b43213e565333d03e80e13ea06e98d50f7efdac0381ae6`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 32.1 MB (32087386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d12f6a282e35ce1ffaa1b126344df1dd1baf5c412f66f6162de71704fe018db0`  
		Last Modified: Sat, 19 Dec 2026 10:36:06 GMT  
		Size: 157.6 MB (157596441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c16c182485c7045195ecb19917610a6df9f6b4766c7b2801e63824e75cabf10`  
		Last Modified: Sat, 19 Dec 2026 10:43:08 GMT  
		Size: 72.3 MB (72334604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da543b01e8515062b02270c108852a94fc5ba1950ec682a11eb81b1056d1bafc`  
		Last Modified: Sat, 19 Dec 2026 10:43:06 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42065ff8e9f4e47d4df185b1a3b19e4d4e72f2c266bcef8c269e6193b909001e`  
		Last Modified: Sat, 19 Dec 2026 10:43:06 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:78390822c50f418f214af1b08dea183b01b3711a2ff331f7ae045abe88b179f8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5183187 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:636e531e69206f237b6b4792a345dd1d90d95921b633e46e23939df9279cf78d`

```dockerfile
```

-	Layers:
	-	`sha256:343cf8e016cd0ac3bb09a8b1e1939e72952febaec1b590f3c723ed41b9b4cde0`  
		Last Modified: Sat, 19 Dec 2026 10:43:06 GMT  
		Size: 5.2 MB (5167150 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f19e999afdb835e30803f1e9b51d7ab3be3562fbd0364ddb0029c1a29a7ed3af`  
		Last Modified: Sat, 19 Dec 2026 10:43:06 GMT  
		Size: 16.0 KB (16037 bytes)  
		MIME: application/vnd.in-toto+json
