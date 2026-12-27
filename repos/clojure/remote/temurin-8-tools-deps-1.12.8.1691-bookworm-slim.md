## `clojure:temurin-8-tools-deps-1.12.8.1691-bookworm-slim`

```console
$ docker pull clojure@sha256:53a999cb5d2f77bb434e427888e8b6349b7aefd8493cb479d3c192d891555e51
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-8-tools-deps-1.12.8.1691-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:63949bce6734cfb0c0e725b0b88c958b19b182f36a2f3ce1b8572a3057857019
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **150.5 MB (150534655 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d4b99ed94873f60854842a09cb3f1ec5709d1052434fe21da6f928aad28478a`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:09:08 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:09:08 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:09:08 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:09:08 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:09:08 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:09:24 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:09:24 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:09:24 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7d5052d1c9a83c9b4d49ea81e1cc3acf387de3105ba530a017504e6dddb1521`  
		Last Modified: Sat, 26 Dec 2026 23:10:08 GMT  
		Size: 55.2 MB (55210252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0cafaecd51eeac7c968d58f3c52ab20a3a41220d61430b23a7d70c0c1174453`  
		Last Modified: Sat, 26 Dec 2026 23:10:08 GMT  
		Size: 67.1 MB (67069977 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5243ac2d5ff04fc65b4d5621fdb172e525d61de6240daceca3d0ebf2d0f1662c`  
		Last Modified: Sat, 26 Dec 2026 23:10:06 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1691-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:00cf2ca82d6c4cd59fd4e122e4f3d141defed3bc33f0bb8d85842d93e970a0fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5304637 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9caab7f27dcf7b1ad17806ed9b9aaae2f9c166083cbbc4d11f5e5cf3d0a54f85`

```dockerfile
```

-	Layers:
	-	`sha256:e951469bb75727d31730e0bac8418a47258b6aa099198ba6b094d51ca310fa14`  
		Last Modified: Sat, 26 Dec 2026 23:10:06 GMT  
		Size: 5.3 MB (5290235 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4654c553f459eccd7f73e2292d9e376c748b7806fbed5c7dcba513911dd4c05c`  
		Last Modified: Sat, 26 Dec 2026 23:10:06 GMT  
		Size: 14.4 KB (14402 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1691-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:130b4145b2d8e9fbe78f80afa8d24c0aa829bf1bb5124de243a280f7e3aa5ff1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.5 MB (149532444 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85d3464c5180766174441698f241c09f16f2133162e4324b77b63445a007bfc9`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:14:09 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:14:09 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:14:09 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:14:09 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:14:10 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:14:25 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:14:25 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:14:25 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94445542992a2d863c3989d7c57777b709e82c9f7d8ea50b65175ce542214f24`  
		Last Modified: Sat, 26 Dec 2026 23:15:15 GMT  
		Size: 54.3 MB (54306538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4642b4d23c75edf9135b8fded165892ea0595b8f04438e5c16236622ff4ce4d1`  
		Last Modified: Sat, 26 Dec 2026 23:15:16 GMT  
		Size: 67.1 MB (67071147 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2592d99843995d7014ccb0f84f7baccd603780f4a6f1d9b685fb89b028a3a4d7`  
		Last Modified: Sat, 26 Dec 2026 23:15:13 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1691-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:27bd8aa68457ef438c66d54fe668b660e3eca1e2aea786a067b0fc0e18941d70
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5311216 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf15585cf1742200e53febfa2c4ffaad8adc7f9f68ba56c33173f3fcf333b318`

```dockerfile
```

-	Layers:
	-	`sha256:03d17e198aff3b0b02d68a36eb25af0c046ba5a9ba77c9e4f405d05652b5fd77`  
		Last Modified: Sat, 26 Dec 2026 23:15:13 GMT  
		Size: 5.3 MB (5296696 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1ad03492fa976c0e02a3bb4e5056c81d2d6692aba889c3132329a761c77551bf`  
		Last Modified: Sat, 26 Dec 2026 23:15:13 GMT  
		Size: 14.5 KB (14520 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1691-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:67bf1ae3b071b4c85ac6e3126ab58b03715acc179c961ccdb8b87a88efd37580
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **157.7 MB (157711282 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8b2f75ae2b0c650f2177576c4c62e9f978a2b5aee95657ea8225609be9eff354`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 09:58:09 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 09:58:09 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 09:58:09 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 09:58:09 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 19 Dec 2026 09:58:10 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:41:41 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:41:41 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:41:41 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:fbd221c38139283867b43213e565333d03e80e13ea06e98d50f7efdac0381ae6`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 32.1 MB (32087386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:881e2b130aefafc3f600ad73c9c53c255951a97de9091d08e6b32bc467bf405b`  
		Last Modified: Sat, 19 Dec 2026 10:00:17 GMT  
		Size: 52.7 MB (52706472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2152a565d085452015e45ef488f65381c2c1f647d30d66847914009ea2f20c07`  
		Last Modified: Sat, 26 Dec 2026 23:43:24 GMT  
		Size: 72.9 MB (72916782 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4eb6950cf18cf08b59056c8a893b044b06e5e0d6ab02cecbe7548a4f007f23dc`  
		Last Modified: Sat, 26 Dec 2026 23:43:21 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1691-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:59a91345095ac42aa4a34f0abaa80496bd0d32a92a56e560230a6c47b2497b76
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5309362 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f4f7f0685813a4e425ac661cfdf8c1e86e7cb8b48e507f1ccf0e7ff0b2a465d`

```dockerfile
```

-	Layers:
	-	`sha256:a46ecb00e973e5af3a441c1c1c2d06229fc4f76c89454418445cf7cfc7cf6c62`  
		Last Modified: Sat, 26 Dec 2026 23:43:22 GMT  
		Size: 5.3 MB (5295866 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b732117ffca7dc0d752fdc5ee9317b47cbc5aac1c8424bae2188fe8c4adf9b60`  
		Last Modified: Sat, 26 Dec 2026 23:43:21 GMT  
		Size: 13.5 KB (13496 bytes)  
		MIME: application/vnd.in-toto+json
