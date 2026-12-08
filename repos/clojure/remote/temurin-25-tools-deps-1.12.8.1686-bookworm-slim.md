## `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm-slim`

```console
$ docker pull clojure@sha256:e6726c9b216a0ec9694764901a090e2c6a995485d8e84f2687023a7d8404e39d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:272d36fcfc0af5ec069dc17ba960613ca1544eccdb1a7aff4934c1601dff33e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **187.4 MB (187373961 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1124dd45acdb62e4d528e73fec4a0652a5517303d928a2b46a95f4fc0a05f05b`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 07 Dec 2026 21:30:41 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:30:41 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:30:41 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:30:41 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:30:41 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:30:53 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:30:53 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:30:53 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:30:53 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:30:53 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac23516441c3707fa361aa8bb01503b1f8e71c30798c7343e034bd2e326f0676`  
		Last Modified: Mon, 07 Dec 2026 21:31:16 GMT  
		Size: 92.6 MB (92613953 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48c7b19641838d68bebeaac8332f63fc3c422948af0a0900fdaee6d3eb4b3661`  
		Last Modified: Mon, 07 Dec 2026 21:31:15 GMT  
		Size: 66.5 MB (66510505 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f07cdab535ebd8b550c94ec1082aeaae6a431b02421fca79816596cdfda2cc1c`  
		Last Modified: Mon, 07 Dec 2026 21:31:09 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2dd4cc4005bab5857123335a4a74fc72b4a3869e1b136cfc5d27d6d3350b2f1`  
		Last Modified: Mon, 07 Dec 2026 21:31:09 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:179fcac782ebb19c308c95d535a33e060a7cee1de3eb6a31bb872c4c6963347d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5102903 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfb3fade89818619b94eb80486673d43cc119f5d656d9b8a3cf0f32359dc0e53`

```dockerfile
```

-	Layers:
	-	`sha256:f18ec9e625f1d6cbd31f9021143f66ec657dc5ca3cc0cb379a6db5a707392f1b`  
		Last Modified: Mon, 07 Dec 2026 21:31:09 GMT  
		Size: 5.1 MB (5086225 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e71a63e40403e0c296c566690a7229343f5292405ee242a2e94611fa26304464`  
		Last Modified: Mon, 07 Dec 2026 21:31:09 GMT  
		Size: 16.7 KB (16678 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:6c56aa2ba1c35146a74eed0bc1e007e4f5dd2c0cbb68cabbfb526173e0532a9f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **186.2 MB (186195636 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62059d80d12ccc6a38550f5abfd9c3c16e200e0175307b8bdd75dd5f2f0b27c1`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 07 Dec 2026 21:30:36 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:30:36 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:30:36 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:30:36 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:30:36 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:30:50 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:30:50 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:30:50 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:30:50 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:30:50 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0bf3f3981f7d218465ca1e2e645f6685d8ba61ba59c970366057886170d9731`  
		Last Modified: Mon, 07 Dec 2026 21:31:11 GMT  
		Size: 91.6 MB (91553896 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4401924fd53353ef6d31882130de3890c192cdbe7cbe6ca2f250a05572829bcf`  
		Last Modified: Mon, 07 Dec 2026 21:31:11 GMT  
		Size: 66.5 MB (66495895 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:885a6c69fa216661ba4ee371459643ea671ee384694cdf9d217aa17d8e5469a5`  
		Last Modified: Mon, 07 Dec 2026 21:31:07 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb7f6e3c9ed1fae4bb359fa551f5a9a2dd93a5e98788ec38647246eec23f23ed`  
		Last Modified: Mon, 07 Dec 2026 21:31:08 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:d21292a0dedbde9a9a2302c44cb23a41854360eb25ea1c11cca3527f63f96e28
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5108828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5c2719563a5af1765851ce4ba1a35d79c4f490e007335e6fd8eea12e833f015`

```dockerfile
```

-	Layers:
	-	`sha256:c64d54178d182027b721ccfe1cc26c86fbf1463bb484f9c9168487304317d5ea`  
		Last Modified: Mon, 07 Dec 2026 21:31:08 GMT  
		Size: 5.1 MB (5092007 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6aa4535709a727b35fee6aec9c268834c35d634719b438d321904fbb999f9ec9`  
		Last Modified: Mon, 07 Dec 2026 21:31:07 GMT  
		Size: 16.8 KB (16821 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:2e58e89906c42c5713fb670fdebf151d0716b1265c209e76b72108501efe273e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.5 MB (194549272 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78d2570337c5bbc8b3aa045077ae19765c199d548d067638683345b88f8371fa`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 08:22:21 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 08:22:21 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 08:22:21 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:22:21 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Wed, 02 Dec 2026 08:22:22 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:47:06 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:47:07 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:47:08 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 07 Dec 2026 21:47:08 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 07 Dec 2026 21:47:08 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:780246dd615b71be4a07075ee9dc64ffb6beb7f62e77135a2254adc63eac4740`  
		Last Modified: Wed, 02 Dec 2026 08:25:37 GMT  
		Size: 90.1 MB (90119605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:221689a9c26b96fc54da53339b60683fc0bfdf2f392abb0f090391285f4f2fda`  
		Last Modified: Mon, 07 Dec 2026 21:47:48 GMT  
		Size: 72.3 MB (72334622 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ceabe9683b626f0a07df43561ef181f0790e7d798122afe59c9bcd6723835e8`  
		Last Modified: Mon, 07 Dec 2026 21:47:45 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4aa07d5b6903d1f92d07e71bea86b766cc6065978915281a8adf06b3be49254a`  
		Last Modified: Mon, 07 Dec 2026 21:47:45 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-tools-deps-1.12.8.1686-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:16f6ad1735a587e820b053d509e58b9c7e69057ab496b754dea06b2ce046279f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5089585 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2a1fd5aede08b04f483079442c76acd252bc055823fe2706033ed0b5b8733647`

```dockerfile
```

-	Layers:
	-	`sha256:cdd0e2dd560c09156a224b866e7bdff4272242f4751826d5167301bad861aa06`  
		Last Modified: Mon, 07 Dec 2026 21:47:46 GMT  
		Size: 5.1 MB (5072846 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eace11d2588eb6ee8c3cefb9d0556b1dde7baa10b452a79cb41c7af1b27ee56e`  
		Last Modified: Mon, 07 Dec 2026 21:47:45 GMT  
		Size: 16.7 KB (16739 bytes)  
		MIME: application/vnd.in-toto+json
