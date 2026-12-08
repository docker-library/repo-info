## `clojure:temurin-11-tools-deps-1.12.8.1686-trixie`

```console
$ docker pull clojure@sha256:4b42106f151b98ab0bd8e50dc94991227818453396935b50042dec08145ec095
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-tools-deps-1.12.8.1686-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:9f861133a9358eae982c79208014018ce5c821ad5dcee481c43057a235f25180
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **281.5 MB (281506217 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8b9ef33d06d69abbea572e7b2872fd22721f042276b9a71035d5cac9933e8cd5`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 07 Dec 2026 21:29:14 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:29:14 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:29:14 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:29:14 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:29:14 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:29:29 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:29:29 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:29:29 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5577cf46abf3ea066d5947508326af41f48d9ab75872203cc9d54b760329d51c`  
		Last Modified: Mon, 07 Dec 2026 21:29:51 GMT  
		Size: 145.9 MB (145945789 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d7f74cbdc3321495a3245f4615c93c11975f48fc92a125b9be6c1abaceaf28d`  
		Last Modified: Mon, 07 Dec 2026 21:29:50 GMT  
		Size: 86.2 MB (86150496 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee1bf1d079bede1ffe61330afa536b1de159bbb7e6b0f10a8c6d170c2d827630`  
		Last Modified: Mon, 07 Dec 2026 21:29:47 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:276b04ddc5f71905fb6ce7fafbd1cb3682a37fe158df80b5bbd93cfd2db12189
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7509876 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32ca5ce86f6e958ee1821b1d81f218f91864a6c8d0331477035520956eaebce7`

```dockerfile
```

-	Layers:
	-	`sha256:9f7b68887e8bc1bdc2e1e01870d5bbb36f062528d920740006f22cdd720189d9`  
		Last Modified: Mon, 07 Dec 2026 21:29:47 GMT  
		Size: 7.5 MB (7495537 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:be25eb1099a1da76c75b78abd6403756f28819c49eb0661617c3fb5e306bc4d8`  
		Last Modified: Mon, 07 Dec 2026 21:29:47 GMT  
		Size: 14.3 KB (14339 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.8.1686-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:a1422fe6aad2b0f40ad410aec3491166d27cca1d38cb454829c17ce27e3360ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **278.8 MB (278761820 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c5843f64a100cd4b01cebdecaf1be3691b613dd58e150f68053970deeae230ed`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 07 Dec 2026 21:29:17 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 07 Dec 2026 21:29:17 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 07 Dec 2026 21:29:17 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 21:29:17 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:29:17 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:29:34 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:29:34 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:29:34 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9949b70224317527e930331979998ce608fc782febf7f300809fab8fcca4f121`  
		Last Modified: Mon, 07 Dec 2026 21:29:58 GMT  
		Size: 142.7 MB (142664285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7ec611e6e812469f411d33961334538280f0fd74325dc8832c4613f08b2b339`  
		Last Modified: Mon, 07 Dec 2026 21:29:57 GMT  
		Size: 86.3 MB (86326806 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ddcd8e4015cd2b424df35d940a6be34b7afbb2dcbda02dae2f0828a0cb130d4`  
		Last Modified: Mon, 07 Dec 2026 21:29:53 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:53da5b95bc75b0bf482f4eed5f110ac3e32ebdd07a3b219459d7fe9593c8cef7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7517003 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c2bd74ed5711ec2c7602efe9b8411a072a425a20541217da6cccfcb85a59c1e`

```dockerfile
```

-	Layers:
	-	`sha256:a8e63e678190f3b7fcdeddc5a83fc629e318b145a30535b926049345c7ad41f0`  
		Last Modified: Mon, 07 Dec 2026 21:29:54 GMT  
		Size: 7.5 MB (7502548 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9098ad495b08db603e97d3846c30358b0803d8bcd9368a3dc3cea96eceb4c900`  
		Last Modified: Mon, 07 Dec 2026 21:29:53 GMT  
		Size: 14.5 KB (14455 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-tools-deps-1.12.8.1686-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:3f5ff699c2ed513f190dadc1c1033e5c106247045aa1d7e0924c6d6b7abb1421
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **277.4 MB (277356138 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eec3b1b42428119d7c2b2c3d8215fc95586388544931c8df30d1045cdc9c8817`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Wed, 02 Dec 2026 07:57:18 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 07:57:18 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 07:57:18 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 07:57:18 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Wed, 02 Dec 2026 07:57:18 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:36:03 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 07 Dec 2026 21:36:03 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:36:03 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a82844c8b61c7b59de1c2c65cff7e9b55eb3a4784b0719d75c60fed14ba55260`  
		Last Modified: Wed, 02 Dec 2026 08:00:40 GMT  
		Size: 132.3 MB (132316738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:904fe16dc47f8c0c1494def69860e9a03f7df63328940516170de7283c4cc290`  
		Last Modified: Mon, 07 Dec 2026 21:36:46 GMT  
		Size: 91.8 MB (91808912 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc0451a381ff4fad7458efcfae4cb05b221fe1bd2ba961a5c479effed32e0ecc`  
		Last Modified: Mon, 07 Dec 2026 21:36:44 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-tools-deps-1.12.8.1686-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:ae046d5e25bbd9e83af6b140fafb466363a15c552f87803f2c7f54f4740c7965
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7512478 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8751a143ca6f2f9707a0bc68f0c91d2bf1d2d1e808c0345b0a8fbd376ca0ebf9`

```dockerfile
```

-	Layers:
	-	`sha256:a45e23157df6513824ec77f813ecae48aacf0c745ad6f96a9edb08585f32b389`  
		Last Modified: Mon, 07 Dec 2026 21:36:44 GMT  
		Size: 7.5 MB (7498091 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8539ba6d4fa5d77fac853826711aa694b6b7aaa5d76bc11af4c308596c51741b`  
		Last Modified: Mon, 07 Dec 2026 21:36:43 GMT  
		Size: 14.4 KB (14387 bytes)  
		MIME: application/vnd.in-toto+json
