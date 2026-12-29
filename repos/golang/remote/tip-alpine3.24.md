## `golang:tip-alpine3.24`

```console
$ docker pull golang@sha256:58c1b21f56f6098b14fe13fec304d0899d95e7a7831915bdc341902c17cdf889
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

### `golang:tip-alpine3.24` - linux; amd64

```console
$ docker pull golang@sha256:260a9e03e754b5c6c8f5d7ed38cf43db95922c77b489330e1193190a87c125bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.0 MB (114956574 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f80a113a915e250e7a66058ee1d4d2ab8e5a2429b23a4cea5e6e177c3534f2b`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 19:25:54 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 28 Dec 2026 19:25:12 GMT
ENV GOTOOLCHAIN=local
# Mon, 28 Dec 2026 19:25:12 GMT
ENV GOPATH=/go
# Mon, 28 Dec 2026 19:25:12 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:25:12 GMT
COPY /target/ / # buildkit
# Mon, 28 Dec 2026 19:27:19 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 28 Dec 2026 19:27:19 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eded18ad903589d1cc8c7c0a372821427206c3eae95ff36e1e7ed330b30c9ac0`  
		Last Modified: Mon, 28 Dec 2026 19:27:26 GMT  
		Size: 244.5 KB (244490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f40e1c853e8df6641e7d8be4bd6ce5758df8650e752eb2c191105095dc8e35ec`  
		Last Modified: Mon, 28 Dec 2026 19:25:46 GMT  
		Size: 110.9 MB (110858253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09825dfae75b7d3a664812d059ee065f9b086be8423c6b41f2721ac15438fa04`  
		Last Modified: Mon, 28 Dec 2026 19:27:26 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:88789f98f225a644fc5e8d0b634e71a19c611c0c7ce4cfa5a70379138874a125
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **233.6 KB (233592 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1724003f5875fd417a6023e6a57e81c0245ab6666774b966e9bc48ea30b7ab44`

```dockerfile
```

-	Layers:
	-	`sha256:b749e9032811d0ce23000d59fb961435258e5130aed4dc5ee45b97848bca5332`  
		Last Modified: Mon, 28 Dec 2026 19:27:26 GMT  
		Size: 209.1 KB (209123 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3c6a5084c4e4c1c2c8bbb6b7295edda6b41a2d0e76def586e3071edc9c68b253`  
		Last Modified: Mon, 28 Dec 2026 19:27:26 GMT  
		Size: 24.5 KB (24469 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.24` - linux; arm variant v6

```console
$ docker pull golang@sha256:375767bf896b1e9090ae5a5d984273bf0537f5371bb96b2bab5b08c68a4d750f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.7 MB (110663533 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0485459983c76e697d56a4f5b7e7e5a0bfa3c0396649e7fec320b8f2174389f3`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 19:24:39 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 28 Dec 2026 19:26:24 GMT
ENV GOTOOLCHAIN=local
# Mon, 28 Dec 2026 19:26:24 GMT
ENV GOPATH=/go
# Mon, 28 Dec 2026 19:26:24 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:26:24 GMT
COPY /target/ / # buildkit
# Mon, 28 Dec 2026 19:26:28 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 28 Dec 2026 19:26:28 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc2d6cb8f83b1ba43787b7ef7c0cc71076f20a7d0c3c5deadd74c490ba93e905`  
		Last Modified: Mon, 28 Dec 2026 19:26:42 GMT  
		Size: 245.6 KB (245571 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ea298267a91afdee57cdae4649cd4fe88dc24ff4a319df95adbffdda6348c09`  
		Last Modified: Mon, 28 Dec 2026 19:26:38 GMT  
		Size: 106.9 MB (106859404 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5af7aaf22f514c88b91afc84e3ab049bb6e0882e7815f6ac068803668df61b1`  
		Last Modified: Mon, 28 Dec 2026 19:26:42 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:4e7e163c46abc8be1fabdc7aa3f5473b566a204eec76c0f2ebc88fec141f678b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.4 KB (24366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4667d81484b032005595cb2485e13a0d76e4405b0a48dbe46b0e05d6c2c4ca14`

```dockerfile
```

-	Layers:
	-	`sha256:6bbadaf689ba78b40a420299a8bfe298ad5bf1a2b85636b7de06019f12b4606d`  
		Last Modified: Mon, 28 Dec 2026 19:26:42 GMT  
		Size: 24.4 KB (24366 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.24` - linux; arm variant v7

```console
$ docker pull golang@sha256:09507f43d7807f5f87de60f0bfe9ab02c6b633a3c214bf7a3e7f4dfa79f830a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.0 MB (110021162 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a81b872f8bbc808fefd481580411658ad650a1ba68eb4d696d20912963df1fb1`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 19:25:51 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 28 Dec 2026 19:27:34 GMT
ENV GOTOOLCHAIN=local
# Mon, 28 Dec 2026 19:27:34 GMT
ENV GOPATH=/go
# Mon, 28 Dec 2026 19:27:34 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:27:34 GMT
COPY /target/ / # buildkit
# Mon, 28 Dec 2026 19:27:37 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 28 Dec 2026 19:27:37 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c40655600f8f2f59ce3d81c843391540c15d9f6f20cbcc5e2b157ff1f2379241`  
		Last Modified: Mon, 28 Dec 2026 19:27:54 GMT  
		Size: 244.5 KB (244529 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d02aa3771c19d57d488497b6a9c2447ec36c29551406bea71711662949955a05`  
		Last Modified: Mon, 28 Dec 2026 19:26:04 GMT  
		Size: 106.5 MB (106508742 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7486e900b58ba482a5cce54cba1a740503d2bbf02015883a64460c042075056a`  
		Last Modified: Mon, 28 Dec 2026 19:27:53 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:dd2f931d097b79b2cce29cfb22a60b16db4ab65c02971bd1b695b8f411dfa09c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **233.0 KB (233013 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c6b0e8c4d3056835562089ac36dbd9ff775b81f127e957dba3ffdf8ee6a6392`

```dockerfile
```

-	Layers:
	-	`sha256:a6ed856c38ee27d3bf4f39e81a769bbc77a7e94680d90acb64fad42562299a8b`  
		Last Modified: Mon, 28 Dec 2026 19:27:54 GMT  
		Size: 208.4 KB (208434 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ad3edd69a5bfb5cc6d3a42bfc173028dd8ca032f18bd62a55506dc50dffa3a5b`  
		Last Modified: Mon, 28 Dec 2026 19:27:54 GMT  
		Size: 24.6 KB (24579 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:b32c03ba70a85f9cac6f8f4a973b8e88c68085b75c1401cef715afb9724bafc8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.4 MB (109398648 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc07c74b0c615f0ba037a6427dab4a00654bf279242c0aab1fcce120ac296dd3`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 19:25:45 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 28 Dec 2026 19:25:04 GMT
ENV GOTOOLCHAIN=local
# Mon, 28 Dec 2026 19:25:04 GMT
ENV GOPATH=/go
# Mon, 28 Dec 2026 19:25:04 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:25:04 GMT
COPY /target/ / # buildkit
# Mon, 28 Dec 2026 19:26:56 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 28 Dec 2026 19:26:56 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ff2c1a86c7eb4af753d3b07b211ca08fffb56695d9277664780a53f47560ff0`  
		Last Modified: Mon, 28 Dec 2026 19:27:03 GMT  
		Size: 246.9 KB (246941 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58891d5f34ac3e116979a0de7bfa6ed7ed1a507e26e172c92e258f5856e6de02`  
		Last Modified: Mon, 28 Dec 2026 19:25:37 GMT  
		Size: 105.0 MB (104960956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6db5f79433cd72b7bf86d81dd2b4de78919cd4c22a2c20727d2b02d2e306273c`  
		Last Modified: Mon, 28 Dec 2026 19:27:03 GMT  
		Size: 124.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:72d6c3115f54c1a29b1e2d0511ee99fe94b8c608e58ce4eda806a500decb5650
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **233.1 KB (233132 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2041de2ed58f81ac790308513d26cb820b5bc756d3c225a506391b737c1238ce`

```dockerfile
```

-	Layers:
	-	`sha256:85aabbfe70c93a7f51820d571fe997701467c22cb78ea35248caefbdb88c0b76`  
		Last Modified: Mon, 28 Dec 2026 19:27:03 GMT  
		Size: 208.5 KB (208528 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ba74a21099c156fa62f980f65ebb1d11cfc6c3594fada674d212b039c8dc941d`  
		Last Modified: Mon, 28 Dec 2026 19:27:02 GMT  
		Size: 24.6 KB (24604 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.24` - linux; 386

```console
$ docker pull golang@sha256:4e3f618448fc1d8761c00e5bcc38172c37916f10da46c5875ed96dc6c9533a7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.5 MB (112502176 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f4f0082fec9c254faa66d25fe487f9863ba8809c9daf9b031cb587ba8b9b9434`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:36 GMT
ADD alpine-minirootfs-3.24.4-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:36 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 19:26:35 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 28 Dec 2026 19:25:53 GMT
ENV GOTOOLCHAIN=local
# Mon, 28 Dec 2026 19:25:53 GMT
ENV GOPATH=/go
# Mon, 28 Dec 2026 19:25:53 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:25:53 GMT
COPY /target/ / # buildkit
# Mon, 28 Dec 2026 19:28:12 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 28 Dec 2026 19:28:12 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:06411751d8457a2918efa7465118355ef368f933fb66e52d872db258f1e92e7e`  
		Last Modified: Thu, 05 Nov 2026 18:00:44 GMT  
		Size: 3.7 MB (3680361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0184016fc52f39cd49176b2f6cfbbe492c8cda4b4cbbf96eaaac6122cdffcf29`  
		Last Modified: Mon, 28 Dec 2026 19:28:18 GMT  
		Size: 245.0 KB (245013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83ce844e1c6059426355905554cec4ccc8226b130c0c177a20cc36cd19b28fec`  
		Last Modified: Mon, 28 Dec 2026 19:26:26 GMT  
		Size: 108.6 MB (108576644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:edebb4ee2814e06e144307306954f6f1d9fcad15bb02d683b3b031a82cc832c7`  
		Last Modified: Mon, 28 Dec 2026 19:28:18 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:77b34c46b7d61fe3a421d5091837109d45d017fa4d4011933ff192d8aed8bb70
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **233.4 KB (233439 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9db784997ebbbbea709f9324e709cf63e6b7955dec543192770ca6723d6fc65`

```dockerfile
```

-	Layers:
	-	`sha256:3a2cb6d6c9f0efb6ed9bc8d6de011e38f9a67052efcab13de8a43963b4b35cd0`  
		Last Modified: Mon, 28 Dec 2026 19:28:18 GMT  
		Size: 209.0 KB (209003 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d0747eda119dd91b983e074914e1f21012adba79612ac1028dd9e7eaf94029a8`  
		Last Modified: Mon, 28 Dec 2026 19:28:18 GMT  
		Size: 24.4 KB (24436 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.24` - linux; ppc64le

```console
$ docker pull golang@sha256:47d9bb63d5baef11b6b1ea99265ed3f1271069ac68fc2aa43e5be308638cdc7f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **111.1 MB (111095642 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48e02434b9b2e436785da656e7d26b86498d358c7cd3923dfa9d31920547d960`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 19:29:41 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 28 Dec 2026 19:25:31 GMT
ENV GOTOOLCHAIN=local
# Mon, 28 Dec 2026 19:25:31 GMT
ENV GOPATH=/go
# Mon, 28 Dec 2026 19:25:31 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:25:31 GMT
COPY /target/ / # buildkit
# Mon, 28 Dec 2026 19:29:45 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 28 Dec 2026 19:29:45 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:537eac02b65fe676ccbee7a8a419bf95cf37e059d824d1ce90ec507608834546`  
		Last Modified: Mon, 28 Dec 2026 19:30:01 GMT  
		Size: 247.4 KB (247367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:421b68e938e55e60bc87e664a8eae36bce85447faff0d84e3f401a56a99cefcd`  
		Last Modified: Mon, 28 Dec 2026 19:26:39 GMT  
		Size: 107.0 MB (107026197 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a2d53798743a54bbde1869b35e8ee725e41feb784968d8df50564998d31d10f`  
		Last Modified: Mon, 28 Dec 2026 19:30:01 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:c4ec58370d14d5e2a2e1792e0fbf71fac199b4b2ce97af6e2d2fb48471d0b4ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **232.9 KB (232894 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c5678b2dc8dfebc8478dbb054ddf893ac3c64dd796106e05fd04830e98a66af`

```dockerfile
```

-	Layers:
	-	`sha256:511f4b1d5f062fd5673655e53d109eabd55f1c676297724f3d2adca6346eb840`  
		Last Modified: Mon, 28 Dec 2026 19:30:01 GMT  
		Size: 208.6 KB (208553 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0fa4481d2b67a259f5f352f70b7b18614c191f0a705d87ede9f18dee69f5e4f5`  
		Last Modified: Mon, 28 Dec 2026 19:30:01 GMT  
		Size: 24.3 KB (24341 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.24` - linux; riscv64

```console
$ docker pull golang@sha256:fee6429f1ecdccea2fbd590a760edb5ca3c1fa80ee011ad6b9007435b426f371
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.8 MB (110844681 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:206fd71cfa32cee7b1fe30f0d7125bdd932b43b008d75c0b962b6e73b70b833d`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Sat, 28 Nov 2026 16:26:37 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 29 Dec 2026 03:17:56 GMT
ENV GOTOOLCHAIN=local
# Tue, 29 Dec 2026 03:17:56 GMT
ENV GOPATH=/go
# Tue, 29 Dec 2026 03:17:56 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 29 Dec 2026 03:17:56 GMT
COPY /target/ / # buildkit
# Tue, 29 Dec 2026 03:18:15 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 29 Dec 2026 03:18:15 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b149d2f5a4780506f794ad23d3979776f833fb442fa1696eceb5443d5181ec46`  
		Last Modified: Sat, 28 Nov 2026 16:30:20 GMT  
		Size: 244.9 KB (244879 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4301d1009dcc01a7a81c2cf7676246f55cf1bce48955f0676f2023ebe8fc0d4a`  
		Last Modified: Tue, 29 Dec 2026 03:21:47 GMT  
		Size: 107.0 MB (107019035 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8160c806b9eb55d0621809b7abdf0f6563108b25cd7d94c5d93b76b7e306641f`  
		Last Modified: Tue, 29 Dec 2026 03:21:31 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:7c10dcdd94212d716c0e32ac453af7d9d1cdc33659bc51669353d6f3be9cea79
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **233.1 KB (233064 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d86e28e2dd46dd8a437a10df87a0913ebbf7da31fa26075d08d0bbf070a677ca`

```dockerfile
```

-	Layers:
	-	`sha256:ceffabb670f80d627ac0f09f4030bbbe8130042baf6d94abaeac84f256e91be9`  
		Last Modified: Tue, 29 Dec 2026 03:21:31 GMT  
		Size: 208.5 KB (208549 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff0341df59de801fb3ab5afb774ac205c18c4b9d816a07e136f55edf1f6c2959`  
		Last Modified: Tue, 29 Dec 2026 03:21:31 GMT  
		Size: 24.5 KB (24515 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.24` - linux; s390x

```console
$ docker pull golang@sha256:dd7303b20c57da0da2b2f357d9bda7bc6c1c600b1c5c19bca30677fb38aba25c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **113.5 MB (113463357 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a718dab0a7fb94e4271a1ccdda9b33b10e7449d25168184d56e5a68ec2991600`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 19:26:04 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 28 Dec 2026 19:26:03 GMT
ENV GOTOOLCHAIN=local
# Mon, 28 Dec 2026 19:26:03 GMT
ENV GOPATH=/go
# Mon, 28 Dec 2026 19:26:03 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:26:03 GMT
COPY /target/ / # buildkit
# Mon, 28 Dec 2026 19:26:06 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 28 Dec 2026 19:26:06 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e37bddf46acf94a9e12e0a4361efbf4f1135c8e88e434983847d4fddb572a5d`  
		Last Modified: Mon, 28 Dec 2026 19:26:31 GMT  
		Size: 245.6 KB (245578 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d635672ae16f4d34904c2febd60ec968c1a9f43b0d45a77dd053175d5bfd6c6`  
		Last Modified: Mon, 28 Dec 2026 19:25:33 GMT  
		Size: 109.5 MB (109496952 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:666c5bb3e8b869f9ff2e5f65fbf2d4f2e10981283bc1389a8af4b1fe80ddc5d5`  
		Last Modified: Mon, 28 Dec 2026 19:26:31 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:6484229da5b9240c49650817e6fee6a7700170a33ee47c3e523c448e2dd2b5a4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **232.7 KB (232744 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22e36efe0786e3370e2026aecd669c49425abb0d4c5db60d7538baaf72910c50`

```dockerfile
```

-	Layers:
	-	`sha256:035809204c54ad3754bf591ba7095f4e14475b638532ee7ee7c2fc0b731ee609`  
		Last Modified: Mon, 28 Dec 2026 19:26:31 GMT  
		Size: 208.4 KB (208449 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:19d9856e4041d56a89c103fe6b6a20a82b35b7090b65ab2e8b545432a72582e4`  
		Last Modified: Mon, 28 Dec 2026 19:26:31 GMT  
		Size: 24.3 KB (24295 bytes)  
		MIME: application/vnd.in-toto+json
