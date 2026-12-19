## `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm`

```console
$ docker pull clojure@sha256:e0523c512c700d195cf505c497528cb04ce78dcc295b2a2e190d84841cd37494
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
$ docker pull clojure@sha256:23a97cf89ceef52d825dc5408649e9e49902da11156cc72e038613d1e427bc16
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **220.2 MB (220189712 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae6d5647a4a022d30a34ca039341c3dba22cbdb20b42beac8601787b2a948f4d`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:19:05 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:19:05 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:19:05 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:19:05 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:19:05 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:19:18 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:19:18 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:19:19 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:19:19 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:19:19 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff2cf1cf8ed78d6fea16d30a7d4c2fc9832ceb619871998cb25241888994f38c`  
		Last Modified: Sat, 19 Dec 2026 03:20:15 GMT  
		Size: 93.6 MB (93649683 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:616b3155fcda4d06743f1ba450544475a941c8aa924c86488c2d9394d8c61f72`  
		Last Modified: Sat, 19 Dec 2026 03:20:15 GMT  
		Size: 78.0 MB (78004714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:041e0fb5398c50f6286eb248568cbba6d7d27fe5a15a8fc0b8dd4fb7c9dd1af5`  
		Last Modified: Sat, 19 Dec 2026 03:20:12 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38ee996baa05bbf5cff460ae2d5586b3d731359a84dadb66c13fc9bce56184e3`  
		Last Modified: Sat, 19 Dec 2026 03:20:12 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:771d6ccd23e947a1bb357915e672b5df54095d69618c1953e0012d0ee51bd1b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7402561 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2eda64e777302d876cb14f5f18369cddb6e100fe97c7b633cb18e2a1072ca305`

```dockerfile
```

-	Layers:
	-	`sha256:cd1982431e4a0b461735ee0f1e8467acfba987eec35a5f82d0fd9494e2f2f279`  
		Last Modified: Sat, 19 Dec 2026 03:20:12 GMT  
		Size: 7.4 MB (7385952 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:453e0c7118fc3378697f4a11fd9cc9649688806729053aec835528bf3f6d60e1`  
		Last Modified: Sat, 19 Dec 2026 03:20:12 GMT  
		Size: 16.6 KB (16609 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:c07c895a64aec0eaa82782bfe07b7b540e855ba72e6883c51ced92827bf0f2e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.1 MB (219081063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af4bcc0421dc6de1e63a809635b73d6f5144c02b9703a1f74d7e5ce70fc8a578`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:28:40 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:28:40 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:28:40 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:28:40 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:28:40 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:28:54 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:28:55 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:28:55 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:28:55 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:28:55 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f9d0ccfa40122a37d7531f8145f3074bd80f9f82f21aa35eb1092d4923d80d2`  
		Last Modified: Sat, 19 Dec 2026 03:29:51 GMT  
		Size: 92.7 MB (92662950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad9a43a020a5581b192e12c9e931a691db5c7690daea9694b1c3f001668809c9`  
		Last Modified: Sat, 19 Dec 2026 03:29:51 GMT  
		Size: 78.0 MB (77985235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2b9f973045f36948df4c4c27092f6b77c155ccadcddca2bfd51e63479924f1e`  
		Last Modified: Sat, 19 Dec 2026 03:29:47 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f52c52d6a23fdce5fa846b8638585ef97fe11bd9b12b0080f53d4dc9f2cdf18`  
		Last Modified: Sat, 19 Dec 2026 03:29:48 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:c3bce3a257517d1a37f97ca20398ab2972ab371b0ab27ff86cec183e4c6e8f97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7408487 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f16bdc509f6eb5b55d3845795135c91863d0b05589fcc2a1965e15b77d783c2`

```dockerfile
```

-	Layers:
	-	`sha256:c3a14093258ba33d87aa6a5d38a286d112970890ee077ac2443e1e9b2ea756d3`  
		Last Modified: Sat, 19 Dec 2026 03:29:48 GMT  
		Size: 7.4 MB (7391736 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:187077487d43576992e1cc8b9cf6effce31ae935697b2f2cc88f12d1e54c2c0c`  
		Last Modified: Sat, 19 Dec 2026 03:29:47 GMT  
		Size: 16.8 KB (16751 bytes)  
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
