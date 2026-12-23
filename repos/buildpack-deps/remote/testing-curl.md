## `buildpack-deps:testing-curl`

```console
$ docker pull buildpack-deps@sha256:02ceee7403b01f34f6b01cfc86d2379c4326c17e97996b2d357d4b26bca5b514
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
	-	linux; amd64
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

### `buildpack-deps:testing-curl` - linux; amd64

```console
$ docker pull buildpack-deps@sha256:a1c8caa396f17bd9620320f81aea3a009039512c4f8ce51e05160f79a0588e31
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.9 MB (79872833 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c024c6e5da877acd4ac095a94bc95101ea9c07b7baa2b0d7510053e6e8eab93`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:40:50 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:2cab2f559d6a3eeb67c6481aad8aa9d71ff49bc1ee81be5647a0ec7d71b623d0`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 51.1 MB (51091888 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed490c30714c9931e2a8fb277da08c3f13414f7cd87b2f46b389c26d5f7b6d3f`  
		Last Modified: Sat, 19 Dec 2026 02:41:00 GMT  
		Size: 28.8 MB (28780945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:908991512aa360ebf8996e91ce68378e4383a30c219088ed78c5699866c41be5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4124356 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:943dc9f1d1defd585f4fea3c5bea883fdd7aa1a606a509a040789eaa026e05f0`

```dockerfile
```

-	Layers:
	-	`sha256:7ebb25a006af5884cbdfc3b0a14ed68472e9427f85ae871fe2c841e6014e6b14`  
		Last Modified: Sat, 19 Dec 2026 02:41:00 GMT  
		Size: 4.1 MB (4117583 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4c9cc126f568153f8fd7129c30dd1931f442a799547c60bd80fa6cec882f73bf`  
		Last Modified: Sat, 19 Dec 2026 02:40:59 GMT  
		Size: 6.8 KB (6773 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:testing-curl` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:6865895fb8547c12f6e9704a58e0060b9d39240974b02912f34fd08a307a0677
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **72.8 MB (72790711 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:695713164623a827a680a7ec47b0b73e641bd008123ef38987e65f93393d65d2`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 03:19:10 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:7d24d6f4fd86115e4da03ff5e2aef7a7158cd2dbb54e98e35564576e83b70fa9`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 47.0 MB (46976302 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61923a54d391b1f30516f697afeafa8c78393295f5f3bda9a2c663d6ce027d4f`  
		Last Modified: Sat, 19 Dec 2026 03:19:19 GMT  
		Size: 25.8 MB (25814409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:f40c5469d3e4990ab2c4227738af5e224ad3009ccbabb4235729dab588ddb827
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4126120 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:715927672a7ba6db858bd707e8c4e7635338e7645890a2c6b736c7d4d9ba0904`

```dockerfile
```

-	Layers:
	-	`sha256:f3e08743ccc3dd3669b60df14caa67a6836a186234e945d44b0e0ee11f0911fa`  
		Last Modified: Sat, 19 Dec 2026 03:19:19 GMT  
		Size: 4.1 MB (4119283 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eec19bd1c571fbb445b167969318c2b31753208b9627dfc049a1fbf91f38d56e`  
		Last Modified: Sat, 19 Dec 2026 03:19:19 GMT  
		Size: 6.8 KB (6837 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:testing-curl` - linux; arm64 variant v8

```console
$ docker pull buildpack-deps@sha256:9b5d1bcd924a645fe03b4c1857bd9c8fa9be901c83d16a3c831745426f1c31fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **77.7 MB (77740339 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88023b0fbeefd2b9db645a8e93ab2590f9463ba2be01f689111fb2bdf0c62076`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:44:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:c879162ea2af92b7d1398ed6b59d616d73443807eaed17d985d02f99f4e274ab`  
		Last Modified: Sat, 19 Dec 2026 01:17:20 GMT  
		Size: 50.2 MB (50183610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b379ca71c44e75d687c61266cb0c05304451274d39a92898ea8f9421e541495b`  
		Last Modified: Sat, 19 Dec 2026 02:45:07 GMT  
		Size: 27.6 MB (27556729 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:14a2658b7c4f91132df76d2f3f0145fb3bdb72edfbb77f58df04984605474ffb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4127443 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e3875e4eabe73b6c0676d42b834b6c2ba80ff079b552899f2643e2e79490ecb`

```dockerfile
```

-	Layers:
	-	`sha256:54f4f481d63901c61f202e77627272697efd34f52abd5428d287d1111bc6e485`  
		Last Modified: Sat, 19 Dec 2026 02:45:07 GMT  
		Size: 4.1 MB (4120590 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c599517146edf8886808848b19bb236871eded549b975c7c0e884c399211258e`  
		Last Modified: Sat, 19 Dec 2026 02:45:06 GMT  
		Size: 6.9 KB (6853 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:testing-curl` - linux; 386

```console
$ docker pull buildpack-deps@sha256:982384858dc53b9da520cf55ee96a9f615ba5d35759a4ab985104b7349413dc3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **82.0 MB (82046277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1da000fc4db3124803b96d9e755d57065184a735c70eb7908cbbe854d8dbf892`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:43:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:5272edad4ac362f2d18b77cbd49d6e7ff9857e57a81e7c99c35039e72557f86c`  
		Last Modified: Sat, 19 Dec 2026 01:16:21 GMT  
		Size: 52.1 MB (52147554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:536e082bba27d95ea57e46bdb4b5974e909bec14cd6c045fb548e915fd7a4007`  
		Last Modified: Sat, 19 Dec 2026 02:43:32 GMT  
		Size: 29.9 MB (29898723 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:97e14f106febf546f3d3eba4a22b6140a63f6fb365e431dc4d6c2356e809cd27
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4121192 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84d7a9ac1a42aa06b3c77aacec0d4c60cd325bdfb2bbd5fc6985951952d9d106`

```dockerfile
```

-	Layers:
	-	`sha256:a39114b040f7252a9f55c5967b944f2dd6add017e75491be03b7c21891fa5959`  
		Last Modified: Sat, 19 Dec 2026 02:43:31 GMT  
		Size: 4.1 MB (4114441 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9171bee140ac15669ca8f3508fbbc4fcd1f3af2833d5d9056d46c94e1bdddb6a`  
		Last Modified: Sat, 19 Dec 2026 02:43:31 GMT  
		Size: 6.8 KB (6751 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:testing-curl` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:ffad88599d234a421c297c5445a70178d1ea28718aeb8cd0250b1a4bfd71ea4c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **86.4 MB (86364461 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f4e459bee638f38a3b3277905c4d9ef29514d972fcc56d275d05848a011807d7`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 04:47:36 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:e5183be5e72b19e5d43747f5975a0258dccac0d98ca02e1a7d1f93f0106f8061`  
		Last Modified: Sat, 19 Dec 2026 01:15:53 GMT  
		Size: 55.7 MB (55659708 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ddf0bfb3641759cfe1b585cd5c0d7adbb1b8a629422f7d5083cf06ca1e653850`  
		Last Modified: Sat, 19 Dec 2026 04:47:57 GMT  
		Size: 30.7 MB (30704753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:bd6aeb21c0d41234fe1e1c699d8f2303801f8d411a06ce63ff55c7ae8227c79a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4128815 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ffe8593199a46166e0f0a2811cc2cab1b82f22472c72fbd70ba258b7f4625fd0`

```dockerfile
```

-	Layers:
	-	`sha256:f6e49925f6806fc3bb9bb3f057e5d4eb097bc9218db19584b9af459da7645494`  
		Last Modified: Sat, 19 Dec 2026 04:47:56 GMT  
		Size: 4.1 MB (4122010 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ad5f42c26d535e4a3394e3c688027e49cd89347a72d8d3943f19c9d8077716e3`  
		Last Modified: Sat, 19 Dec 2026 04:47:56 GMT  
		Size: 6.8 KB (6805 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:testing-curl` - linux; riscv64

```console
$ docker pull buildpack-deps@sha256:3d3010bb166c108226d5e9b45e367c63b2419249024d7d325cd5bad01f2aa087
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **76.0 MB (76041303 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ebc740ff479a1dce584c32443d40287decb63fcc721e024e0f9fd5c7f14905da`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'forky' '@1797552000'
# Tue, 22 Dec 2026 22:51:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:f0e16e429482db6f54c0d2f1c2172e094540f6af9bf9c064cd052b3ef5e591b8`  
		Last Modified: Sun, 20 Dec 2026 18:50:46 GMT  
		Size: 48.3 MB (48328257 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:482ad6d021484595c8cacc90381346c688fcd6fd2e401abc49162d8b66448d42`  
		Last Modified: Tue, 22 Dec 2026 22:52:51 GMT  
		Size: 27.7 MB (27713046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:5cb43bf3f44917885deaa95c3916e8ff236a1b6e32e27d24b54ae5edd93a900c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4117450 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64d1175308398bc459abbf160c95de7714a4b1b2c3bffcc7136c49148f67873f`

```dockerfile
```

-	Layers:
	-	`sha256:10c55a9327fa7d8d7226caf2a92c8b8fd534f2a44a61601478c17a7d021ca3b0`  
		Last Modified: Tue, 22 Dec 2026 22:52:47 GMT  
		Size: 4.1 MB (4110645 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01ccedeed47cc77567dcc5e86ec5309cca19aadfc4b8df5aba141916e0f18fd2`  
		Last Modified: Tue, 22 Dec 2026 22:52:46 GMT  
		Size: 6.8 KB (6805 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:testing-curl` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:52df659d667e6f89fa1be6548078cba75ee92e8747f1064434e304ebd7b46b24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **78.0 MB (78043779 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ade234c9b74fd2ea22f4033d3ea4eb36f343d849289206e8205da9ce34b6105b`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 03:21:27 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:29658e6e5dc61d7d5fb7280362ce86133b2d0a1edfd621630ec249e73eb53c35`  
		Last Modified: Sat, 19 Dec 2026 01:15:30 GMT  
		Size: 50.1 MB (50094852 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:876f78f76f34b7b739df4de9b42b105e222c3d7f03ec0a83bf77274c4e4ef53b`  
		Last Modified: Sat, 19 Dec 2026 03:21:41 GMT  
		Size: 27.9 MB (27948927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:155b06a69044b9382d7ec610bd569d1f95e6af923e0c374bac6f06380c7f6b3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4125697 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dba43d60ffd67a615d6881cc4045e02b07ada1398bfd4127eb19db912f8fb11b`

```dockerfile
```

-	Layers:
	-	`sha256:f001ac3be061e1e05285f36b471c682469c907e7027b2b89b04f6fa793a688ae`  
		Last Modified: Sat, 19 Dec 2026 03:21:41 GMT  
		Size: 4.1 MB (4118924 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:12c736b40f0b31396a93ffa13abccf603561bf787b1f12a99fc918965de29cdc`  
		Last Modified: Sat, 19 Dec 2026 03:21:41 GMT  
		Size: 6.8 KB (6773 bytes)  
		MIME: application/vnd.in-toto+json
