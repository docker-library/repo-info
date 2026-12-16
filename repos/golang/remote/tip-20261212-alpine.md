## `golang:tip-20261212-alpine`

```console
$ docker pull golang@sha256:434ba4a790f32a60cfdc680f3fa9abfca5bb5cdb4fce3caa037516180e0cd19c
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

### `golang:tip-20261212-alpine` - linux; amd64

```console
$ docker pull golang@sha256:b215501bf3e86684ea4c35faeabf76dbc3aab4441eb9991cd0b8a33e0b0c35a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.9 MB (114881174 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c2d1862ad230c531bce4a186c947757add97435a77815b381b11b4b2c0db9e5`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:28:26 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 16 Dec 2026 03:29:45 GMT
ENV GOTOOLCHAIN=local
# Wed, 16 Dec 2026 03:29:45 GMT
ENV GOPATH=/go
# Wed, 16 Dec 2026 03:29:45 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 03:29:45 GMT
COPY /target/ / # buildkit
# Wed, 16 Dec 2026 03:29:48 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Wed, 16 Dec 2026 03:29:48 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0861ef75711ccf2e08e8afff12270bf2d0e4a0a099712ab2b179a099a0418c3c`  
		Last Modified: Wed, 16 Dec 2026 03:30:03 GMT  
		Size: 244.5 KB (244473 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef7da820a8c4969b9aa4da360a6ec5c841d429a7f3d1f627f3a65b53cc77d69c`  
		Last Modified: Mon, 14 Dec 2026 21:45:15 GMT  
		Size: 110.8 MB (110762727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8dab469c78bda3d68c6e60f6300beb942a5c092ba73ffd8c08decf5d8e7ff17`  
		Last Modified: Wed, 16 Dec 2026 03:30:02 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:9d4a43a7f3371a38e93a829ab4546c291f9f5b996fad9ccd304439f7c3116052
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **234.9 KB (234854 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a57211093a8b3824e1e223e1f6b7d70486f78d9fc327836e4cf38971010be89d`

```dockerfile
```

-	Layers:
	-	`sha256:41f758ebbf36f78b8934c4d6eab8f7874bd5fad56a9fabe249de4008348021e1`  
		Last Modified: Wed, 16 Dec 2026 03:30:03 GMT  
		Size: 209.8 KB (209755 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0f55bfe30bae780085dd7ed247b383fd12746695d8d15662f52205cc5c965964`  
		Last Modified: Wed, 16 Dec 2026 03:30:03 GMT  
		Size: 25.1 KB (25099 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-alpine` - linux; arm variant v6

```console
$ docker pull golang@sha256:b1858aac1b7bc7f13e415557ae219230c21db0b31ff826b560e0774a26ef6804
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.6 MB (110600241 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45f86ae01b8af339b23db8a43276907f88223fb889770202750440f6ef210d89`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:21:36 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 16 Dec 2026 03:23:23 GMT
ENV GOTOOLCHAIN=local
# Wed, 16 Dec 2026 03:23:23 GMT
ENV GOPATH=/go
# Wed, 16 Dec 2026 03:23:23 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 03:23:23 GMT
COPY /target/ / # buildkit
# Wed, 16 Dec 2026 03:23:26 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Wed, 16 Dec 2026 03:23:26 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4eb63a5dfff268b5546f5057743adba1ea71c7cb1765ff1ebf225aaf42c9b6d1`  
		Last Modified: Wed, 16 Dec 2026 03:23:40 GMT  
		Size: 245.6 KB (245583 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c18b50737735f6fd94bda42b47e638260c5f9c648d35420ba7c68b11f64e6ca0`  
		Last Modified: Mon, 14 Dec 2026 21:39:02 GMT  
		Size: 106.8 MB (106775065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86c59722e0be4f8352ea24ef083277888647165a01f1854beb585b5e665cfb5c`  
		Last Modified: Wed, 16 Dec 2026 03:23:40 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:71e0c203a29756d72abcf971013c47d4cf98f97cacb1e2048691c41cbedc4b6c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.0 KB (25012 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd5ad3eb231c8c9a07130f4175b74de446b997cdb83431c97727152839fa1308`

```dockerfile
```

-	Layers:
	-	`sha256:4434687ce191c44d92337d8b09aac7497bfc53096c161b70c38edd44087b055f`  
		Last Modified: Wed, 16 Dec 2026 03:23:40 GMT  
		Size: 25.0 KB (25012 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-alpine` - linux; arm variant v7

```console
$ docker pull golang@sha256:a8ebe6dc18cdef11c54c2009e5f53e561d8cf89324ac5df200369ca2f724a699
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.0 MB (109960763 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:36597ef2c87d826d770d19aaa92d5193d75dadbc0179231456bcf598ea654a29`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:29:41 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 16 Dec 2026 03:31:30 GMT
ENV GOTOOLCHAIN=local
# Wed, 16 Dec 2026 03:31:30 GMT
ENV GOPATH=/go
# Wed, 16 Dec 2026 03:31:30 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 03:31:30 GMT
COPY /target/ / # buildkit
# Wed, 16 Dec 2026 03:31:33 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Wed, 16 Dec 2026 03:31:33 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e48d195035c68fdf51b971c1069324b34e48d0c58a25e03632678bae03334ce1`  
		Last Modified: Wed, 16 Dec 2026 03:31:49 GMT  
		Size: 244.5 KB (244515 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20cbf3ae4de849389f650b7bee100389529ca543bce788608b500a5588a0b334`  
		Last Modified: Mon, 14 Dec 2026 21:41:46 GMT  
		Size: 106.4 MB (106429562 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:caec1d63ca573848a5afdc7757b533c074f9e37a780d6f75d37d89de1cabebbb`  
		Last Modified: Wed, 16 Dec 2026 03:31:49 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:0f647d9f2467ae97b3bf63d55e45e1ce9a41ce3d0ddbb98e8f4b7fcf5a7df78d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **234.3 KB (234309 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:333d33289edd196c7e50e5389fb25742806d1b6b699e5c72c6ea2f45832664f6`

```dockerfile
```

-	Layers:
	-	`sha256:eb78f3ba93538942a57d68ed91e2262a0246957c64c25fcea450ff88d5176346`  
		Last Modified: Wed, 16 Dec 2026 03:31:49 GMT  
		Size: 209.1 KB (209082 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cdeba2a2856926f7891f5dd75e916c7ae8d5db9030d42b42d5ca021e74506e19`  
		Last Modified: Wed, 16 Dec 2026 03:31:49 GMT  
		Size: 25.2 KB (25227 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-alpine` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:518fc1690e3fe9fa624e579e89aa9f3e9eed58437b5d5502fb1706f75d3d0f42
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.3 MB (109338515 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6877978085622af0f3edd01be098389c1ae354043c57d320da9b4268c135e9d8`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:57:13 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 16 Dec 2026 03:58:27 GMT
ENV GOTOOLCHAIN=local
# Wed, 16 Dec 2026 03:58:27 GMT
ENV GOPATH=/go
# Wed, 16 Dec 2026 03:58:27 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 03:58:27 GMT
COPY /target/ / # buildkit
# Wed, 16 Dec 2026 03:58:30 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Wed, 16 Dec 2026 03:58:31 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1688f45c4d2af0810f7271acf7af6c4876cc2316d88619cbd9eb46e3436ea24c`  
		Last Modified: Wed, 16 Dec 2026 03:58:46 GMT  
		Size: 246.9 KB (246950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23afecfa939275c24c6c0978c088515e7e38c82e1f8a4367b41866de4eeab84b`  
		Last Modified: Mon, 14 Dec 2026 21:44:36 GMT  
		Size: 104.9 MB (104882195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71435646d984a60084162be2412829d3f872691a6bb080d2bced059207fed654`  
		Last Modified: Wed, 16 Dec 2026 03:58:46 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:ee15ee36cec426fb02e72eb33c2fc00dbebc6d9d13cb88a1ed1c21b656481461
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **234.4 KB (234442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04edd851bdc1cb51c3e3dc382375473c9f834d6ba0d3e0b8c53d8c9d58561fb7`

```dockerfile
```

-	Layers:
	-	`sha256:2322f5b11f67263669a59d12fc9641df1ffc98ac4144ede60ff14ba475c0ddb2`  
		Last Modified: Wed, 16 Dec 2026 03:58:46 GMT  
		Size: 209.2 KB (209184 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c5aafeab43383f05be0b9d400674c9cdf38289a3f36df4c0e3a19634fef219a6`  
		Last Modified: Wed, 16 Dec 2026 03:58:46 GMT  
		Size: 25.3 KB (25258 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-alpine` - linux; 386

```console
$ docker pull golang@sha256:290ce432801603927e5a10c9c4ef51843d2edb10398283ab6d55309996083b20
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.4 MB (112421255 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4f1bd69d64728be74e3aac87121228dac209b79b70e50c0098125c2dec97c44`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:01 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 16 Dec 2026 02:15:43 GMT
ENV GOTOOLCHAIN=local
# Wed, 16 Dec 2026 02:15:43 GMT
ENV GOPATH=/go
# Wed, 16 Dec 2026 02:15:43 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:15:43 GMT
COPY /target/ / # buildkit
# Wed, 16 Dec 2026 02:15:46 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Wed, 16 Dec 2026 02:15:46 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfa424d98e694c03076fbc3ffd9c0b009b7c7b64a63ba25357f36ed14577c5f0`  
		Last Modified: Wed, 16 Dec 2026 02:16:01 GMT  
		Size: 245.0 KB (245016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb81fc3810fc67f05a8e2408a8472016e281d8c5d13f75cbd4bc6a98798e609c`  
		Last Modified: Mon, 14 Dec 2026 21:39:16 GMT  
		Size: 108.5 MB (108479853 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cd9420358fa59ae71f992c58e960c945c61ea34ce17fc96bfe11adbab5eb75a`  
		Last Modified: Wed, 16 Dec 2026 02:16:01 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:beb21e668a9028653bbafc2a623ca0924c1f9f1283c7df23273db03637857898
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **234.7 KB (234681 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e191b583ef32971aec458c15c2019b300599a191a93f01be4e1b1952a37e359a`

```dockerfile
```

-	Layers:
	-	`sha256:42754600e94b592c80ac176aef799d174eec89e84d7a3fc0aee48c9fb3601ce9`  
		Last Modified: Wed, 16 Dec 2026 02:16:01 GMT  
		Size: 209.6 KB (209625 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:02aef4f6656103b3d9747c29e8bfacae06c517733df9f5a7ad05e40cbaa47c95`  
		Last Modified: Wed, 16 Dec 2026 02:16:01 GMT  
		Size: 25.1 KB (25056 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-alpine` - linux; ppc64le

```console
$ docker pull golang@sha256:f03134fb717f25e49fc265f287729ea7c362de10d11579c8afad5f6987dd977c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **111.0 MB (111013725 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb24e7efce830b31e643fd0a0ac30350e686ef7d5edfe8a87af7697dc73fef3c`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:54:28 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 14 Dec 2026 21:52:03 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:52:03 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:52:03 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:52:03 GMT
COPY /target/ / # buildkit
# Wed, 16 Dec 2026 07:28:23 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Wed, 16 Dec 2026 07:28:23 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b5f44f409bceb87d920aaa9c18706e8e20bd9353949a0e8e325ddd1bddd7170`  
		Last Modified: Wed, 16 Dec 2026 03:54:48 GMT  
		Size: 247.4 KB (247362 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f06d968b1a2c8554dceb0ac8f1d333057d1f6eda8a156d5ed95a4083cc3cea77`  
		Last Modified: Mon, 14 Dec 2026 21:53:08 GMT  
		Size: 106.9 MB (106927624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69c9ee434c7ee0ffe0937fa1b62d50b5bfb4df7a42a12103f52a05960e000505`  
		Last Modified: Wed, 16 Dec 2026 07:28:48 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:646bd2d08b704abb3a38f523e9455bc9a236eb5f761d564fcc8d8ab229523cf1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **234.4 KB (234354 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2a322a8f96c1a25988428fcc51049cc05e1615b3a3f5aaf85b892fa986e5724e`

```dockerfile
```

-	Layers:
	-	`sha256:587769137e96612d3565a7bc9a6ff7435759d491e37fd2e83c141b373a6ecff1`  
		Last Modified: Wed, 16 Dec 2026 07:28:48 GMT  
		Size: 209.2 KB (209197 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d78a8b0072d95fa85335bad1181b15ef79109cc362beb5e7991045bf7844dc5d`  
		Last Modified: Wed, 16 Dec 2026 07:28:48 GMT  
		Size: 25.2 KB (25157 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-alpine` - linux; riscv64

```console
$ docker pull golang@sha256:87f2631ac39b1a8f056e8888755fe633cac2b8014c8f68aee8f5d724cf7b97e8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.8 MB (110778497 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4de7131a33d86fa3a1e52fc8598cd6293089b57e394b6b48e30e18d90d59fb32`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 03:17:46 GMT
ADD alpine-minirootfs-3.25.0-riscv64.tar.gz / # buildkit
# Fri, 04 Dec 2026 03:17:46 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 07:24:11 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 15 Dec 2026 05:29:48 GMT
ENV GOTOOLCHAIN=local
# Tue, 15 Dec 2026 05:29:48 GMT
ENV GOPATH=/go
# Tue, 15 Dec 2026 05:29:48 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 05:29:48 GMT
COPY /target/ / # buildkit
# Tue, 15 Dec 2026 06:11:25 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 15 Dec 2026 06:11:26 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:0d1701ffbb80f163afe2631dd823ed5785e7db0144464aaf85b3838326ae8d5b`  
		Last Modified: Fri, 04 Dec 2026 03:18:21 GMT  
		Size: 3.6 MB (3595988 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cf3b60b82fc07f5f3182d3eb498b6ebf54ecd93db01bff1fd257d805f216e21`  
		Last Modified: Fri, 11 Dec 2026 07:26:41 GMT  
		Size: 244.9 KB (244893 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d3d2b245949c3e8481a00ae7b8ab6134798c8b086ff0dc41cd5661b75da5026`  
		Last Modified: Tue, 15 Dec 2026 05:37:28 GMT  
		Size: 106.9 MB (106937458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3ff9f987c29023e577f82b103dc42102cb7d01f58fe53e5fba80f97f01e19ed`  
		Last Modified: Tue, 15 Dec 2026 06:12:47 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:5029c86b8c8fc715d5acc271f7f8e94964e228d287742b1eb599d44921dffa7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **202.1 KB (202145 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:12aaa412eec2d27357c374d77327a3ce99ab61685165fdac42e7995aed27c2f9`

```dockerfile
```

-	Layers:
	-	`sha256:9d3d1f1adbdbe3e5f524fe5ccd540cf6332743de8833559d3eb09f395799562d`  
		Last Modified: Tue, 15 Dec 2026 06:12:47 GMT  
		Size: 177.0 KB (176988 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:452df3215d50f74e88b586746bf502304b110961801cb21e85d2d3ee50cf1623`  
		Last Modified: Tue, 15 Dec 2026 06:12:47 GMT  
		Size: 25.2 KB (25157 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-alpine` - linux; s390x

```console
$ docker pull golang@sha256:c4b22037495603fc165f43b97b81fb75343ffa5550d3d782af3829a5d7d04048
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **113.4 MB (113385324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1b1b7043b12371435a692e64b610c06b11059a684310db2fc35bf8d81c07ee6e`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 04:06:23 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 14 Dec 2026 21:43:24 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:43:24 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:43:24 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:43:24 GMT
COPY /target/ / # buildkit
# Wed, 16 Dec 2026 05:28:09 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Wed, 16 Dec 2026 05:28:09 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d71d26999cdb3d622193737b7998b2769227657f3020143c62fea49f80d04c79`  
		Last Modified: Wed, 16 Dec 2026 04:06:56 GMT  
		Size: 245.6 KB (245574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f4ed11b5e43a32ea35f8cdb7bdb6c9958f33e23d073a314edf86ebeccd6d285`  
		Last Modified: Mon, 14 Dec 2026 21:43:10 GMT  
		Size: 109.4 MB (109406547 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbc50fa01e92271d1a253244ba092dd3dc73efe515e04a5cd2daa5e6e5b84eb4`  
		Last Modified: Wed, 16 Dec 2026 05:28:24 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:428bf3da7c93b6577f9a2fc0401a8b35d5eb18751cec9f2c2e9642b68539f08b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **234.2 KB (234180 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eca22e32931e8664604b4211abe83e78cb41b1f5043434a57a1956d7892afb5d`

```dockerfile
```

-	Layers:
	-	`sha256:4680a54ac266e0aa4eef78f2b744006cb389152370d61c78538d893c98703d14`  
		Last Modified: Wed, 16 Dec 2026 05:28:24 GMT  
		Size: 209.1 KB (209081 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a67e46d7c182d646138803b509b3ea3e15753be19d7e37e6deec58b91ac95708`  
		Last Modified: Wed, 16 Dec 2026 05:28:24 GMT  
		Size: 25.1 KB (25099 bytes)  
		MIME: application/vnd.in-toto+json
