## `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm`

```console
$ docker pull clojure@sha256:ed3c162461b80ed60714e06ec0ea7a0a386c14ca385486b167e9e01754651a98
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
$ docker pull clojure@sha256:561ff7f2a26ff722f0f96b8d768558aeef927419141be97c39ddbdf9990d0943
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **293.8 MB (293789288 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:47803be8582e4fc3d2705384a9ccf2a282b24c068dfe8c70e86dc677e73fc158`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 22:43:22 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 22:43:22 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 22:43:22 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 22:43:22 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 30 Nov 2026 22:43:22 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:42:15 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:42:16 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:42:16 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:42:16 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:42:16 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2dfb866d755750e4603d96918584f5fcac84a3930f242c018d7a12c390f9866`  
		Last Modified: Mon, 30 Nov 2026 22:46:47 GMT  
		Size: 157.6 MB (157596499 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2c77ee67846c91949e5b295620527d22ba8832bc99fd7cb506d95556ccff343`  
		Last Modified: Mon, 07 Dec 2026 21:42:58 GMT  
		Size: 83.8 MB (83822750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b1f79ea34f21890630043fcaed518bd7819e0b9a4129f17401868dc0227457d`  
		Last Modified: Mon, 07 Dec 2026 21:42:56 GMT  
		Size: 609.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8e8737e38269354247b168dc5ab9c23e8fc413b1be87208cbf81cd682865a0b`  
		Last Modified: Mon, 07 Dec 2026 21:42:55 GMT  
		Size: 894.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:f40ffa3abbb6943dfd4d4f02c27e16860719039e2a827a9f429e8e89e7fbffa6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7401851 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe3b5beafa3664926f2fdd60ac0ef56369316a1ec0e516def7be57e6e0b92f53`

```dockerfile
```

-	Layers:
	-	`sha256:4db2ea0ae4373b854b84f11ecd9ab0712790ff5ee84bc666e4f2b9f77b0c696c`  
		Last Modified: Mon, 07 Dec 2026 21:42:56 GMT  
		Size: 7.4 MB (7385175 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5b08b98f448a157a122cadeccfd606c76fa54b0a732edf7288199f18af1bb2d1`  
		Last Modified: Mon, 07 Dec 2026 21:42:55 GMT  
		Size: 16.7 KB (16676 bytes)  
		MIME: application/vnd.in-toto+json
