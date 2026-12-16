## `buildpack-deps:noble-curl`

```console
$ docker pull buildpack-deps@sha256:b4cadf5704ec2a2b31187ecf45b74b968ac3bc3eb673e4579dea385d51992201
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `buildpack-deps:noble-curl` - linux; amd64

```console
$ docker pull buildpack-deps@sha256:cc27d29832d3944169129fa80d00825b0edd49bd00fcc9fe6d3d11f20c5d527d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **43.4 MB (43372277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45c794613ed57956776ddf3b823c3aad11142c431306d3800b11598f92f6027d`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:39 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7246c16c34d6790f52fcf4dd055b649c2c0ffe8034db8663e8dcab0747ac24c2`  
		Last Modified: Wed, 16 Dec 2026 02:25:46 GMT  
		Size: 13.6 MB (13576452 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:33227f01d2d0b8683e3efd8fd7d73b66883cbf25c207f42fe56f055c2f68d34d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2617659 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c66a1247f800d0958df8a7c939420c866f84ea4e24a87533521c3ff79e289811`

```dockerfile
```

-	Layers:
	-	`sha256:0e3334399679aeb13f612f5dda0273e363080b958177a34252483f9b2d3ebbb4`  
		Last Modified: Wed, 16 Dec 2026 02:25:46 GMT  
		Size: 2.6 MB (2610743 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:abedd43a0877095cdaaf838b820ead5e7a6b2a2f7380873641b44009ef508201`  
		Last Modified: Wed, 16 Dec 2026 02:25:46 GMT  
		Size: 6.9 KB (6916 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble-curl` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:7aab3699ad579723d6b91e0d6868a0c62a56b4f38b8532ca1ab1fa7a3606c9cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **41.5 MB (41453502 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a950daceb98ab3b4b1a3aea0b275ae649c8000d30f43567833f4b1c0560695c6`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:44 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:44 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:44 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:55ff284776ed33939aec579ef2257a7d9c01246a36cdef404d05968a4321b9f9 in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:03:27 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:a5f4fbdb07cec181614c08c5939ab11cdc41a397e9b6a97bb11b8d6f11b40231`  
		Last Modified: Mon, 23 Nov 2026 11:43:41 GMT  
		Size: 26.9 MB (26926085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c699d0751bcd1f37b78e9320eba1a8f99fc28f0f34a3435198c89826dc8cb43`  
		Last Modified: Wed, 02 Dec 2026 05:03:35 GMT  
		Size: 14.5 MB (14527417 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:3c1b0f82c22cb149dfaf9f5cd627b808e06774d7c4d40654ee789c9d7c23e9b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2595774 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c063decd2de0f35f13542bd6d9a945349cff36239486eae776321f26b6f2d024`

```dockerfile
```

-	Layers:
	-	`sha256:fac7c01005d45a65a3d78edf96d5d971eeb2d7183f52ac4b72c956bf5b3c5c39`  
		Last Modified: Wed, 02 Dec 2026 05:03:35 GMT  
		Size: 2.6 MB (2588794 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5b6bba4e520ce2d181a7df51065ed5ae4f930642321f9eff70b905aba9365749`  
		Last Modified: Wed, 02 Dec 2026 05:03:34 GMT  
		Size: 7.0 KB (6980 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble-curl` - linux; arm64 variant v8

```console
$ docker pull buildpack-deps@sha256:9daf664008c9cbe9708370983088e89ab44f3f01a9c3dbc3d695236710cdcbfb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **42.4 MB (42387229 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c1e74765907b2ee7d735b8107748d77babee99f9a93797b4f034cb52d7a3324d`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:27:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a3d1b47030cfcaf3b35c23f3b3c3b8efa7fc61ab47fde711f84123ebb9e9138`  
		Last Modified: Wed, 16 Dec 2026 02:27:09 GMT  
		Size: 13.4 MB (13419513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:f8b632dee57384f666082b8e4517ce985b352d440e91ac4522ab33634c050aa2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2618797 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8302333fc6eb157e16a3affba3d240581ffa65f913c743a236ce75fb5b10346b`

```dockerfile
```

-	Layers:
	-	`sha256:59a0de30b782565866b3fd4c6e1fc45e6ef3ec5ed63a04d8fe0efeaff7c333a9`  
		Last Modified: Wed, 16 Dec 2026 02:27:09 GMT  
		Size: 2.6 MB (2611801 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6ba68f4a0069743c06420e78ea192dcad834399eee8e116424aec3a39f47f1ed`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 7.0 KB (6996 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble-curl` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:8ded7f0800a52ee433410a2e735e217a80dd3628dfbd068f39c45202bad1ad13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.3 MB (50320183 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:167f868514af2d42ba72610a5734b1010bb8d72679891e85c05ddce16c2db7d7`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:58 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:58 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:58 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:30:02 GMT
ADD file:1a076e2544e1837892fbd5041fd01422247d88e9d21fdc317453fa0aa494c7b4 in / 
# Mon, 14 Dec 2026 21:30:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:59:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa3dcfb74a930e178fc5367196efc3a65b928b5abc4f11000c3b020e47cf7cc9`  
		Last Modified: Wed, 16 Dec 2026 03:59:15 GMT  
		Size: 15.9 MB (15909410 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:91d09b16e925bf1cb3f2137057a4f941c4e27ae11006e024787603d92cd86a4a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2622310 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db34918c5c6ca6d7213a2ff99d6a6efbc82f38b96eed08c056c136802a153307`

```dockerfile
```

-	Layers:
	-	`sha256:f1746fe9989d4738e1bd371c900ba907cc691fcb4bc4e54293f4ff7c7f5a514a`  
		Last Modified: Wed, 16 Dec 2026 03:59:15 GMT  
		Size: 2.6 MB (2615362 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f66a8058f968abd738e04e510a9df57dc4d85fb51a162e6bce32541e18b2ade6`  
		Last Modified: Wed, 16 Dec 2026 03:59:14 GMT  
		Size: 6.9 KB (6948 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble-curl` - linux; riscv64

```console
$ docker pull buildpack-deps@sha256:ca3c87dd86c28d7aba725eb19467b1a68ce2470774e3fa0dc8f5a16d7ec861f8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.5 MB (47527658 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f975a64d749945a648acb62acee59a76f4961256f74e3fd567be0372458564cc`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 23 Nov 2026 11:30:50 GMT
ARG RELEASE
# Mon, 23 Nov 2026 11:30:51 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 11:30:52 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 11:32:07 GMT
ADD file:11a713a9a797cb86ad3a489100570c594d5ae65bd079a39c4262452c2738d5ad in / 
# Mon, 23 Nov 2026 11:32:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:24:22 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:450670351b749817ae0d0fc4a71f3efa133c8758ea1c400977f650e624e03b81`  
		Last Modified: Mon, 23 Nov 2026 11:43:57 GMT  
		Size: 31.1 MB (31076243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68288d0e828d0df8b973dc0d2c9224435a821c307746fa35628bb315b761fddb`  
		Last Modified: Fri, 04 Dec 2026 03:25:46 GMT  
		Size: 16.5 MB (16451415 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:28e5e7416818e21c9f6ab99b03f42d4e68ee6caa2a2a03a08bd07da64981f575
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2587337 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:36d025c42d27b5116d608261c3261260312c21c8eac6d684183d4dd58d4781cf`

```dockerfile
```

-	Layers:
	-	`sha256:272559a1a8de4d5b60d276e966cd59d245f028010b88a8103cdcdd24bdc0baf5`  
		Last Modified: Fri, 04 Dec 2026 03:25:44 GMT  
		Size: 2.6 MB (2580389 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d707c5cbef8b8db3fd306bc72e24d68c859f4f5fb7c2d6894b6daea0cd233918`  
		Last Modified: Fri, 04 Dec 2026 03:25:43 GMT  
		Size: 6.9 KB (6948 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble-curl` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:a52711667a36b3d5e2f9f4e1b5bf36302da167b910a2ddad75465421e03fd319
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.9 MB (44857382 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d33dad3d21fa39a8d702720df284396fdb35c653ddadf221ff18b05d4a36677`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:07 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:07 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:07 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:09 GMT
ADD file:4198cadc0aa3ea3f6da34cb1919b5e5f3aaf6227c882e1d1e3f2bf15c2072b2c in / 
# Mon, 14 Dec 2026 21:29:09 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:00:05 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:1e5924416e3d6418aa61b94586232b9243ecd0ea7be131e393a40da32712ed66`  
		Last Modified: Mon, 14 Dec 2026 22:16:31 GMT  
		Size: 30.0 MB (29977171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:47040b5899fea82dbcdf2e929259d6456bcf8405a26a0fe0a7ac98e3181ef6b4`  
		Last Modified: Wed, 16 Dec 2026 04:00:16 GMT  
		Size: 14.9 MB (14880211 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:f1755a2f53754f6744e97ec00d6b948676da33a0bb3cfe807070949495465601
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2620484 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a3c1eef43ae922b89bfc5a8e8fd0c1f9d3c4b5afc5231453c08b60111d80542`

```dockerfile
```

-	Layers:
	-	`sha256:2a853f7567c9156bff1a779614c778219549d19f2459cdb50d958b3e40614629`  
		Last Modified: Wed, 16 Dec 2026 04:00:16 GMT  
		Size: 2.6 MB (2613568 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:88440d20b08bf54e4280895d18647ac599b905f59407077902abe7435ee02030`  
		Last Modified: Wed, 16 Dec 2026 04:00:16 GMT  
		Size: 6.9 KB (6916 bytes)  
		MIME: application/vnd.in-toto+json
