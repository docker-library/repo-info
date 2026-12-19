## `clojure:temurin-21-tools-deps-1.12.8.1686-trixie`

```console
$ docker pull clojure@sha256:7be3d3264e3ecc2a1e953472800367eedcf71d3a2f7e92fdc024528be39aa9e9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-tools-deps-1.12.8.1686-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:bb762c878f826b694834774c834c6344cabca28312a5801a2acdcc376dd83bd7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **290.5 MB (290541579 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69a628ff4b368c5bab023167f45dbbd536e39295249c65db356cb3b91c1c6229`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:16:27 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:16:27 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:16:27 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:16:27 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:16:27 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:16:43 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:16:43 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:16:43 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:16:43 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:16:43 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98f15420a2aaa5cef38c5974c7974442bacf6d39ad66ab178957377a900bf766`  
		Last Modified: Sat, 19 Dec 2026 03:17:36 GMT  
		Size: 158.4 MB (158440957 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d6ae89d10a65ffd79860b2bfcc0f0d425920030ff507437d3759b77315fbbd0`  
		Last Modified: Sat, 19 Dec 2026 03:17:34 GMT  
		Size: 82.6 MB (82595089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b57b2ea487e1a53d526232f78496fa22c75f808ba119f300d24149244664bde7`  
		Last Modified: Sat, 19 Dec 2026 03:17:31 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ea46e4c097fc33d3e4d83452c1391557ab23c5b1bedd9902eb4110616b93f6e`  
		Last Modified: Sat, 19 Dec 2026 03:17:31 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:19efc8ceb48584faa4d34e6cdec922e7570ae41baab11a539ea9d252137f1885
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7537139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a38cba11da46409d14dbf0eecb6f39e526688585b242528bf496e49c9ff6928`

```dockerfile
```

-	Layers:
	-	`sha256:60f38bd00edcc98b6e1ac720b9887612d8c5b7f22e8298262acb84fa5c574e74`  
		Last Modified: Sat, 19 Dec 2026 03:17:32 GMT  
		Size: 7.5 MB (7521232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:074eca09385447e81a790a993cdbdabf087402ab84c832bf21d3925363988b17`  
		Last Modified: Sat, 19 Dec 2026 03:17:31 GMT  
		Size: 15.9 KB (15907 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.8.1686-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:27c2c932f78cbd85b47e7b96dca4fbc49dfe386977d0406445b38daae45d3548
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **289.0 MB (289004885 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59e6f8d9be1102089fe4dbd94180b1a8550b86b808e352923b9857a51174b6f9`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:25:24 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:25:24 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:25:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:25:24 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:25:24 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:25:42 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:25:42 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:25:42 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:25:42 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:25:42 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4194570faa4201e9218860c5474d589b82715691f82d0db978e706bd7ac8974c`  
		Last Modified: Sat, 19 Dec 2026 03:26:44 GMT  
		Size: 156.7 MB (156720640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13f76db9da99bb53d1aa64f98c083ea31f04a432c8b99027a0219a4937ae2d22`  
		Last Modified: Sat, 19 Dec 2026 03:26:43 GMT  
		Size: 82.4 MB (82414641 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdc5bb7e2e45fafff069f37d40c6fcabf5bb5e1f7a79b428665dd09198795ca9`  
		Last Modified: Sat, 19 Dec 2026 03:26:40 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:935b707c8505521e5666435a26b10b4b4d70652ed2f89351c0d9ef74c55dca54`  
		Last Modified: Sat, 19 Dec 2026 03:26:40 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:5f4ef9e7e7d8efec562f357273517f5a55be7d606b8303844996c6421cab6fa4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7543678 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4c4a3ffa923cb9f7cc6fc48764fa67f86607948220850a285a3856f38751cbc`

```dockerfile
```

-	Layers:
	-	`sha256:e84245b9c50d8493ac1a0a83ae9e8991db3398373401d47400912b9d6e85e7be`  
		Last Modified: Sat, 19 Dec 2026 03:26:40 GMT  
		Size: 7.5 MB (7527653 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5d5ff4756d3d26ebeef29daa48806232d20e97e76684ee9ff5fab09044d9b74c`  
		Last Modified: Sat, 19 Dec 2026 03:26:40 GMT  
		Size: 16.0 KB (16025 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.8.1686-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:0a1c80d270ba9b3a839ca70909d5a374d21edac33ace3a1c3bd24e89950689c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **298.9 MB (298932343 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a9c8441bdab4a02e161c044c74cbbe7c03cd5e211285589d0524bfdf9008edb9`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:34:34 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:34:34 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:34:34 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:34:34 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 10:34:35 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 10:43:01 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 10:43:02 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 10:43:04 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 10:43:04 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 10:43:04 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:015363cf052d7d2c71d4cd159e5a755f814495854dc235351e14eb4aa738e7d2`  
		Last Modified: Sat, 19 Dec 2026 10:39:14 GMT  
		Size: 157.6 MB (157596455 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09b3de7716f65584109047511aa6d8c58cc829f852606c9770bc3c1b7d5c5434`  
		Last Modified: Sat, 19 Dec 2026 10:44:33 GMT  
		Size: 88.0 MB (88021347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db2cabb2637bca22649eaef9b2dfc487fff2797150d03954968daae235cc0c17`  
		Last Modified: Sat, 19 Dec 2026 10:44:31 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:250ffa7cd7eda15571b8b27d245f875ff6c02cfac6bb42fd602808cffafac155`  
		Last Modified: Sat, 19 Dec 2026 10:44:31 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:8f8d36d3cd3e9807b31ae5bc5f300ad16d873d197d3248ed4b1c84d5d783a8fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7540645 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62994d41febb80764e6b05151bfe819d88c07cce342d5471befba151a30833c5`

```dockerfile
```

-	Layers:
	-	`sha256:43c97a25e95bfbb36dcfce75f33f636da42d6b4f4d2cc03aae9e7f694ddfb890`  
		Last Modified: Sat, 19 Dec 2026 10:44:31 GMT  
		Size: 7.5 MB (7524689 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ec24eec7aef3e8ca732607456a4f7ee91131d721fda33a4b128dd0db7ceb73ef`  
		Last Modified: Sat, 19 Dec 2026 10:44:31 GMT  
		Size: 16.0 KB (15956 bytes)  
		MIME: application/vnd.in-toto+json
