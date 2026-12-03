## `golang:tip-20261127-alpine`

```console
$ docker pull golang@sha256:9a8d2a188ce0cc456732fbb3dd6339f6ec260f8f64b80905c79e321ec9a63355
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

### `golang:tip-20261127-alpine` - linux; amd64

```console
$ docker pull golang@sha256:e9409610725d993148a6efdfc8949b6f8af3fd0001d3b4ac696999bc14ea4a17
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **113.5 MB (113521607 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f9b450b61035683135ae07502968bb659fa14f95adb74d0c5420921c5ab2afe`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 18:33:18 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 01 Dec 2026 18:34:39 GMT
ENV GOTOOLCHAIN=local
# Tue, 01 Dec 2026 18:34:39 GMT
ENV GOPATH=/go
# Tue, 01 Dec 2026 18:34:39 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:34:39 GMT
COPY /target/ / # buildkit
# Tue, 01 Dec 2026 18:34:42 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 01 Dec 2026 18:34:42 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6729b9dfd5ce0e02ea13e03bd20e83fe218f6cd103417586b41c2d6633dff4cf`  
		Last Modified: Tue, 01 Dec 2026 18:34:57 GMT  
		Size: 244.5 KB (244477 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e43f7386e8a2dc60dc80af9ed5c2b78f0f177d267fad9f68bb3ca4c7678cb38b`  
		Last Modified: Tue, 01 Dec 2026 18:34:24 GMT  
		Size: 109.4 MB (109423300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdad5dbdade7447db6bd3548d514b3f109f7482c7bece0f836ea54d0e7b29b09`  
		Last Modified: Tue, 01 Dec 2026 18:34:57 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261127-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:74b624d2ea696f213cfc20674e671668c1f15b89767496059ea22907876df685
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **202.7 KB (202688 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ced9250bee7c93a4b61d1adf5f4c4efef6c0ceb91c4bcdcadece460175b7668`

```dockerfile
```

-	Layers:
	-	`sha256:1949f7fd11e78b438b85709441db2187dc6e590e612d93e51138ce02353a9875`  
		Last Modified: Tue, 01 Dec 2026 18:34:57 GMT  
		Size: 177.6 KB (177589 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:724969a4850799b7fc60acf841719aad2b1907f6c2d72171dfd9775367f042cd`  
		Last Modified: Tue, 01 Dec 2026 18:34:57 GMT  
		Size: 25.1 KB (25099 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261127-alpine` - linux; arm variant v6

```console
$ docker pull golang@sha256:51a20ca2ca6570c746fdd6a847860c9398d2e2a0b5469b50af52d6a79c6f99ae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.3 MB (109320804 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b25b83184cc30cab413f05c876647bd937488fb0b381b4ff318caed918df79e0`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 18:30:59 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 01 Dec 2026 18:32:42 GMT
ENV GOTOOLCHAIN=local
# Tue, 01 Dec 2026 18:32:42 GMT
ENV GOPATH=/go
# Tue, 01 Dec 2026 18:32:42 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:32:42 GMT
COPY /target/ / # buildkit
# Tue, 01 Dec 2026 18:32:46 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 01 Dec 2026 18:32:46 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85f8ae564bafcdb786cf4bf10664de236e567d04d5884f33b0b1e7ee99e7433f`  
		Last Modified: Tue, 01 Dec 2026 18:32:59 GMT  
		Size: 245.6 KB (245576 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a17c69f40aef2882c20141dc56b8042cef566f8ef7517da3574e5bde3b138c46`  
		Last Modified: Tue, 01 Dec 2026 18:33:02 GMT  
		Size: 105.5 MB (105516668 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d05a3966bda7e28f22dbce8a18de0021db273cd2f9bb86bf9e609024a3239be3`  
		Last Modified: Tue, 01 Dec 2026 18:32:59 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261127-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:074e424ebb838266d381f6f0dcf982d27819b00788cec8971639fc1db5246f95
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.0 KB (25012 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab09aba76434bd4ed49c264ff30b5ea47daf984e9b6b00ffba46fe9ad49d5541`

```dockerfile
```

-	Layers:
	-	`sha256:4a512abef1522ccac87cd8333c9c50f78f5494ece4988fe8851f4a9260482bee`  
		Last Modified: Tue, 01 Dec 2026 18:32:59 GMT  
		Size: 25.0 KB (25012 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261127-alpine` - linux; arm variant v7

```console
$ docker pull golang@sha256:31fe15407edb8f806bc3bff1febe25f9f296a138d7d0a25cae76cfcc83f13e1f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.7 MB (108673457 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:27d32bd7cb3ff6cd329c739f14796b2f64ddb28cc5e6e4415fecb4e03c029095`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 18:33:36 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 01 Dec 2026 18:35:19 GMT
ENV GOTOOLCHAIN=local
# Tue, 01 Dec 2026 18:35:19 GMT
ENV GOPATH=/go
# Tue, 01 Dec 2026 18:35:19 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:35:19 GMT
COPY /target/ / # buildkit
# Tue, 01 Dec 2026 18:35:23 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 01 Dec 2026 18:35:23 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33b3619c281b62f3b48470dc5c3fdfae41700e864c6f2e97f04f8238a592f299`  
		Last Modified: Tue, 01 Dec 2026 18:35:39 GMT  
		Size: 244.5 KB (244528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e376dc9981f22e39b7af8a34a5c278d0215a274112276ebedd9bb2ecfeb335a`  
		Last Modified: Tue, 01 Dec 2026 18:35:30 GMT  
		Size: 105.2 MB (105161038 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b8e62acab232311667432976321bce0c767165426cfc54fae7ed3ca711cfaf8`  
		Last Modified: Tue, 01 Dec 2026 18:35:39 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261127-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:d0245b08c5c17f9f36c352eca3a0536c15e93631fe103c2301315db439d326ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **202.2 KB (202184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ffcc7e18767e3f5f04f47fc397aadd0633498b2d13032ae84972a98d3028f8ae`

```dockerfile
```

-	Layers:
	-	`sha256:76d47e6a88733846372032fee6ab0623cb434ec35c9eea7fbfad0897e1ceeb0c`  
		Last Modified: Tue, 01 Dec 2026 18:35:39 GMT  
		Size: 177.0 KB (176957 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:13860dfce6976420d69d069767f459bf6fdf0b25d266bc4ea54eba3f4a051880`  
		Last Modified: Tue, 01 Dec 2026 18:35:39 GMT  
		Size: 25.2 KB (25227 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261127-alpine` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:ebf79684374668476ecc047ce753464a4b8a62839703e9dbf5276e5dd8a3d92f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.1 MB (108113183 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f338ee7dad23952add5fef36b8a29bd516bac6eb060260d7a901be2b64b153a`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 18:33:59 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 01 Dec 2026 18:35:09 GMT
ENV GOTOOLCHAIN=local
# Tue, 01 Dec 2026 18:35:09 GMT
ENV GOPATH=/go
# Tue, 01 Dec 2026 18:35:09 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:35:09 GMT
COPY /target/ / # buildkit
# Tue, 01 Dec 2026 18:35:12 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 01 Dec 2026 18:35:12 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2a8c710f4b7279022d07726d1f032eabbdc5a332d08bd38b393f3aba482cd2b`  
		Last Modified: Tue, 01 Dec 2026 18:35:28 GMT  
		Size: 246.9 KB (246934 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30a374968284194a2b3619fa757ff215a0c121811470e4abef41dbde8b5fd1bf`  
		Last Modified: Tue, 01 Dec 2026 18:34:51 GMT  
		Size: 103.7 MB (103675496 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fcf7e112cc076fc1af16aa2a8ea3cfae05c605724c0211525dbf328076995da`  
		Last Modified: Tue, 01 Dec 2026 18:35:28 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261127-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:0c752786f3b985baf8cc835e870b537b5e54f5c3af74c9c235a850dd10dc29b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **202.3 KB (202254 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4d93bd38b4c85089a2b7d993f640a5a4c69f5cdcdf0625b656e224deb5ce862`

```dockerfile
```

-	Layers:
	-	`sha256:f8418bbb63449fa2f59f78afbb8118e7eccb65ff26f590074fabd649be2d83c0`  
		Last Modified: Tue, 01 Dec 2026 18:35:28 GMT  
		Size: 177.0 KB (176995 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:946b833cc355ab40504def71d8883951df4aa920a9bc6a7d7d704cf337e466c1`  
		Last Modified: Tue, 01 Dec 2026 18:35:28 GMT  
		Size: 25.3 KB (25259 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261127-alpine` - linux; 386

```console
$ docker pull golang@sha256:0e382dce0522f85c3cc2901e28807e7539ce101562cea47b930bb08311ddbff7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **111.1 MB (111074640 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:599321a593f1d0bf8e5c6d12dac1eb3c83564e8972307868a13c5e1368d7622c`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:36 GMT
ADD alpine-minirootfs-3.24.4-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:36 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 18:35:29 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 01 Dec 2026 18:34:47 GMT
ENV GOTOOLCHAIN=local
# Tue, 01 Dec 2026 18:34:47 GMT
ENV GOPATH=/go
# Tue, 01 Dec 2026 18:34:47 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:34:47 GMT
COPY /target/ / # buildkit
# Tue, 01 Dec 2026 18:37:08 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 01 Dec 2026 18:37:08 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:06411751d8457a2918efa7465118355ef368f933fb66e52d872db258f1e92e7e`  
		Last Modified: Thu, 05 Nov 2026 18:00:44 GMT  
		Size: 3.7 MB (3680361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:792bb89d3c88732cfc038a65daa9575822493661c8ae9c78d5007bec7e9a2e60`  
		Last Modified: Tue, 01 Dec 2026 18:37:15 GMT  
		Size: 245.0 KB (245003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f020dc9b04d22c43b5e4961c260f2301eedc09ed6da33aacc9936a1b322ccc3d`  
		Last Modified: Tue, 01 Dec 2026 18:35:19 GMT  
		Size: 107.1 MB (107149118 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32caedc4c6034117b8be081fadc32e63f2e3aeac222e473345951443638a05c1`  
		Last Modified: Tue, 01 Dec 2026 18:37:15 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261127-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:123c4d60c7a24d8c96aeeb481dc2afa4a71d16156f3d00dbc165de0a918adce2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **202.6 KB (202602 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8fe9e6a72ee5d2443300ff29734aed642a406ae84538bc7cd729cfe4b55778e`

```dockerfile
```

-	Layers:
	-	`sha256:472ae53464460df3ee9bcaea85f0032b6bc3d1df65be87721e06aa01da12b73b`  
		Last Modified: Tue, 01 Dec 2026 18:37:15 GMT  
		Size: 177.5 KB (177546 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2e8fd89d35494d4fb30628abfcd624ad5541e374660cdf11cce5ebff91175e8e`  
		Last Modified: Tue, 01 Dec 2026 18:37:15 GMT  
		Size: 25.1 KB (25056 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261127-alpine` - linux; ppc64le

```console
$ docker pull golang@sha256:3de3fc98f4e06dea01f8a81393018abcb1f54edd5612332771ef7a01021b4a8a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.8 MB (109816036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff66e71f47e69ef4104cd86d6162167d2c09b647f72425001eefac4c03e3571c`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 18:39:04 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 01 Dec 2026 18:34:24 GMT
ENV GOTOOLCHAIN=local
# Tue, 01 Dec 2026 18:34:24 GMT
ENV GOPATH=/go
# Tue, 01 Dec 2026 18:34:24 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:34:24 GMT
COPY /target/ / # buildkit
# Tue, 01 Dec 2026 18:39:09 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 01 Dec 2026 18:39:11 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:115ec285a491637d1e31a044146b4815850167bed11e44813862e84e897cd31d`  
		Last Modified: Tue, 01 Dec 2026 18:39:32 GMT  
		Size: 247.4 KB (247366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0076ab471dc7a4958be0364c7a3b0a65d6a9a4fc11ef514bedabee4f7f3a436`  
		Last Modified: Tue, 01 Dec 2026 18:36:02 GMT  
		Size: 105.7 MB (105746591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b98ad2d5a273fec9f9eb3143bb10ee3f4deb00106673b314978c898d1705a782`  
		Last Modified: Tue, 01 Dec 2026 18:39:32 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261127-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:1553446f5b45e6d3f1a2af2e3183b998cab91dc06a2fc9537d673b8cc31cda03
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **202.0 KB (201973 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85a6f1d56ada3f921cdaf6357adb4f7b85db338fbae7b2b96c48825d49a9f51c`

```dockerfile
```

-	Layers:
	-	`sha256:a4050f2294c7b2bc62636bc267a6b947032b8a36f71e229f83fd47c2ee3eb1b9`  
		Last Modified: Tue, 01 Dec 2026 18:39:32 GMT  
		Size: 177.0 KB (176990 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:93bcbc69ca87d05d5ac28be58831fa4b2ae08a31d26d73d387e2b58c108151e3`  
		Last Modified: Tue, 01 Dec 2026 18:39:32 GMT  
		Size: 25.0 KB (24983 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261127-alpine` - linux; riscv64

```console
$ docker pull golang@sha256:79cab07de29aaf2d1b0a917844280c5a011f39825df00da4282fb0122e16a228
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.5 MB (109472302 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40aa3f60368a5fc68f2dd84df5461c7e0ed5146363e6a10bcc619cc1bfb11728`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Sat, 28 Nov 2026 16:26:37 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Thu, 03 Dec 2026 07:09:38 GMT
ENV GOTOOLCHAIN=local
# Thu, 03 Dec 2026 07:09:38 GMT
ENV GOPATH=/go
# Thu, 03 Dec 2026 07:09:38 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 03 Dec 2026 07:09:38 GMT
COPY /target/ / # buildkit
# Thu, 03 Dec 2026 07:51:51 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Thu, 03 Dec 2026 07:51:52 GMT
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
	-	`sha256:a5d48f4d57bfc675b1d3cc8628ad1f12f431a76ff0094a8455c890bb337c39cf`  
		Last Modified: Thu, 03 Dec 2026 07:17:21 GMT  
		Size: 105.6 MB (105646655 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:603fe311c334e482ff95b61524f89be51f80e1b92e30618abdab2be61ce8c193`  
		Last Modified: Thu, 03 Dec 2026 07:53:27 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261127-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:083b27a5e1dd4e6af6bb9001b89c0be904c89648316d5b1643366a629af58c60
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **202.1 KB (202143 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8c8923b7b7f903fc5eb9422ba63b38e37d7acb1d3b878f0ca1241070b5b8287`

```dockerfile
```

-	Layers:
	-	`sha256:4c028e48d7a32e6061a0945b1634142a5e1e3f5e2e42cd189f712afb0ed51690`  
		Last Modified: Thu, 03 Dec 2026 07:53:27 GMT  
		Size: 177.0 KB (176986 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:43956f990d8b3892d2ee195b1dbeddb897a25aa0b63c19601ff912af1ba36892`  
		Last Modified: Thu, 03 Dec 2026 07:53:27 GMT  
		Size: 25.2 KB (25157 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261127-alpine` - linux; s390x

```console
$ docker pull golang@sha256:e49de991e21621f706facb4798ce464a08ddafa706be366ec6fb84c813c7c8dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.1 MB (112059454 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf301db563f6cae2c2f5fd635e52ab3c0de77f3612e5d427f9b2671940faff92`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 18:34:15 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 01 Dec 2026 18:34:11 GMT
ENV GOTOOLCHAIN=local
# Tue, 01 Dec 2026 18:34:11 GMT
ENV GOPATH=/go
# Tue, 01 Dec 2026 18:34:11 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:34:11 GMT
COPY /target/ / # buildkit
# Tue, 01 Dec 2026 18:34:18 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 01 Dec 2026 18:34:18 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08f9e872f2fab2cea6cf069b4af1d2ecaf29413676ac31e474ee39bc06437742`  
		Last Modified: Tue, 01 Dec 2026 18:34:41 GMT  
		Size: 245.6 KB (245581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cc59f4b0479ddd1a3f4d4baad4e4076689b0bdac98e5310098f90e4bb19223c`  
		Last Modified: Tue, 01 Dec 2026 18:34:05 GMT  
		Size: 108.1 MB (108093044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1919bac63f7950175032b07d108596646ab1fe9cfdda71f72d6a18b2aa8ba80`  
		Last Modified: Tue, 01 Dec 2026 18:34:33 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261127-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:b01d2dc51cf2fef3929e87b598feec8aaa35dc8cf1cfd995c78e929d5c7c4575
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **201.9 KB (201862 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ebfca108d7f0beca0d085ca33da91cd60a10cb97205421a013c31ebada5666ef`

```dockerfile
```

-	Layers:
	-	`sha256:bd4d4f729775935c5fd448f08486cb640e5710f7652c334a5a7121632ce92044`  
		Last Modified: Tue, 01 Dec 2026 18:34:41 GMT  
		Size: 176.9 KB (176938 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:499a0b99a8bf38e16df71c4ee7b798bcd95d6bc3950c228abdb63a958a7534f8`  
		Last Modified: Tue, 01 Dec 2026 18:34:41 GMT  
		Size: 24.9 KB (24924 bytes)  
		MIME: application/vnd.in-toto+json
