## `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm`

```console
$ docker pull clojure@sha256:3b56d69eeb548ec0ebeaff77d9d77780c354c036fc3c1dd7404054e9073b242e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:8e076e6a060df4e427fcdcdf6f1b0d90138bf34a28cd00a0573a5a2d5d20397b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **285.0 MB (284980282 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3dfbf98dbabbcb18c6a79414d640b59f8767b1a386029c2bb4fedd9167357878`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:16:25 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:16:25 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:16:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:16:25 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:16:25 GMT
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
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6038f8aaa67cbbcce972bb1158257165672caf1a1dc4b02023d97b9874c9ebf6`  
		Last Modified: Sat, 19 Dec 2026 03:17:31 GMT  
		Size: 158.4 MB (158440936 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d35796a24d0ccac29ad69222ac5201015c43a157e75ba4993ef5062ec23cc1e4`  
		Last Modified: Sat, 19 Dec 2026 03:17:30 GMT  
		Size: 78.0 MB (78004028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad176211010292e215bd981ced2b3a535edbd724dbd1b415b16dc868e3478aff`  
		Last Modified: Sat, 19 Dec 2026 03:17:26 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45616a34fd212a040fa7e94a1642be4a5656710166983d8d04bb430785aa3452`  
		Last Modified: Sat, 19 Dec 2026 03:17:26 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:d6a319a8d6d2cd68d1629b4961f1b3450aafdbb1f04b84a79c965525dfb54ad8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7440774 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:02860da7988f517963b1472a81c8345754eb1da2327d9f09bbeb8100159713e6`

```dockerfile
```

-	Layers:
	-	`sha256:fec7407e3d734b377ebd829542b3f8ae39e950fcedae472cad814a051d16742c`  
		Last Modified: Sat, 19 Dec 2026 03:17:27 GMT  
		Size: 7.4 MB (7424158 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e8b916117f93289306e0b3971327dd2904cc3bbc1d407e472fd1ae0c3b3a781f`  
		Last Modified: Sat, 19 Dec 2026 03:17:26 GMT  
		Size: 16.6 KB (16616 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:d60d054bcd2ab8319b294d7063901e4ec687b76e8eff8f8ea9774561570f2665
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.1 MB (283138598 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3a7eede4e4e9f6d1a9c07a01bf82abcc0dbe0212cc015d947b0c4f18a89bf0f`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:24:55 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:24:55 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:24:55 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:24:55 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:24:55 GMT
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
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c84b755e51594401465755a41ec70d61e3240d9f47b54856ef77f1d726b991a8`  
		Last Modified: Sat, 19 Dec 2026 03:26:11 GMT  
		Size: 156.7 MB (156720625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07a269ef71f330b832a8e95e19e461e9e560031f49e592f0e7830ee80606d2ee`  
		Last Modified: Sat, 19 Dec 2026 03:26:09 GMT  
		Size: 78.0 MB (77985095 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9b93239332095d32cc4150cd87a088016a1e96c323e1dd04e912d24c88ab623`  
		Last Modified: Sat, 19 Dec 2026 03:26:06 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cbb71ec73bac4e4a2d394f36799d31a85ba0bdb8028ca21f6a3383545c45e78`  
		Last Modified: Sat, 19 Dec 2026 03:26:06 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:a5074e0b93ccde049774c135cbd4d0662ed6c074c57879fdb160ebb14fce181d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7446703 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:94edb8736e71744c53a6145a7b41275550283f98251518d8ba1e99fbe1fb3fdb`

```dockerfile
```

-	Layers:
	-	`sha256:47c5058a3011225d9c149c2e26094313cc690c81657f75d27e32970dbb52686f`  
		Last Modified: Sat, 19 Dec 2026 03:26:06 GMT  
		Size: 7.4 MB (7429945 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7270c0ad82dd3258357d1d1da32507abb7684db5311eb1c9a28f1e34a0b397ef`  
		Last Modified: Sat, 19 Dec 2026 03:26:06 GMT  
		Size: 16.8 KB (16758 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:e46e9b98bde4705bf34cd2cb90901bccc4ecde62b2f6a38b52d548db384b0757
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **293.8 MB (293787472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c63b426585e1572ae09f2fb9605fa4788f484e6cc9925bb14975e39978db7a6b`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 10:30:45 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:30:45 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:30:45 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:30:45 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 10:30:45 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 10:40:13 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 10:40:14 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 10:40:15 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 10:40:15 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 10:40:15 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:3ca6c6372adfd8daad98d5b6cc189a99f9807303b30f3e05015b6e191c16b9ad`  
		Last Modified: Sat, 19 Dec 2026 01:15:23 GMT  
		Size: 52.4 MB (52366796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f5a718a1d08a4508d66b4fac3caf2f6cebb5d47609b19b52d5075f752ba4543`  
		Last Modified: Sat, 19 Dec 2026 10:34:21 GMT  
		Size: 157.6 MB (157596444 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d4cfd6f79e0d1cf011a16b472f9b3c2d2dfbfe53a83beffa3a090d399da0fae`  
		Last Modified: Sat, 19 Dec 2026 10:41:57 GMT  
		Size: 83.8 MB (83822691 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd1f4df75fe11544a81ad7c924ac2976af4227334271a20a3469b1301dc46555`  
		Last Modified: Sat, 19 Dec 2026 10:41:55 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6df7c94b59c6f99139b2bc2b831aaae9efd3b4431235f018a32d5d8f66bbc87f`  
		Last Modified: Sat, 19 Dec 2026 10:41:55 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:198eeaf0bcb6ac17d6f022b04bad94c180c212f49ff30cd7de2506487d4a1a06
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7445102 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d194889a583450ccc88439624e788417a8f9ac84385f77e0e18f8a132a4a357`

```dockerfile
```

-	Layers:
	-	`sha256:412e7d719daa393cac94973305d1893bb1b64f2daa3b6ecb08c45b9dc7744f4e`  
		Last Modified: Sat, 19 Dec 2026 10:41:55 GMT  
		Size: 7.4 MB (7428428 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:93ecee2b28d9f489246d9e54eb48d7595b56dd89e3be7e3c101065366815c0f5`  
		Last Modified: Sat, 19 Dec 2026 10:41:55 GMT  
		Size: 16.7 KB (16674 bytes)  
		MIME: application/vnd.in-toto+json
