## `buildpack-deps:jammy-curl`

```console
$ docker pull buildpack-deps@sha256:118d2c27a53f1e4d4e7b5404618c0fcd6bc3c92714a0b2a0a642d1baa86efc80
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

### `buildpack-deps:jammy-curl` - linux; amd64

```console
$ docker pull buildpack-deps@sha256:2f2d9464994fd94eaa9d2f350a45cbf7aaf17885420d8ff82d04395396bb705b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.9 MB (36926912 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f1750ea888d6904d3574e106c11d9af5e4a26cced01de8603f9fd2986fa3fb22`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:31 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d8d993b842210e98a809dcdd0407dd60267560e060849e737c1d6737254128c`  
		Last Modified: Wed, 16 Dec 2026 02:25:38 GMT  
		Size: 7.0 MB (7049704 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:77cb8feb619b7676005fcd1da784799dfb394c9bf68eb844aaf5591c1b62933a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3218379 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3560561d07cfb1086b48e89c4777f6c1d561aa7fa0bbe7731cd006872d19d3cc`

```dockerfile
```

-	Layers:
	-	`sha256:c6bccc8ffde7b60e16e4f9480ea132e3cead9950e68f26eb644780cd29fb1c12`  
		Last Modified: Wed, 16 Dec 2026 02:25:38 GMT  
		Size: 3.2 MB (3211498 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a1402623c0bb5868c195a6e327002bdeaeb3ae2a80c611bd291789516afd571c`  
		Last Modified: Wed, 16 Dec 2026 02:25:38 GMT  
		Size: 6.9 KB (6881 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:jammy-curl` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:a30993036626a4051cfb2edd4ee2097ca3b475787d2cf7444474455d19c900f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.9 MB (33934820 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65fd79f6b0727d65237ae35ca4ac3b641248f624ebac802e61da488eeef382a9`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:00 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:00 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:00 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:03 GMT
ADD file:c3e76d47cdf0731070aabd70977b22b95be278a49017c519065084612e8c4d41 in / 
# Mon, 14 Dec 2026 20:15:04 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:36:23 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:1c713bb9af5e0b2b43d4a5e7f3d1ce38fa8088b249dee3a52de9fb19818a61e4`  
		Last Modified: Mon, 14 Dec 2026 21:35:45 GMT  
		Size: 27.0 MB (26984503 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bd641fcecfdb77e63b3f4697509945802df417ba6ddc8c0f9b0f2c059989f8f`  
		Last Modified: Wed, 16 Dec 2026 02:36:30 GMT  
		Size: 7.0 MB (6950317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:22af5772e0fcc8c94ce0acaefad9ef4e026f32166acc76294ad2dc30ef6e2ae7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3220750 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:edecab6a423d7ce44eb3e84a341254e51501917e73cb57477247b66f7f3b165f`

```dockerfile
```

-	Layers:
	-	`sha256:436118c223f90f79dd64511821228475427bbb0f702e3215796e75a239590af0`  
		Last Modified: Wed, 16 Dec 2026 02:36:30 GMT  
		Size: 3.2 MB (3213805 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3aa0ec65501d9413546d80e49994a984fe27d99104b0b793a007acc2d1d819a5`  
		Last Modified: Wed, 16 Dec 2026 02:36:30 GMT  
		Size: 6.9 KB (6945 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:jammy-curl` - linux; arm64 variant v8

```console
$ docker pull buildpack-deps@sha256:c792ef067afa7aed686eafb7d7ff9377c8c1c95fd2ea203d5a71d3bceba0e3c3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **34.8 MB (34817998 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e0dbf79690f4c08c98d0abccdc79e1b6cc01ca32be519ff80581e2df7722704`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:25 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa1b209c09818844fed1bb03d4b9e524d104a471d16fd82f0ba2a85998a72ceb`  
		Last Modified: Wed, 16 Dec 2026 02:26:33 GMT  
		Size: 7.0 MB (7007631 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:3cfb0da56f33cc62c9ee014569ab627c64795e4cbe48b7dac48ac0c68415ebac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3218725 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f72b7326a00d9569b10eac0173183b9ab5ac10c0d750f590da9f8ae2444aa3b0`

```dockerfile
```

-	Layers:
	-	`sha256:9d28818ef5b8bae26f85625fdade2d80785bffee7d85373d8fb6bbc9ce00fb25`  
		Last Modified: Wed, 16 Dec 2026 02:26:33 GMT  
		Size: 3.2 MB (3211765 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0034401761980ab29791eab74dc68c3893dea20491b7ae585928f1fe5599b617`  
		Last Modified: Wed, 16 Dec 2026 02:26:32 GMT  
		Size: 7.0 KB (6960 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:jammy-curl` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:9a6a00b266fdc79a970324cb3f7f91e24ede6037599d813ab6bf1c6f5608502d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **43.0 MB (42955326 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c4e88091bf2c14e3c2cbb5f217f784bbfae9d2afeb7840e241137c180f5aa483`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:39 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:39 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:39 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:43 GMT
ADD file:87562c41e387d4c355f17dfe8b0ac1ddb9b377157df8e07aec931860a6295db8 in / 
# Mon, 14 Dec 2026 20:15:43 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:58:35 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d77e526f27167d6b060b29323c6428cc8d64c206d5b9b1c9b84be8492cc8c3f8`  
		Last Modified: Mon, 14 Dec 2026 21:35:52 GMT  
		Size: 34.8 MB (34830993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:486ddfe0d351f2fa4ae4d8cbf37a7938cb1a3ca27860177f01ab1e4fb1884d32`  
		Last Modified: Wed, 16 Dec 2026 03:58:48 GMT  
		Size: 8.1 MB (8124333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:395d2b8df5c0f3a1199c91a6e1238b13d8d2fefb03605cf8a5bbb2005951b109
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3223047 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07a6d8b1b62b31a656cf4a59b1198a3c80ea9931b2cfc7be3d91872222fd96e8`

```dockerfile
```

-	Layers:
	-	`sha256:a57019720957c79495ee83f45f9674f851e009d5246eae0259b166a933f7a357`  
		Last Modified: Wed, 16 Dec 2026 03:58:48 GMT  
		Size: 3.2 MB (3216134 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8bf4c99a8e8fca698ddcc1931ba4012a73501fb1c422000441b94ca439b5c6b4`  
		Last Modified: Wed, 16 Dec 2026 03:58:48 GMT  
		Size: 6.9 KB (6913 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:jammy-curl` - linux; riscv64

```console
$ docker pull buildpack-deps@sha256:ae7fca9e26e9ae7f3e2936640e9d160f520dbd1f19db12527f52a8d04b6f9bdd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **34.7 MB (34693171 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07266cf91bdf13755538c5e7dd7be57315669c0a803681a74a68906593d9dca1`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 17 Nov 2026 09:48:46 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:48:46 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:48:47 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:49:47 GMT
ADD file:5cb55490ea5f3b03b8adabd666a708215955e91df90b627429a5fd2bfc0b56cf in / 
# Tue, 17 Nov 2026 09:49:52 GMT
CMD ["/bin/bash"]
# Tue, 24 Nov 2026 06:36:17 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:57f7480e5d470d9469c16ae82de1e28ee3e3a55326c6c3318db95aeace42add5`  
		Last Modified: Tue, 17 Nov 2026 10:29:33 GMT  
		Size: 27.6 MB (27618859 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5aa88174789ae5df45b7644617411dd9729562614526dcc816beda933be3ae4a`  
		Last Modified: Tue, 24 Nov 2026 06:37:20 GMT  
		Size: 7.1 MB (7074312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:f28fc6103bf70b77a9d9b55de22839d1f6ce8fc41bd5783aae5ec93814cc32ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3191172 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3b6e3e151fdba2d82e59f34cb95524e94ff7e5b0d3449bf37101cd1826f1b530`

```dockerfile
```

-	Layers:
	-	`sha256:0c2b94363d0bde835f6537d77951f652f9cb44fc2abab17f1b0477bac52c22af`  
		Last Modified: Tue, 24 Nov 2026 06:37:19 GMT  
		Size: 3.2 MB (3184259 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a70a74880dfb715a0c644ef12354a5722b2581fa49162b5e74a78d785afa995e`  
		Last Modified: Tue, 24 Nov 2026 06:37:18 GMT  
		Size: 6.9 KB (6913 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:jammy-curl` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:3bce499175daec51836aa0563f29d39bcc890196a700cab5a7e58a498f8091a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **35.3 MB (35308908 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c3817c51d72bfa37ca28893d2e8b761d91e5e2f4c71cf48762513734d316e03`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:48 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:48 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:48 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:49 GMT
ADD file:30824c4c48e357fcf148e8ee0fe3cf5cf087fee59fee3fc774223970266785b5 in / 
# Mon, 14 Dec 2026 20:14:49 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:59:59 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:baf3956426b583406249fa33cb11a6b6f45d2739c7afe9bd83a5e028ed571c81`  
		Last Modified: Mon, 14 Dec 2026 21:36:04 GMT  
		Size: 28.3 MB (28347483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3315e9ad3d872b18ed03620f088eccb1dffeef31b23711ea721988ad048b52b3`  
		Last Modified: Wed, 16 Dec 2026 04:00:12 GMT  
		Size: 7.0 MB (6961425 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:102a749e6863a3d4e55a7cb89ff9bb3e02101930c2206628cf5e22a443fc384b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3220596 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c04f6c08d64d2d3593a8f466aa257bfdb33ba9d5ad185196e5132c4c7231113`

```dockerfile
```

-	Layers:
	-	`sha256:17b37e9faac4b3726629fa8338cd651cd43ec5e8cdb2eb33d0854c68d668ce78`  
		Last Modified: Wed, 16 Dec 2026 04:00:12 GMT  
		Size: 3.2 MB (3213715 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a02b64d93781134eacb614d99aaf7d96548e667e7da49820ea4d193c52b28cc0`  
		Last Modified: Wed, 16 Dec 2026 04:00:11 GMT  
		Size: 6.9 KB (6881 bytes)  
		MIME: application/vnd.in-toto+json
