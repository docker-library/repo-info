## `golang:tip-20261225-alpine`

```console
$ docker pull golang@sha256:e5dd13f30c772fdb2c289576fe1ab068d4bdcef79159b741d50d0eec742f7e80
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `golang:tip-20261225-alpine` - linux; amd64

```console
$ docker pull golang@sha256:ef02040bce1e1dde0bdf52f42fef80c0d1d663fcd002612204a592bd1e83ce34
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.0 MB (114976698 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9441d76e6c0e652b39a29fb5a5d553bdc48083af895adf41dda6efa036a4280f`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 19:25:01 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 28 Dec 2026 19:26:28 GMT
ENV GOTOOLCHAIN=local
# Mon, 28 Dec 2026 19:26:28 GMT
ENV GOPATH=/go
# Mon, 28 Dec 2026 19:26:28 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:26:28 GMT
COPY /target/ / # buildkit
# Mon, 28 Dec 2026 19:26:31 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 28 Dec 2026 19:26:31 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbbb7b2152606723982ad135f5e69bd58ed7a807ce3f24046515db248fd3ee3f`  
		Last Modified: Mon, 28 Dec 2026 19:26:48 GMT  
		Size: 244.5 KB (244470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f40e1c853e8df6641e7d8be4bd6ce5758df8650e752eb2c191105095dc8e35ec`  
		Last Modified: Mon, 28 Dec 2026 19:25:46 GMT  
		Size: 110.9 MB (110858253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e87296adb4476199629961d0305844448ab067aeac50621b21ddb4966f2beeb`  
		Last Modified: Mon, 28 Dec 2026 19:26:48 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261225-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:f513fcd75c306f8377a7fd3e79c5eb8414e990392eb8f1d1ff601e66231f4ab3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **234.9 KB (234854 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65f36b4f66567d9db40cf6f84bcbc90140d0756b4f92a05bee304c8a2589b5ed`

```dockerfile
```

-	Layers:
	-	`sha256:89fc4b633517994c031fc4a3e9f64591cbee484ed06f9d9634c9d97bf6ec02a4`  
		Last Modified: Mon, 28 Dec 2026 19:26:48 GMT  
		Size: 209.8 KB (209755 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e19dc6ced9063b957068902b6e4f186a89721a6f94f0749f4d55323d7ba24491`  
		Last Modified: Mon, 28 Dec 2026 19:26:48 GMT  
		Size: 25.1 KB (25099 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261225-alpine` - linux; arm variant v6

```console
$ docker pull golang@sha256:c46d3379ff779b667847998647b5decfd64ec310f11e77750b5cb4a490963c75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.7 MB (110684582 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4af8e40838363bfb1bd47e4eb2934920eb77e7e4ef8e2381ebeaa719e5f598d`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 19:24:32 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 28 Dec 2026 19:26:18 GMT
ENV GOTOOLCHAIN=local
# Mon, 28 Dec 2026 19:26:18 GMT
ENV GOPATH=/go
# Mon, 28 Dec 2026 19:26:18 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:26:18 GMT
COPY /target/ / # buildkit
# Mon, 28 Dec 2026 19:26:22 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 28 Dec 2026 19:26:22 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7f458c5a59e304a13c7c6e4e502b0128273d2c080c5ce8b38597a7c96a6b2aa`  
		Last Modified: Mon, 28 Dec 2026 19:26:35 GMT  
		Size: 245.6 KB (245585 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ea298267a91afdee57cdae4649cd4fe88dc24ff4a319df95adbffdda6348c09`  
		Last Modified: Mon, 28 Dec 2026 19:26:38 GMT  
		Size: 106.9 MB (106859404 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0f937e680ec2b3bedca109fad8dd414348900bb512a1e3cc22ded021d16fa91`  
		Last Modified: Mon, 28 Dec 2026 19:26:35 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261225-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:6f2009641182fba3e7f8a1fcd8b5b13a89c3673203b2a58dcfe43b5fda19bc73
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.0 KB (25010 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa7d7a5768169b2decf1734594926da3397fbd2afc81cb510335585458babe1d`

```dockerfile
```

-	Layers:
	-	`sha256:6cadc40f35317dbf68e80655f63f95e5e4e6638d82b2d1e563c21b8324bcdac7`  
		Last Modified: Mon, 28 Dec 2026 19:26:35 GMT  
		Size: 25.0 KB (25010 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261225-alpine` - linux; arm variant v7

```console
$ docker pull golang@sha256:210bc9590b76e7114a47b89d6d7af6c625809f622404c472e84376c448b4bbce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.0 MB (110039953 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4754f46351850e89299332348ae9e7aea6339321333ca8b142dae91476316c5`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 19:25:38 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 28 Dec 2026 19:27:22 GMT
ENV GOTOOLCHAIN=local
# Mon, 28 Dec 2026 19:27:22 GMT
ENV GOPATH=/go
# Mon, 28 Dec 2026 19:27:22 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:27:22 GMT
COPY /target/ / # buildkit
# Mon, 28 Dec 2026 19:27:26 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 28 Dec 2026 19:27:26 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f751153790bdc467f8677d6950b3522bdec3f699770b572f93facf6576659389`  
		Last Modified: Mon, 28 Dec 2026 19:27:42 GMT  
		Size: 244.5 KB (244525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d02aa3771c19d57d488497b6a9c2447ec36c29551406bea71711662949955a05`  
		Last Modified: Mon, 28 Dec 2026 19:26:04 GMT  
		Size: 106.5 MB (106508742 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:453445baad7f8bd0df2ab0293ef40f4771fcb48d7af7b4984943cf377cc8fe20`  
		Last Modified: Mon, 28 Dec 2026 19:27:42 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261225-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:9ecb8e97361815aa20053b42f06689d15c6a59f424f6760da9c325f50a4edb48
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **234.3 KB (234309 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:321030429bf7e4be9fc6b5bc6faba6e501812b1900eb0d699af6673a53ef0e15`

```dockerfile
```

-	Layers:
	-	`sha256:14e4b557f1b2863f63cb79ce6ef3e4c528aae550e1b1799cfdb01f71424c3b3b`  
		Last Modified: Mon, 28 Dec 2026 19:27:42 GMT  
		Size: 209.1 KB (209082 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b557778cd3ce4a87d0861d03e9bb5cb7926652011db7232ca3e7c4afc8a4f3ad`  
		Last Modified: Mon, 28 Dec 2026 19:27:42 GMT  
		Size: 25.2 KB (25227 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261225-alpine` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:4518c4d07ab3cc764f23333f5ae0dcfba56bfbe9ca800eab77f57af0c57f7f09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.4 MB (109417278 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:850f7c65bed25e77ac954abb46bba8159ea974aa863490f6f1727ef30fde7c1b`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 19:24:39 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 28 Dec 2026 19:25:50 GMT
ENV GOTOOLCHAIN=local
# Mon, 28 Dec 2026 19:25:50 GMT
ENV GOPATH=/go
# Mon, 28 Dec 2026 19:25:50 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:25:50 GMT
COPY /target/ / # buildkit
# Mon, 28 Dec 2026 19:25:53 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 28 Dec 2026 19:25:53 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:937257490e3154c59609324e751af0cc470834c62e8ae381db39c2d6470b7121`  
		Last Modified: Mon, 28 Dec 2026 19:26:09 GMT  
		Size: 247.0 KB (246953 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58891d5f34ac3e116979a0de7bfa6ed7ed1a507e26e172c92e258f5856e6de02`  
		Last Modified: Mon, 28 Dec 2026 19:25:37 GMT  
		Size: 105.0 MB (104960956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56de5a90759f9faad35b1550e5191ea311b416ef52c2b823949c508e24d4e08d`  
		Last Modified: Mon, 28 Dec 2026 19:26:09 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261225-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:151d89d192cab02bd43ad8df505f8e5ab9929a41da6b8b5b544c924fef169ee0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **234.4 KB (234442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3b08d3565dab6127457cea574b8e074000959ab32e4b29572826596c40a018a`

```dockerfile
```

-	Layers:
	-	`sha256:3462c6b74ca4055ca28e0ac887472a57995c16017fd9093f501847459373b82a`  
		Last Modified: Mon, 28 Dec 2026 19:26:09 GMT  
		Size: 209.2 KB (209184 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0874e4dbbe83dc6f6d5d7d87d236130a46c5a8db2dbd6e88894f07d20aa18b26`  
		Last Modified: Mon, 28 Dec 2026 19:26:09 GMT  
		Size: 25.3 KB (25258 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261225-alpine` - linux; 386

```console
$ docker pull golang@sha256:51e40ab9885922825f6012744e52d54ffdc06bda54403dc9d87c7a8edabe9a52
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.5 MB (112518047 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5775d75a1cb620bd195425423888cd474a06689750cdcaee74499b5a51fffd57`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 19:24:35 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 28 Dec 2026 19:26:10 GMT
ENV GOTOOLCHAIN=local
# Mon, 28 Dec 2026 19:26:10 GMT
ENV GOPATH=/go
# Mon, 28 Dec 2026 19:26:10 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:26:10 GMT
COPY /target/ / # buildkit
# Mon, 28 Dec 2026 19:26:13 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 28 Dec 2026 19:26:13 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c505f64817e7c4c14d9adebaf7bd8615c98e69d0075627dc0e17257367531641`  
		Last Modified: Mon, 28 Dec 2026 19:26:28 GMT  
		Size: 245.0 KB (245015 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83ce844e1c6059426355905554cec4ccc8226b130c0c177a20cc36cd19b28fec`  
		Last Modified: Mon, 28 Dec 2026 19:26:26 GMT  
		Size: 108.6 MB (108576644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:545d1b9ebf1a4dcbd6932469a81c81da23015da32e5cc6be146d42d426bf5260`  
		Last Modified: Mon, 28 Dec 2026 19:26:28 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261225-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:8e0398344bd5ae272ba2afcc6257644c1adb6a298aa26cedc59b6be8294a6f24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **234.7 KB (234680 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7daafdb92750ef2c520f9d363068c705dc52bfb2ddf9fa2961011eb39b22072`

```dockerfile
```

-	Layers:
	-	`sha256:cb6e85787613945a8d004a5c704c04a1a33fa1e574554e938973947857d38668`  
		Last Modified: Mon, 28 Dec 2026 19:26:28 GMT  
		Size: 209.6 KB (209625 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:178d62d931c2a7a8ab5d320afcd94ae372af19412543afd8456163edd30cf627`  
		Last Modified: Mon, 28 Dec 2026 19:26:28 GMT  
		Size: 25.1 KB (25055 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261225-alpine` - linux; ppc64le

```console
$ docker pull golang@sha256:ba1493cdf630f55adf41caa99095a6a391d99364f2194c737ce2aec670c8d81d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **111.1 MB (111112302 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:554545a284799cbb51550971072bfbb4d4b6f9f9b4ed423182e6dc6149720ca8`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Tue, 22 Dec 2026 00:37:21 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 28 Dec 2026 19:25:31 GMT
ENV GOTOOLCHAIN=local
# Mon, 28 Dec 2026 19:25:31 GMT
ENV GOPATH=/go
# Mon, 28 Dec 2026 19:25:31 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:25:31 GMT
COPY /target/ / # buildkit
# Mon, 28 Dec 2026 19:29:42 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 28 Dec 2026 19:29:43 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d55d5b3b77de4b76cbc12506dd83b97b625ccdc325cacb965394ac1c08da31a`  
		Last Modified: Tue, 22 Dec 2026 00:37:44 GMT  
		Size: 247.4 KB (247365 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:421b68e938e55e60bc87e664a8eae36bce85447faff0d84e3f401a56a99cefcd`  
		Last Modified: Mon, 28 Dec 2026 19:26:39 GMT  
		Size: 107.0 MB (107026197 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81658db3ebe22184397060937c40c52b22360ff967aaf0d515e513eddc8c5554`  
		Last Modified: Mon, 28 Dec 2026 19:30:01 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261225-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:8d2999cde19ffefcbd48f0810395d1747404cd3c75075db8647acf4612af8c9d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **234.4 KB (234354 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b0adc4a87eb2f4636b118e9032546d874ba5036cba65987d8850423543586273`

```dockerfile
```

-	Layers:
	-	`sha256:4641e557f9ad26bb137306ea9e5354a1a308ac04352eb20f7999a06f231f356a`  
		Last Modified: Mon, 28 Dec 2026 19:30:01 GMT  
		Size: 209.2 KB (209197 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d31226d62397f1f221780d356874e6369c3510a2c7760d191aae611d5a9d0155`  
		Last Modified: Mon, 28 Dec 2026 19:30:01 GMT  
		Size: 25.2 KB (25157 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261225-alpine` - linux; riscv64

```console
$ docker pull golang@sha256:9a194d94d90875fc4587e164f12e1122bece3decb84336a30a0d5eb5f527f8cf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.9 MB (110863327 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1fd596595ae80f9c12be023ba1684272249a59d723fc52dd792aea89caf287a8`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:38:20 GMT
ADD alpine-minirootfs-3.25.1-riscv64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:38:20 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 18:36:04 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 29 Dec 2026 03:17:56 GMT
ENV GOTOOLCHAIN=local
# Tue, 29 Dec 2026 03:17:56 GMT
ENV GOPATH=/go
# Tue, 29 Dec 2026 03:17:56 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 29 Dec 2026 03:17:56 GMT
COPY /target/ / # buildkit
# Tue, 29 Dec 2026 07:28:27 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 29 Dec 2026 07:28:27 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:b3ef933f454808f8384f7f8545aaaa8c27a19fbf1669cb69fcc6d314c5eb0d64`  
		Last Modified: Wed, 16 Dec 2026 01:38:50 GMT  
		Size: 3.6 MB (3599252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13433d34889277325989f25c0684c87146cda9db6a63775776db8a9abaae77a3`  
		Last Modified: Thu, 17 Dec 2026 18:37:10 GMT  
		Size: 244.9 KB (244883 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4301d1009dcc01a7a81c2cf7676246f55cf1bce48955f0676f2023ebe8fc0d4a`  
		Last Modified: Tue, 29 Dec 2026 03:21:47 GMT  
		Size: 107.0 MB (107019035 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ba3d4bb04c2007211ead343a6dcbe8d998e8ce9191850136c9e79f97bce48cc`  
		Last Modified: Tue, 29 Dec 2026 07:29:56 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261225-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:340bd4560c03bc5607f71047c8ea395a2c079a081ac3b89fa3ffb8cf024c5c21
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **234.3 KB (234350 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4cc88736888b1562e649a4fbf847de640c0316a1e6a4b68edab093195efeb5f8`

```dockerfile
```

-	Layers:
	-	`sha256:60ed4a5fdfacb406d5541dc84d75ff98f10fd3e318ea84bd7779bec22eaa0431`  
		Last Modified: Tue, 29 Dec 2026 07:29:56 GMT  
		Size: 209.2 KB (209193 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:28211ec357077ccf9501d86b5fdf57653bdaada4cf306abdc0e23bc4774d8027`  
		Last Modified: Tue, 29 Dec 2026 07:29:56 GMT  
		Size: 25.2 KB (25157 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261225-alpine` - linux; s390x

```console
$ docker pull golang@sha256:f9087b694db7fc5b9fc2313acd4fa5f860fa99d33922e04bb3af62be37d90360
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **113.5 MB (113475726 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bdc319fd23b1a66280deaa9e5ff82dbf45de7234086dd639b2bb970089271b2`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:58:13 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 28 Dec 2026 19:26:03 GMT
ENV GOTOOLCHAIN=local
# Mon, 28 Dec 2026 19:26:03 GMT
ENV GOPATH=/go
# Mon, 28 Dec 2026 19:26:03 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:26:03 GMT
COPY /target/ / # buildkit
# Mon, 28 Dec 2026 19:26:05 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 28 Dec 2026 19:26:05 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04f9689cd56bde4eb2cd5c36659083817946d3b51e6cb3e164b10eeacd3c4b96`  
		Last Modified: Wed, 16 Dec 2026 03:58:28 GMT  
		Size: 245.6 KB (245570 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d635672ae16f4d34904c2febd60ec968c1a9f43b0d45a77dd053175d5bfd6c6`  
		Last Modified: Mon, 28 Dec 2026 19:25:33 GMT  
		Size: 109.5 MB (109496952 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdaed366aa2a9eeec1f791d399f517c8daaab4acf2d2099c5e79c8ff2fff588c`  
		Last Modified: Mon, 28 Dec 2026 19:26:31 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261225-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:ed654d391ee518fbf82af3635889c1ec4a0f695ba2735d25b0f527a971f40308
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **234.2 KB (234180 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f4490616ad0d8f0ab0a04690a6777cc54bf2281aba8abeda4fc731ca33ce8f19`

```dockerfile
```

-	Layers:
	-	`sha256:c09f3d228f4ccc9dffd595ecabd172704ee4ca5b4ae82154e8efbbfa38d93a18`  
		Last Modified: Mon, 28 Dec 2026 19:26:31 GMT  
		Size: 209.1 KB (209081 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:961f3588d08823037ae9e06a57781afd652676763d0bc726f285bb3076aadb20`  
		Last Modified: Mon, 28 Dec 2026 19:26:31 GMT  
		Size: 25.1 KB (25099 bytes)  
		MIME: application/vnd.in-toto+json
