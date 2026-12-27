## `clojure:temurin-27-tools-deps-1.12.8.1691-bookworm-slim`

```console
$ docker pull clojure@sha256:2c15810de93a44fa391070374be4a264233ddfe6248d1827a44adf76023d5cae
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-tools-deps-1.12.8.1691-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:5f905ddc996a4ba6552d9d0bda837163f90b0a7a428707a0be10f5c87080824a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **189.0 MB (188974859 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:29143cd85c2cd26794b883609db106e1aea8ea7de0adb2d0d93ea97ac10d92d6`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:15:12 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:15:12 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:15:12 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:15:12 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:15:12 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:15:25 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:15:25 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:15:25 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:15:25 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:15:25 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b5f750e6f329b7728ba64f99f81c2013041c0269a04e331bd19769767397bcf`  
		Last Modified: Sat, 26 Dec 2026 23:16:13 GMT  
		Size: 93.6 MB (93649646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31caf86109169ad66b44c0c5fcb17ec159491223db0fdda220cdbb5f68120c4d`  
		Last Modified: Sat, 26 Dec 2026 23:16:12 GMT  
		Size: 67.1 MB (67069890 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cecd1d674a4d30cae91a16c6e6b342cc463f215b224c50eb0f86f217862c9446`  
		Last Modified: Sat, 26 Dec 2026 23:16:09 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1ea9bae036298a4d4caae23dfdbd2015f5735ced194045bf246bf194da4510f`  
		Last Modified: Sat, 26 Dec 2026 23:16:09 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1691-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:659beba3943e2e9d58a7d6afef5d1c5b0e95cf1b31dc56736f3d48b512f37775
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5138876 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:108a7f8e28a393fda4e347bcf0ebae2dbce6c42460da128afddb6fff4d28422a`

```dockerfile
```

-	Layers:
	-	`sha256:59e916f299b0ed71d9b9c071b9b5a3dfcaeb016f16de4b6c54d3af3d82fe5d14`  
		Last Modified: Sat, 26 Dec 2026 23:16:10 GMT  
		Size: 5.1 MB (5122893 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0d0b9e46d1bb8dd91d6ee84b7db406966e864289a4d81e2829428e659fcd25fc`  
		Last Modified: Sat, 26 Dec 2026 23:16:09 GMT  
		Size: 16.0 KB (15983 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.8.1691-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:43aa62c57df71fdfc6c982f5275057d9abaf913d274ca304a8c1b3dbefdb19f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **187.9 MB (187889748 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0526ad5718a1bacfcaae1894bd35a2f6bae4e4cfc06cbb9a6f0833781e1161c`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 26 Dec 2026 23:21:57 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 26 Dec 2026 23:21:57 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 26 Dec 2026 23:21:57 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 26 Dec 2026 23:21:57 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 26 Dec 2026 23:21:57 GMT
WORKDIR /tmp
# Sat, 26 Dec 2026 23:22:11 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "82d43e2162691abf6625625a3997d79ac97921ecc8ef643e81839619b4e327bf *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 26 Dec 2026 23:22:11 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 26 Dec 2026 23:22:11 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 26 Dec 2026 23:22:11 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 26 Dec 2026 23:22:11 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41a9b792f32613ee1656adb270f1e9cb9e9e5f429e36617e551059caa013994d`  
		Last Modified: Sat, 26 Dec 2026 23:23:02 GMT  
		Size: 92.7 MB (92662995 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e234f31af4c20e9742300791471e168044af880ab3856956ff959914936534e`  
		Last Modified: Sat, 26 Dec 2026 23:23:02 GMT  
		Size: 67.1 MB (67071097 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ca821cb22b3b9db949ac21f83cd87bac27e4dcad1af1c1f47090205c77e0fcc`  
		Last Modified: Sat, 26 Dec 2026 23:22:59 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcfc5cd327916195b24791606c24f368c0ba49eb13e843438f5a5e0868ff480b`  
		Last Modified: Sat, 26 Dec 2026 23:22:59 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1691-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:b9a5e243c069698b6a017efb5bd40f490270fe8c8dde182ae2d7faf2416fcf93
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5144751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:774134f3db26055502e5211e849382f4dccf57c71457a197292bf996f5ed2281`

```dockerfile
```

-	Layers:
	-	`sha256:6d57c46a295df045ddb2bd86d11c0ed2568155395a1d9be28310390f27f4fa06`  
		Last Modified: Sat, 26 Dec 2026 23:22:59 GMT  
		Size: 5.1 MB (5128651 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:616e1c28c437b4680b1956a404b4763689183b68d50c7a78f8b1bd6b99a2bda5`  
		Last Modified: Sat, 26 Dec 2026 23:22:59 GMT  
		Size: 16.1 KB (16100 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-tools-deps-1.12.8.1691-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:364d948959c12384c22530c3a1fbc60ee0d1b4a53618e55cd2a72c5d9e6c84c7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **196.9 MB (196939141 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4c95721b6a343d0544ca8d6aa00ce077a30a265cee5e8ca6c7255e1417af445`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 10:57:58 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:57:58 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:57:58 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:57:58 GMT
ENV CLOJURE_VERSION=1.12.8.1691
# Sat, 19 Dec 2026 10:57:58 GMT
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
	-	`sha256:fbd221c38139283867b43213e565333d03e80e13ea06e98d50f7efdac0381ae6`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 32.1 MB (32087386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c27667116e54eb59260206c15082f1a86b8a551f6c4e54597a4eefb4400c1fb`  
		Last Modified: Sat, 19 Dec 2026 11:02:28 GMT  
		Size: 91.9 MB (91933340 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07d1b67344821afe122d06850e20f4f4110ffa85a6efb2d6f2adbd284f59444c`  
		Last Modified: Sun, 27 Dec 2026 00:20:40 GMT  
		Size: 72.9 MB (72916871 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2bc0c53f4015ae2eb36fc08c7d734b28d114941873e96d5ec781c971a76db602`  
		Last Modified: Sun, 27 Dec 2026 00:20:38 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8291214c5fedb24710ee24b5b0ec99474fc7d1148373b530b92dc44f2ffc312c`  
		Last Modified: Sun, 27 Dec 2026 00:20:38 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-tools-deps-1.12.8.1691-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:0e2d5f2a58dec49a0e5eb050e2f988820cd0d65273c1319947409a8519aafe78
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5125496 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6cc0fca81d82c528baa24b37cb11ecb5d373b0d442d4268972b7a7aa664ce616`

```dockerfile
```

-	Layers:
	-	`sha256:76f91c5cb1ec406249246348c66a47616c6e17f1e5660d30308bc0d815143042`  
		Last Modified: Sun, 27 Dec 2026 00:20:38 GMT  
		Size: 5.1 MB (5110418 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dea6addc657fe533c29920abe8b3130afde34233429e64122c876dd713ee2ad2`  
		Last Modified: Sun, 27 Dec 2026 00:20:37 GMT  
		Size: 15.1 KB (15078 bytes)  
		MIME: application/vnd.in-toto+json
