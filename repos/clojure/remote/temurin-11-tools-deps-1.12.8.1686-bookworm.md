## `clojure:temurin-11-tools-deps-1.12.8.1686-bookworm`

```console
$ docker pull clojure@sha256:2a191d5fd0040f5c6f4e14f68b473e98737675168758dcd7d653171ddff85aba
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
$ docker pull clojure@sha256:9fa4da6e516cf47a25b01fe4fa6492a7e4f53a09c80ca1c5e8ce4e1834991003
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **272.5 MB (272477335 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:660aa8e0a5006c85fe8486a5eba1e7497e75f575af6abcb84c85e82dff0139b6`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 07 Dec 2026 21:28:55 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:28:55 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:28:55 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:28:55 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:28:55 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:29:11 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:29:11 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:29:11 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3f323bfc20ecfce76ca290d85612b7dd44def9e898708c6410f04de6753c39d`  
		Last Modified: Mon, 07 Dec 2026 21:29:34 GMT  
		Size: 145.9 MB (145945795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf90c63082c1f9355b9006b8c510abb05611d64568fb1da082276ba823bae4c0`  
		Last Modified: Mon, 07 Dec 2026 21:29:33 GMT  
		Size: 78.0 MB (78004518 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91630a7224460ef2500963726f394ffd8a80b5826876b1c4888665259b0dc817`  
		Last Modified: Mon, 07 Dec 2026 21:29:30 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:95212db8bbc29ddbf8d125587f137a2c144d3e41e2dcb82601cb93d1effb50f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7412540 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6a628aa57a1a57465ff4fb9d7a4207cee61935075dc671a55f124ade16e9673`

```dockerfile
```

-	Layers:
	-	`sha256:66f2f995de271db44cc9761d975ed842c7506b2d82995de17413a7afa78150f6`  
		Last Modified: Mon, 07 Dec 2026 21:29:30 GMT  
		Size: 7.4 MB (7398177 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:33a525d0fa60aadab10b24f7890ccb35d665e981f81f88464bd764c8a4e8380f`  
		Last Modified: Mon, 07 Dec 2026 21:29:30 GMT  
		Size: 14.4 KB (14363 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.8.1686-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:f109a3aa7eecae1e3a4a52aa581b3d5787151c1f1308f613d6f6b7bf2b0207e4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **269.1 MB (269061738 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2ab1b6c3258f4297807661de4866e666a0dbb8db459b530e951011230295db65`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 07 Dec 2026 21:28:37 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:28:37 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:28:37 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:28:37 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:28:37 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:28:51 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:28:51 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:28:51 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82e9c505945174e52eb0d6173caa9c13c7d5db5b3222809142a9d66eb9df2f26`  
		Last Modified: Mon, 07 Dec 2026 21:29:14 GMT  
		Size: 142.7 MB (142664229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de30e7bfdcbb03eaa72994274a3eb6c58b3330f2a577d06ab66386fdce8e50f8`  
		Last Modified: Mon, 07 Dec 2026 21:29:12 GMT  
		Size: 78.0 MB (77984604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1371270eb6b1e4ecb3b0916b216e29a8c92a9955c641ae5619ee8f93121e4f64`  
		Last Modified: Mon, 07 Dec 2026 21:29:10 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1686-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:601e24fc4f5958b44951a25ee88558c527b339d8b1a61af6bd342c09589a86bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7419039 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:521bf8fb26972936f632e1d4500bf246c781c26c0613b9e44a12ef0d2f648eb9`

```dockerfile
```

-	Layers:
	-	`sha256:b1c5dd235a23e966eb7fe01a245eb53deed6f9112e6c3e3276c42878c4251fdd`  
		Last Modified: Mon, 07 Dec 2026 21:29:10 GMT  
		Size: 7.4 MB (7404558 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cbd0a06b0c4cf9d27cf6d1690919be2aa44f37eb29dd5d8ba0d42175d624c84b`  
		Last Modified: Mon, 07 Dec 2026 21:29:10 GMT  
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
