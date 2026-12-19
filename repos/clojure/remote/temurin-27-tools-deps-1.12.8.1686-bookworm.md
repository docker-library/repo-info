## `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm`

```console
$ docker pull clojure@sha256:c21582a9b55c5dce6b86e967f82bb9d7b452eb792cffaae3fbd3dcf861c27739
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
$ docker pull clojure@sha256:0b3f681b463b6b945fa5c161f429fe752b95fc57c3b678343a3cfc56bdbb673d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.1 MB (228124512 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:efdec61cab5f1ef08d4e1ccbd5ad184d2a02a24610c917ff95dd9e511665e1d7`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 10:57:54 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:57:54 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:57:54 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:57:54 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 10:57:55 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 11:09:18 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 11:09:19 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 11:09:21 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 11:09:21 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 11:09:21 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:3ca6c6372adfd8daad98d5b6cc189a99f9807303b30f3e05015b6e191c16b9ad`  
		Last Modified: Sat, 19 Dec 2026 01:15:23 GMT  
		Size: 52.4 MB (52366796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef103a9c89b678688aca3d063305b6c772a5f28b654cf41ba75725ba6754ddec`  
		Last Modified: Sat, 19 Dec 2026 11:02:28 GMT  
		Size: 91.9 MB (91933320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:310e0e2701e6e822e9f5090b470fa304a3ca1299bfc5ac6078f0ee3e33ddb288`  
		Last Modified: Sat, 19 Dec 2026 11:10:49 GMT  
		Size: 83.8 MB (83822853 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b5ccc7f045a937da5d7407a1c7b5500e2bb00bc2dd87184c7c0d4cdf20e2e0b`  
		Last Modified: Sat, 19 Dec 2026 11:10:47 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bc7dba12e299a88228938657c842323431bf881d5fc1e1e2bda56d28caf1a45`  
		Last Modified: Sat, 19 Dec 2026 11:10:47 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:29e30e1f1f1810dcba5bbd385da5cf2d16f7c84b365f4ad30f8352452c5ae212
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7389259 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ef1629a71f712dbed477594a88fb374866fd40c2f82fda1a5328cc35393686c`

```dockerfile
```

-	Layers:
	-	`sha256:eb5001adbc19c1ae4f7fd2125814a737447b765341b667bbdf092407b1afb85b`  
		Last Modified: Sat, 19 Dec 2026 11:10:47 GMT  
		Size: 7.4 MB (7373543 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3a3c314c26fc715705033a210f544878c9591f945653e78c40e28e59423b0537`  
		Last Modified: Sat, 19 Dec 2026 11:10:47 GMT  
		Size: 15.7 KB (15716 bytes)  
		MIME: application/vnd.in-toto+json
