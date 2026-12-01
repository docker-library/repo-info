## `golang:tip-alpine3.23`

```console
$ docker pull golang@sha256:d7bc60f2ee5148e4c753bb1fb02eedc9df20c4b104305dc4102efa4fd12509fc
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

### `golang:tip-alpine3.23` - linux; amd64

```console
$ docker pull golang@sha256:afa7849dc24d62d841d158170cc6a5cf7308bc0b753bb6339f3575f10e4c1a95
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **113.5 MB (113520498 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4657ed353e62ca505e7b0888de9d25440b3d5dcd61ae4bac8dd9a986890b3d57`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 18:34:31 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 01 Dec 2026 18:33:53 GMT
ENV GOTOOLCHAIN=local
# Tue, 01 Dec 2026 18:33:53 GMT
ENV GOPATH=/go
# Tue, 01 Dec 2026 18:33:53 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:33:53 GMT
COPY /target/ / # buildkit
# Tue, 01 Dec 2026 18:35:53 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 01 Dec 2026 18:35:53 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:550bc5e92f873c19b3902847eb91235daae3764371b98973bfdaf73d7ac9e6a5`  
		Last Modified: Tue, 01 Dec 2026 18:35:59 GMT  
		Size: 244.5 KB (244451 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e43f7386e8a2dc60dc80af9ed5c2b78f0f177d267fad9f68bb3ca4c7678cb38b`  
		Last Modified: Tue, 01 Dec 2026 18:34:24 GMT  
		Size: 109.4 MB (109423300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b16455dcaab67be22db220c03177545087239b4abb6a8674b261cb9bc79fd17`  
		Last Modified: Tue, 01 Dec 2026 18:35:59 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.23` - unknown; unknown

```console
$ docker pull golang@sha256:194342fd526fa08b4d26ea1bf060e470a22623ea0860e0ed45b7cec9bc416585
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **201.4 KB (201432 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2032a7e7c14c4ee0462e9d7a290defdbadb7049be3e4e857ac34f572dffcf41`

```dockerfile
```

-	Layers:
	-	`sha256:1777097ee7c5889453287e18521e141e2ee41fab2dda3748e2eb6841edc6567a`  
		Last Modified: Tue, 01 Dec 2026 18:35:59 GMT  
		Size: 177.0 KB (176963 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:383396e0649e361f24b4eb9eec5068a2d39ab796898ac2441bde0067fe29fc80`  
		Last Modified: Tue, 01 Dec 2026 18:35:59 GMT  
		Size: 24.5 KB (24469 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.23` - linux; arm variant v6

```console
$ docker pull golang@sha256:39d7b8a0b0c180f55c41d605c00948e623b829ba0c3acf8d5f941fe844e3eaf3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.3 MB (109320659 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fcf35844525986b3e2de5676121ffae2d2cdcadbc038c34efbf20dd0489fdd9`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 18:32:35 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 01 Dec 2026 18:34:16 GMT
ENV GOTOOLCHAIN=local
# Tue, 01 Dec 2026 18:34:16 GMT
ENV GOPATH=/go
# Tue, 01 Dec 2026 18:34:16 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:34:16 GMT
COPY /target/ / # buildkit
# Tue, 01 Dec 2026 18:34:20 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 01 Dec 2026 18:34:20 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:b22a9f01e2b4344ccf6266372fb95f531c3368429fa307b63d5591463dce4ab6`  
		Last Modified: Thu, 05 Nov 2026 18:00:53 GMT  
		Size: 3.6 MB (3558251 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bd6b314098d8a3379ce22bee7f2d60f0ed356edcc9a16acfd4e95adc43ad346`  
		Last Modified: Tue, 01 Dec 2026 18:34:33 GMT  
		Size: 245.6 KB (245581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a17c69f40aef2882c20141dc56b8042cef566f8ef7517da3574e5bde3b138c46`  
		Last Modified: Tue, 01 Dec 2026 18:33:02 GMT  
		Size: 105.5 MB (105516668 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1919bac63f7950175032b07d108596646ab1fe9cfdda71f72d6a18b2aa8ba80`  
		Last Modified: Tue, 01 Dec 2026 18:34:33 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.23` - unknown; unknown

```console
$ docker pull golang@sha256:da59013110beffb99a7267f9cd22d785023c56279d3110ce711ffaedef651ad4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.4 KB (24366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ed647e7ee9b80c207aad071cfb110670f33b17d4125ed824fc0f5e1a33405f0f`

```dockerfile
```

-	Layers:
	-	`sha256:1e405965de80719879728973495a4f537f2e1c5f78370a88970724dc1a131151`  
		Last Modified: Tue, 01 Dec 2026 18:34:33 GMT  
		Size: 24.4 KB (24366 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.23` - linux; arm variant v7

```console
$ docker pull golang@sha256:ef74ea5bf2ae77e17fe9c1fb9049ae1265de78ba1ab5b96de08acd7b23c56865
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.7 MB (108672557 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4915ff8af9e62e67d1fb9062b97b501a37277912f67c93b1d758cb41a5ec7e9d`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:17 GMT
ADD alpine-minirootfs-3.23.8-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:17 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 18:33:41 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 01 Dec 2026 18:35:21 GMT
ENV GOTOOLCHAIN=local
# Tue, 01 Dec 2026 18:35:21 GMT
ENV GOPATH=/go
# Tue, 01 Dec 2026 18:35:21 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:35:21 GMT
COPY /target/ / # buildkit
# Tue, 01 Dec 2026 18:35:24 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 01 Dec 2026 18:35:24 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:2715a345c82dd389382733a6d4282bdbb8950eed4bdb95c4a8e332b6b5d8adf5`  
		Last Modified: Thu, 05 Nov 2026 18:01:23 GMT  
		Size: 3.3 MB (3266828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9140e2f52f3461685451ffa820d671d2f5ad2b1689299c1eca904995e8ffa77e`  
		Last Modified: Tue, 01 Dec 2026 18:35:40 GMT  
		Size: 244.5 KB (244533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e376dc9981f22e39b7af8a34a5c278d0215a274112276ebedd9bb2ecfeb335a`  
		Last Modified: Tue, 01 Dec 2026 18:35:30 GMT  
		Size: 105.2 MB (105161038 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb8f323bdda7a3334c3d228de66185d15066c520131f91c3ca017c0cb1deda27`  
		Last Modified: Tue, 01 Dec 2026 18:35:40 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.23` - unknown; unknown

```console
$ docker pull golang@sha256:9a3c47b4527e9ef1eceddb0b8f7805061e705fbfec5d09b0096e263c4d9dcb44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.9 KB (200896 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea2492a5dd83a24b09af841b594eb495f8f775ec6340f69069170bfe05fa2a80`

```dockerfile
```

-	Layers:
	-	`sha256:de3823096a7c4c4f7ded64b336233ca8c5929c1e83e9472b464dea7294354856`  
		Last Modified: Tue, 01 Dec 2026 18:35:40 GMT  
		Size: 176.3 KB (176315 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6e2414ceef71cf7f5eba07566289e367fcc0aa9e160d8b456ce43a14ab1c0b72`  
		Last Modified: Tue, 01 Dec 2026 18:35:40 GMT  
		Size: 24.6 KB (24581 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.23` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:e9f3b5bf3d5d5192cf06a2552f724f2ee6a8d7fe18b4aff34cedd2c000254d68
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.1 MB (108112838 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48b40c5cce8ab665c59b4ee27a5e918df8dc7b8be4a83bf2d1c233ae63152dae`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 18:34:58 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 01 Dec 2026 18:34:18 GMT
ENV GOTOOLCHAIN=local
# Tue, 01 Dec 2026 18:34:18 GMT
ENV GOPATH=/go
# Tue, 01 Dec 2026 18:34:18 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:34:18 GMT
COPY /target/ / # buildkit
# Tue, 01 Dec 2026 18:36:11 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 01 Dec 2026 18:36:11 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a7cdc99e501e29ee2ebcf18ad0231a4a7fb5245cf466cc5ff8edf784f8cdf0a`  
		Last Modified: Tue, 01 Dec 2026 18:36:18 GMT  
		Size: 247.0 KB (246963 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30a374968284194a2b3619fa757ff215a0c121811470e4abef41dbde8b5fd1bf`  
		Last Modified: Tue, 01 Dec 2026 18:34:51 GMT  
		Size: 103.7 MB (103675496 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3816f186db1fdfaa2a013b96db7d393906bcd93175195f90a58427b4bd11962`  
		Last Modified: Tue, 01 Dec 2026 18:36:18 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.23` - unknown; unknown

```console
$ docker pull golang@sha256:1274b7b24c9834a913ad27c2134b54d43ce212f7b138fd74826678e875c1305d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.9 KB (200950 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d588faad54d7943d3daa61e2a9203a00eb6422d2955902fdd3abc4452dee96f`

```dockerfile
```

-	Layers:
	-	`sha256:c4d63420e64db7194ffe2a6bb88a87f85cef8c72ab928560075ee833827b3c90`  
		Last Modified: Tue, 01 Dec 2026 18:36:18 GMT  
		Size: 176.3 KB (176345 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:debbd50620b4525671d07c180a85c5ee66eb001bc91c600d9953430ad01cd06a`  
		Last Modified: Tue, 01 Dec 2026 18:36:18 GMT  
		Size: 24.6 KB (24605 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.23` - linux; 386

```console
$ docker pull golang@sha256:7bcd31c34f26b5b0a01a11541c9634efa5cced8943abd29fa8f0e419a43716e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **111.1 MB (111072875 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db06a02592987f6beb7861187f36adf01eb164b9bf4fb8b92f6392b7cdee0dbd`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:53 GMT
ADD alpine-minirootfs-3.23.8-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:53 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 18:36:00 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 01 Dec 2026 18:35:21 GMT
ENV GOTOOLCHAIN=local
# Tue, 01 Dec 2026 18:35:21 GMT
ENV GOPATH=/go
# Tue, 01 Dec 2026 18:35:21 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:35:21 GMT
COPY /target/ / # buildkit
# Tue, 01 Dec 2026 18:37:39 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 01 Dec 2026 18:37:39 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:f309c88c3cc61c27380090cef0250ee55a628e7b1f4670cb85c9621668452bc6`  
		Last Modified: Thu, 05 Nov 2026 18:00:59 GMT  
		Size: 3.7 MB (3678580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56f4dba8cbfcd3a6b56179937317765f637a7f42552c697c8ce15677f2f483d0`  
		Last Modified: Tue, 01 Dec 2026 18:37:45 GMT  
		Size: 245.0 KB (245018 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f020dc9b04d22c43b5e4961c260f2301eedc09ed6da33aacc9936a1b322ccc3d`  
		Last Modified: Tue, 01 Dec 2026 18:35:19 GMT  
		Size: 107.1 MB (107149118 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25f4adc687539be8122bce2c79b934b6352f09f33179e734406194f847d0e2f6`  
		Last Modified: Tue, 01 Dec 2026 18:37:45 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.23` - unknown; unknown

```console
$ docker pull golang@sha256:559895e4a70b3cd06c4764b28eefe599d8998459bd071cba9bf6c6a7deb50477
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **201.4 KB (201365 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d803555232076093d5339958080b463673378b61b0d223fa768dd9e4cfd6cef`

```dockerfile
```

-	Layers:
	-	`sha256:15b4caf592a58bc6a5f6acc19f91e0edfaba567f323d3f519bf8b9509d2e61b7`  
		Last Modified: Tue, 01 Dec 2026 18:37:45 GMT  
		Size: 176.9 KB (176930 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fdd5ff5c7a075b4669070410c9a044e434e7525ae53f2aa4e32dbe16243912f5`  
		Last Modified: Tue, 01 Dec 2026 18:37:45 GMT  
		Size: 24.4 KB (24435 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.23` - linux; ppc64le

```console
$ docker pull golang@sha256:d704a70133c2302e962292ea137b2cc2d863e86d51072706a75e5e56abaad50d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.8 MB (109813136 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b0eb3934574d6cb4a90a69855442d6d2400e3c04249779573eb10bfe804ae374`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:47 GMT
ADD alpine-minirootfs-3.23.8-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:47 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 18:39:03 GMT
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
# Tue, 01 Dec 2026 18:39:10 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:6f9768cc5f6423f8942751565e49e2e8feab6597d57ab26efd88d8959ad0f0f5`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3819006 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25dfabb19ab0a86574886cd312b7f501e8f788aa9ff27888e84cbaaa675697d3`  
		Last Modified: Tue, 01 Dec 2026 18:39:32 GMT  
		Size: 247.4 KB (247380 bytes)  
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

### `golang:tip-alpine3.23` - unknown; unknown

```console
$ docker pull golang@sha256:a397f00b80a4c89ab39b71b99457c9e771db9e6bfed03aa7d81cef305ae132b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.9 KB (200867 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79b5708139c09f6bee2b549f19538e40d6ffb4a03b3797da0aef56ba4b8ca38e`

```dockerfile
```

-	Layers:
	-	`sha256:d4f5faf77ed7e58f0455c4775f0aed0c71e9a777ca69a4aac82c6c5ee856e271`  
		Last Modified: Tue, 01 Dec 2026 18:39:32 GMT  
		Size: 176.4 KB (176352 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0051211aa89bf46e0358b0832a6f62e3c4c7f52ee65b678f90343398f9eccee7`  
		Last Modified: Tue, 01 Dec 2026 18:39:32 GMT  
		Size: 24.5 KB (24515 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.23` - linux; riscv64

```console
$ docker pull golang@sha256:aab110ec3e4a564e08dc32b26257c3f19642d8e60b22bf92099dd03aeaadf545
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **107.6 MB (107587273 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd5287201ad76995487a74d50c49e9b350ecc3f048297a52bfa7e67ddb329fbb`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Sun, 08 Nov 2026 12:36:05 GMT
ADD alpine-minirootfs-3.23.8-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:36:05 GMT
CMD ["/bin/sh"]
# Sat, 28 Nov 2026 17:06:16 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Sat, 28 Nov 2026 16:26:51 GMT
ENV GOTOOLCHAIN=local
# Sat, 28 Nov 2026 16:26:51 GMT
ENV GOPATH=/go
# Sat, 28 Nov 2026 16:26:51 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 28 Nov 2026 16:26:51 GMT
COPY /target/ / # buildkit
# Sat, 28 Nov 2026 17:06:32 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Sat, 28 Nov 2026 17:06:33 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:40d8941112ffcb85e567141e79f094eb8ab795e6e171c6548ddc812cd9b19486`  
		Last Modified: Sun, 08 Nov 2026 12:36:40 GMT  
		Size: 3.6 MB (3580129 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:279f71d80d6ab72ae36c5c53fd054488f0e49eb7d39b3bc9bf238803e15398f3`  
		Last Modified: Sat, 28 Nov 2026 17:07:55 GMT  
		Size: 244.9 KB (244863 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:188fa8d1aabbf63a5e58e5e298130630da22a31ab1113538eb3a0dcd093f07ae`  
		Last Modified: Sat, 28 Nov 2026 16:30:35 GMT  
		Size: 103.8 MB (103762123 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d7bce82d738f6e093122cac64f580975914c3a81277c4739d7034ae82055e18`  
		Last Modified: Sat, 28 Nov 2026 17:07:55 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.23` - unknown; unknown

```console
$ docker pull golang@sha256:ff144c2770d64a09394bf88704d82608f344881669205ff7d4e99db8d2ffab08
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.9 KB (200862 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:957f3f887ad01ed33edb05fff886961bd04a95d7438e7e4a3e948b808fdead3e`

```dockerfile
```

-	Layers:
	-	`sha256:a175280490761c05170a852175d45356d3970e3727f6d985e1e8b062191c84eb`  
		Last Modified: Sat, 28 Nov 2026 17:07:55 GMT  
		Size: 176.3 KB (176348 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4ea8e489a78bfe4b070ec4e9ca2df7cf0788eaa271cf827f0d18d3175ffbe0dd`  
		Last Modified: Sat, 28 Nov 2026 17:07:55 GMT  
		Size: 24.5 KB (24514 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.23` - linux; s390x

```console
$ docker pull golang@sha256:0d0fa739b650cdd3f4b95cbac62085936659150fb09eef2a13b9f40c848d2ccd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.1 MB (112057125 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2286fe00194041e81a85af719952ff27fd0aff50390c384bf63449184c3e91c`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:40 GMT
ADD alpine-minirootfs-3.23.8-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:40 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 18:34:10 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 01 Dec 2026 18:34:11 GMT
ENV GOTOOLCHAIN=local
# Tue, 01 Dec 2026 18:34:11 GMT
ENV GOPATH=/go
# Tue, 01 Dec 2026 18:34:11 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:34:11 GMT
COPY /target/ / # buildkit
# Tue, 01 Dec 2026 18:34:13 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 01 Dec 2026 18:34:13 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:f31bb69faaf3a010059c4f255f2a9e2738683be277999f627a4cd72325be9271`  
		Last Modified: Thu, 05 Nov 2026 17:59:50 GMT  
		Size: 3.7 MB (3718347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e58ac39480450a58effcbff83d9a6d9b8d68901a310757ed148f6de3a75fb02`  
		Last Modified: Tue, 01 Dec 2026 18:34:42 GMT  
		Size: 245.6 KB (245576 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cc59f4b0479ddd1a3f4d4baad4e4076689b0bdac98e5310098f90e4bb19223c`  
		Last Modified: Tue, 01 Dec 2026 18:34:05 GMT  
		Size: 108.1 MB (108093044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eba5bf20849f434dc9f2ff83971204b48a11bbc689d07fe02aa1243279a8ae7a`  
		Last Modified: Tue, 01 Dec 2026 18:34:42 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.23` - unknown; unknown

```console
$ docker pull golang@sha256:41cd97da8cfb2c5421594cfb870d1408feada27ddfbb64f0eef7a362cea2a662
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.8 KB (200781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4379a52412b97467ec21f0d4ae74c25805557b33b8513cd65e00d84948c540e4`

```dockerfile
```

-	Layers:
	-	`sha256:9fd24bc87c0d7632860920ce325e6368be00b6b4f75ddb306e407bfdcb296d86`  
		Last Modified: Tue, 01 Dec 2026 18:34:42 GMT  
		Size: 176.3 KB (176312 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:17a05a1fff3f6a77c8532bb232680644ba188c8d17ae75d38bdac2caca318073`  
		Last Modified: Tue, 01 Dec 2026 18:34:42 GMT  
		Size: 24.5 KB (24469 bytes)  
		MIME: application/vnd.in-toto+json
