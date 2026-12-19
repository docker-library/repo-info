## `clojure:temurin-11-tools-deps-1.12.8.1686-bookworm`

```console
$ docker pull clojure@sha256:dc51844a2f71348f6bf9cb84f753e34041be414bab1da87cd260005eb4479590
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-tools-deps-1.12.8.1686-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:c36bd4b8f3d62ecb4ee61dd25184277b28473cd24b8f532b54bb64b3240cf3d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **272.5 MB (272484184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b47decd281507d23e65ad953e3f048056a74b944dafb8e9ae312f3931c1a849e`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:12:36 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:12:36 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:12:36 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:12:36 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:12:36 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:12:50 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:12:50 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:12:50 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f555adb58f4c4bb25b3f13d229be0fff39a5da0f4abf7cef6b34948ddab9bcf6`  
		Last Modified: Sat, 19 Dec 2026 03:13:42 GMT  
		Size: 145.9 MB (145945779 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58a7e6d9df882576b5ab4c0cec9aca81fb183d225bc9411f36ac59ee986dd31c`  
		Last Modified: Sat, 19 Dec 2026 03:13:40 GMT  
		Size: 78.0 MB (78003985 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:154cfa45fd4d57d2276f47c82a58a4516c0cce45ab881c4982035b80d609a52b`  
		Last Modified: Sat, 19 Dec 2026 03:13:37 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:1be31313ca52ed2f34e05fe5be8d33e095cbfe67a58dce536ae590f4c9d6b8e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7455501 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6dd21641750f07d0acadb7ab4d268396318527e4907858aaf03d835c5fd8bfb`

```dockerfile
```

-	Layers:
	-	`sha256:0da3f03b6e399195970eb3ae3eea9e766f9199a1f0fd431650bf5a603b661c83`  
		Last Modified: Sat, 19 Dec 2026 03:13:38 GMT  
		Size: 7.4 MB (7441138 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:041d611a164b212fed61b5ce7f7c81926a2f96e2584bfc91ee2c869bab6cbb5c`  
		Last Modified: Sat, 19 Dec 2026 03:13:38 GMT  
		Size: 14.4 KB (14363 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.8.1686-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:3ad3bd513b5a711dff9b4bb3e009307ec3b5531a08dc8a8c85edee71f91f4e8c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **269.1 MB (269080706 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35395bee22b24dd4a3ddb80959b2d53d397119b402d13f0124c06197a67ef811`
-	Default Command: `["clj"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:21:11 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:21:11 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:21:11 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:21:11 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:21:11 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:21:27 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:21:27 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:21:27 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7137551f0be8f4d960c48ae4e722d53d7f7a4d63c3ea104630d51953ebd1ad6c`  
		Last Modified: Sat, 19 Dec 2026 03:23:35 GMT  
		Size: 142.7 MB (142664205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7d40e1a289f13cfbe7086efacdcee49b95dd7e4ca79e73dffb405b0e12b6d24`  
		Last Modified: Sat, 19 Dec 2026 03:23:34 GMT  
		Size: 78.0 MB (77984522 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d6c8f36bf97c4f83c37609e5f7f8ed99df3a4c0fa397d43c0c51b762915dce8`  
		Last Modified: Sat, 19 Dec 2026 03:23:32 GMT  
		Size: 610.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:6617112daacf5170b19880db3cd35263f1d00a8f7eb791ce9ed3014a16b24387
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7462000 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4177a48133a1444d384fca1e3d821f398ceff6648049e4d9bda79a629094281c`

```dockerfile
```

-	Layers:
	-	`sha256:0f77d28208a7f95b48e432e1877c409dd564edad4846c94aed0a18cdb183f8a7`  
		Last Modified: Sat, 19 Dec 2026 03:23:32 GMT  
		Size: 7.4 MB (7447519 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fd8d54d9525d48b91397155499a26baebf2c95c649c893c42e0c5a98100029a4`  
		Last Modified: Sat, 19 Dec 2026 03:23:31 GMT  
		Size: 14.5 KB (14481 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.8.1686-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:e9428adb1e061de4f145f172f461e89d041714a693cf19b6f354dae2da222b58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **268.5 MB (268509864 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a785438aeb4f446db73dbfc9bc7b7e4a3b2a841dda9f4d2bdae97002118f1e70`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 07:53:30 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 07:53:30 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 07:53:30 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 07:53:30 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Wed, 02 Dec 2026 07:53:30 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:32:59 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:32:59 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:32:59 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a2f3a8045e4539a19bb1fd29b190ebdc41ff23674a7ac0d6a1b0bc4fa786f53`  
		Last Modified: Wed, 02 Dec 2026 07:56:45 GMT  
		Size: 132.3 MB (132316701 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff7a540db12e0a3bff9fa2c4eaa81e5636567d507e8fab4ed62315c7a59329dd`  
		Last Modified: Mon, 07 Dec 2026 21:33:40 GMT  
		Size: 83.8 MB (83824015 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86fd7a6a52b0e10a8d0a8d12b62994c8c746195ef64c1540b6c4e689c2b7920f`  
		Last Modified: Mon, 07 Dec 2026 21:33:38 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:1f3f14e41340d82881196dc5e67a083f7abf3f0d8cd3f4e7be00ab900cad2725
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7415938 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d420145a134162a6a86708c770a7a6bb0ce4bc2d701c33c8a0a53310a6dfaff7`

```dockerfile
```

-	Layers:
	-	`sha256:45ae24fd9b1752520a221ba6c56d49dfe108a623ae09edd4d2e22198a626b426`  
		Last Modified: Mon, 07 Dec 2026 21:33:39 GMT  
		Size: 7.4 MB (7401528 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:84858ece223812eafbea33baabf218720d8b468839835c377ea2e2d42b0c0697`  
		Last Modified: Mon, 07 Dec 2026 21:33:38 GMT  
		Size: 14.4 KB (14410 bytes)  
		MIME: application/vnd.in-toto+json
