## `clojure:temurin-27-tools-deps-1.12.8.1691-bookworm`

```console
$ docker pull clojure@sha256:2d33c8a19251d1ebcf2c819872fa6850f667f84e945252868c0bc1b5e15e9749
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-tools-deps-1.12.8.1691-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:7298d59bd07ed15b3ddca8d9b56ca4b29a5595180d9d53010873a796714de39b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **220.7 MB (220747821 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb902394f16a9fef3b7f2ba98615d9bd500fc5a805104723aabe65fce8505e72`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:14:54 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:14:54 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:14:54 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:14:54 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:14:54 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:15:10 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:15:10 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:15:10 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:15:10 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:15:10 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c720f60d77e51ccc26ccb82a1da9fa2887ed35b432eece5e1ffbfb2575bbb5d5`  
		Last Modified: Sat, 26 Dec 2026 23:16:03 GMT  
		Size: 93.6 MB (93649682 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc15715fb8544e0083250a1b193102422a5b5dda727acf69fd5afbf5120534b5`  
		Last Modified: Sat, 26 Dec 2026 23:16:02 GMT  
		Size: 78.6 MB (78562821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4f29a8f77da51338ddab5d8cec8cbb198f836c02658f3d08673b6b9155fbe01`  
		Last Modified: Sat, 26 Dec 2026 23:15:59 GMT  
		Size: 613.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5cbc994af308467eb2fc29365949fbd32f283e846f08b03847cf4dc2b103dcd`  
		Last Modified: Sat, 26 Dec 2026 23:15:59 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1691-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:cf6b459af2cc05de7d521da1d7c16d86e123593c1c4bf0eb01075e1d3c644604
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7400714 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:686689f45966bc7fdd68f4f3463589c9f63b4ae22ed8031233c015ead9d3f765`

```dockerfile
```

-	Layers:
	-	`sha256:1112039ad56d7b7f1e7f0edee7c495c6a544a8b4dfa723ffaf51eee0b1a07b68`  
		Last Modified: Sat, 26 Dec 2026 23:16:00 GMT  
		Size: 7.4 MB (7384105 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0abce5694a0be225dae687197d8597f34f3a78f54b6ee4194ccb8ee4ca0ccd46`  
		Last Modified: Sat, 26 Dec 2026 23:15:59 GMT  
		Size: 16.6 KB (16609 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.8.1691-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:4787a1c99bb1a1980d68a0d5dc77aa4b5f5d23b79df876f0b732a0cb0b9d1dba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.7 MB (219655585 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:96680f91419e155813bae597427d5c046a5f13a6bc6d56c2d7a0e4a6a6c8c4d1`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:21:54 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:21:54 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:21:54 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:21:54 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:21:54 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:22:09 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:22:09 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:22:09 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:22:09 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:22:09 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf23ef93e47e40a0bc12fb97cb9fc4e449ba2c27be7a780b4a092b4fe35144c7`  
		Last Modified: Sat, 26 Dec 2026 23:23:01 GMT  
		Size: 92.7 MB (92662995 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7abbfc2e11715bb7cbaf218176e53e1a7aa6a7e87cbdbdef13247a902db78f5`  
		Last Modified: Sat, 26 Dec 2026 23:23:00 GMT  
		Size: 78.6 MB (78559713 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44f235dbd6d9ee15653fa72f5938d936f8b1bc8b44376c6ea9fc3769ed089f75`  
		Last Modified: Sat, 26 Dec 2026 23:22:57 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2d05124ee11dabc29ccc2b9cf517f817bdd3953fd7a2eff8bcef59a2620bd3a`  
		Last Modified: Sat, 26 Dec 2026 23:22:57 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1691-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:1d91c28e4122654d25ded5c53c339ce3f3e3252dc3c9baffe6d3a94d4c946252
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7406640 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a429d625af18229093604d5cbf67c5556414f82ffee2732556485700bfb39435`

```dockerfile
```

-	Layers:
	-	`sha256:fbe24ec15b14b74a7d8677d047c55f0eb013bfe838579c66cb775b49ef4f0500`  
		Last Modified: Sat, 26 Dec 2026 23:22:58 GMT  
		Size: 7.4 MB (7389889 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:260dc3255addcf1286bbae74e197ca8187ae10e6cd6485bff0a62778cb282f30`  
		Last Modified: Sat, 26 Dec 2026 23:22:57 GMT  
		Size: 16.8 KB (16751 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.8.1691-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:aec65d095142003483b137f16f39a9d785bb8847271bbc53ed3f49793f91998a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.7 MB (228703880 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6ef4afc9b90163b95569bf08189613b070ab28840a22e965eb440ebb5a22259a`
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
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 19 Dec 2026 10:57:55 GMT
WORKDIR /tmp
# Sun, 27 Dec 2026 00:19:10 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sun, 27 Dec 2026 00:19:11 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sun, 27 Dec 2026 00:19:11 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sun, 27 Dec 2026 00:19:11 GMT
ENTRYPOINT ["entrypoint"]
# Sun, 27 Dec 2026 00:19:11 GMT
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
	-	`sha256:71e74a17f187f81f72ecb82f7175f060bfd1f60b97833c53fcb5ac5a75b4f035`  
		Last Modified: Sun, 27 Dec 2026 00:20:42 GMT  
		Size: 84.4 MB (84402222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84ad3ff08b0eebfb78bd42ea0bf43f7dc151f4d6be7ba97cb9ac630f90b06abe`  
		Last Modified: Sun, 27 Dec 2026 00:20:40 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32060c4a418a6f36e643dd145e824eda86748214b613f09b8b02c74909fc6b7f`  
		Last Modified: Sun, 27 Dec 2026 00:20:40 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1691-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:25103a8b3a9baad4a5bed701a06e62cd05b4bd222b76b16c7ebce64263d9143f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7387412 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e7acb522a32ee057ea4882d9103603796cccdc94098f9a97b03d429239234aef`

```dockerfile
```

-	Layers:
	-	`sha256:39053eb7f57b19b291d768403463e96c254e2de51c1e51d46e2dfda4f26d5fcb`  
		Last Modified: Sun, 27 Dec 2026 00:20:40 GMT  
		Size: 7.4 MB (7371696 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d01caa6705f67cb6d85a1e8c3c431c716fbd4af7d9e064b79e723be514040eaf`  
		Last Modified: Sun, 27 Dec 2026 00:20:40 GMT  
		Size: 15.7 KB (15716 bytes)  
		MIME: application/vnd.in-toto+json
