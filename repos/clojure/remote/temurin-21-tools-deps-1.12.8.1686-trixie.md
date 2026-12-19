## `clojure:temurin-21-tools-deps-1.12.8.1686-trixie`

```console
$ docker pull clojure@sha256:2e097a683e9073b57ad3bb7f73e6e6407eb1e0dda0144e4aa3be992afb6bab43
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
$ docker pull clojure@sha256:e0e388fd2988ae7ff83cd568dc0de10692722b03be62ccedea56a12124a88bd3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **302.6 MB (302636660 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:445cdfabb52c926db8618754be7b65ddd96c1beb0f9d22a93ab55844d89a60b9`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 22:56:24 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 22:56:24 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 22:56:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 22:56:24 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 30 Nov 2026 22:56:24 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:45:15 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:45:16 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:45:16 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:45:16 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:45:16 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7c30c8a12e652b50d08af9eadbbea1f1ecd112ba256a36170c94241906fa6e1`  
		Last Modified: Mon, 30 Nov 2026 23:01:26 GMT  
		Size: 157.6 MB (157596457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2680632d961bf33cd43432d40a17fd7fdf02ec7735fda42eb5ca7a786ce7474`  
		Last Modified: Mon, 07 Dec 2026 21:46:01 GMT  
		Size: 91.8 MB (91808815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48eb96fdb39a7c065b801a7d2bacb5b2eb65124ccfc29061952b37f80655e7e9`  
		Last Modified: Mon, 07 Dec 2026 21:45:58 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f6fa54fe9239bb7451e2a38b97e2e576e5e357f4b0ba0d561adc0579e52a600`  
		Last Modified: Mon, 07 Dec 2026 21:45:58 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:556530da1b77f80b2259d61df68d3e90d6660b89b502eb5d8bb4eb320a5e9766
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7496998 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bcb5295f06dbe8770f01ef10fcb21dca43742dadf342c3a57d1d64de5d9d1656`

```dockerfile
```

-	Layers:
	-	`sha256:17b3c9578e1e028b8389841f5aef38c68564165e8b7642b2cbcc6299cab1ae86`  
		Last Modified: Mon, 07 Dec 2026 21:45:58 GMT  
		Size: 7.5 MB (7481042 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6d3da0beedeb26de83a0522c087b6766b2290fe7f3004c9860428f3cdee6c9c4`  
		Last Modified: Mon, 07 Dec 2026 21:45:58 GMT  
		Size: 16.0 KB (15956 bytes)  
		MIME: application/vnd.in-toto+json
