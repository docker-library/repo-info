## `debian:trixie-backports`

```console
$ docker pull debian@sha256:b4610e4256e4a66e71dfd07f11647795d00d81922cbc323f2a97c96658e59393
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v5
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

### `debian:trixie-backports` - linux; amd64

```console
$ docker pull debian@sha256:2fa6915418408c39731958d8f0f0b90ec77b9673130b7dd625e4feb09beab7c8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.5 MB (49504214 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c89e3b200bd89cc75e99977e4a6690deff413fa493b7d35415a0b83c094f30b`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:12:44 GMT
RUN echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b11c7c6b538f8fa48d52f40f257eb5370a463b086ac65d244b88a8f9608824d`  
		Last Modified: Sat, 19 Dec 2026 02:12:50 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:trixie-backports` - unknown; unknown

```console
$ docker pull debian@sha256:6d96e1b7c578c4c470239a272a456f1bba69fddd1e363d78dfd0fcb75a3bd5c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3197140 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:356d913bfe9b6db0507e58373e2adfafe8aa557aac8dd44fabd4674695eb398e`

```dockerfile
```

-	Layers:
	-	`sha256:023067a8f2f80bd1b002332b8d5a2de090ddf6d2f42f33256cb77fcf9e2cbbbf`  
		Last Modified: Sat, 19 Dec 2026 02:12:50 GMT  
		Size: 3.2 MB (3191356 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f826cf09074d3f2442477f956ba92bab23806020c9535584ac8149dbd1a31a35`  
		Last Modified: Sat, 19 Dec 2026 02:12:50 GMT  
		Size: 5.8 KB (5784 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:trixie-backports` - linux; arm variant v5

```console
$ docker pull debian@sha256:456c685aca893e4dcb894df347d45267fdfc3a30314b4e789fff1188a58b0fce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.6 MB (47571042 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a671f047b807d578cf4ab0942b0c4792be82bf6c17aeace0d62ac9c94a0fc015`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:13:04 GMT
RUN echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:81e30cd4e7ae71efcf81deb98233bbae603f424a67d390095c38d0b8b2e37386`  
		Last Modified: Tue, 24 Nov 2026 03:40:19 GMT  
		Size: 47.6 MB (47570818 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede5315fc73e5be249a665ecddaef3add229d3fb381c632e71a137e78d8800b2`  
		Last Modified: Tue, 24 Nov 2026 04:13:10 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:trixie-backports` - unknown; unknown

```console
$ docker pull debian@sha256:4976ba35a6d711b0cdc8793eac1b5add8d23087d981fe89e06cbcbe2466e7736
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3188881 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7995900f24a86e27af5d32d743fee7d0c3de681ea0ed37c62f1114ffa693f9f9`

```dockerfile
```

-	Layers:
	-	`sha256:1c833cb449f2aff78f8aad0ccaf09beaa7ee8c450da52c0c1ba20f6d814401c3`  
		Last Modified: Tue, 24 Nov 2026 04:13:10 GMT  
		Size: 3.2 MB (3183041 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de4b318d73158f7caf40803150afa188e16c82be181cbedc8f35b950522004c0`  
		Last Modified: Tue, 24 Nov 2026 04:13:10 GMT  
		Size: 5.8 KB (5840 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:trixie-backports` - linux; arm variant v7

```console
$ docker pull debian@sha256:b0c2495b1a5d3d191a249668f75a29464a53f29795c8c3b88aaf5d84730998be
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **45.8 MB (45839021 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8e5993cefcd6d54a2cc112f6721f712843e13e49e8721ecbcb70a1c033d323f`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:13:43 GMT
RUN echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:dfa0232b027632cfcd6c75af294b9fb093493d5e9bedb208e40bbda0d946291d`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 45.8 MB (45838797 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e39e27b1eed7cfc1e27c8f389d397b2818dd8ee53b93a3956efd9eb9100bdd1e`  
		Last Modified: Tue, 24 Nov 2026 04:13:50 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:trixie-backports` - unknown; unknown

```console
$ docker pull debian@sha256:44db16a5c9f3d30fe4e4a84f9224ec398edfca40d3e8ee6e2c2ef0abf9a7f3b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3187318 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ee40e18a6bdfce36bb15679b5d903eaf9e2297729e3925ac73fb5bf23d45979`

```dockerfile
```

-	Layers:
	-	`sha256:f9c335e8fe1159b9dd3c2d31ef3516b07771c4f0c193a34a3c4b90aca437857f`  
		Last Modified: Tue, 24 Nov 2026 04:13:50 GMT  
		Size: 3.2 MB (3181478 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c34f92ef8d78e9d6ae4037134322632e73b47f29653c936467a2e49ecfdd9f98`  
		Last Modified: Tue, 24 Nov 2026 04:13:50 GMT  
		Size: 5.8 KB (5840 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:trixie-backports` - linux; arm64 variant v8

```console
$ docker pull debian@sha256:342c9295fd3dd3da1d629a1c90e9b4a7ae1967d4de00be3c8a6385333eded6e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.9 MB (49868287 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2a59faddb95db8497056fcf8d3ce6b12269a83f9a839daff5a0dad1cef53de1`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:12:44 GMT
RUN echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b11c7c6b538f8fa48d52f40f257eb5370a463b086ac65d244b88a8f9608824d`  
		Last Modified: Sat, 19 Dec 2026 02:12:50 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:trixie-backports` - unknown; unknown

```console
$ docker pull debian@sha256:d8cdeb4104b7c1b7424dc2b005c0c60da079f5012c093bceb2455616e9b66d5c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3198080 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad7e1abe5066dbef2fc816ea2f8a5e13bb8be8149833a6838a3019a8ea33f393`

```dockerfile
```

-	Layers:
	-	`sha256:87d74b7d9aee1da3216acb9a0552a9bdc3fa4489e2dfbcd614182606caf138be`  
		Last Modified: Sat, 19 Dec 2026 02:12:51 GMT  
		Size: 3.2 MB (3192228 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6cb56f049521cbd958db7ae070148493b595b0d471a00c7227cfe2fa068f7797`  
		Last Modified: Sat, 19 Dec 2026 02:12:51 GMT  
		Size: 5.9 KB (5852 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:trixie-backports` - linux; 386

```console
$ docker pull debian@sha256:a8319741263ad23545a61d19a7e135c3727a6c604b263fb12a2ba27ab029df40
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.9 MB (50925668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f28a0c110263279eb20449c9abd6a43a2e1d39448316165dddf3b67fb82c88e`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:13:35 GMT
RUN echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:9af4383b67e6d57ef0b9b950c7fd66e6f3be9666b3ba1dfd64327e86ab4a7c8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 50.9 MB (50925445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7297b772984d96a7b6a2ece9230c01f30dc6b1105a99d3e4e8598ccf8726a01d`  
		Last Modified: Tue, 24 Nov 2026 04:13:41 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:trixie-backports` - unknown; unknown

```console
$ docker pull debian@sha256:b7b083d4c89c859741058b670cebaa1dc7fc90ef5a1cf482239e7d6ee913246d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3183075 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62cd9aa0d1a1e807168bf92aff85b8f49651a75c1bcb588e053a666c1e65e5cf`

```dockerfile
```

-	Layers:
	-	`sha256:af56e8de692df4fbfed7db0f8e9868fd936714614ac1df8c96932411ee3fce55`  
		Last Modified: Tue, 24 Nov 2026 04:13:41 GMT  
		Size: 3.2 MB (3177308 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4d315bca920a2e90dada706aea100f3ad40d830e23e5bd0d82e3f1d5db033457`  
		Last Modified: Tue, 24 Nov 2026 04:13:41 GMT  
		Size: 5.8 KB (5767 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:trixie-backports` - linux; ppc64le

```console
$ docker pull debian@sha256:839c8ec75e2c21491604d6d524ce533b3ca890f1e2a0f81c9979c6b430949341
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.2 MB (53230069 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eab1b22432aa1f4def8c54eec84dc13441b51b38d633819555408b310427a6c0`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:13:27 GMT
RUN echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a4e6c7b2d37837c39fc18c268999c878be65bc487aff3b6b9488532becafdfe`  
		Last Modified: Tue, 24 Nov 2026 04:13:34 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:trixie-backports` - unknown; unknown

```console
$ docker pull debian@sha256:3f52be066cedb5f5c01a39db7f7a2b0d70af34887d3855ca048fce1cc209b9ea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3189422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0c1ffcf11f520267b297dae85fd303756ef0b2cf024cb9e849c32722578b68f`

```dockerfile
```

-	Layers:
	-	`sha256:4cc493db49e1132835d0c4e3c2631b40c4403c010de9e046b804350ef8d4c0cc`  
		Last Modified: Tue, 24 Nov 2026 04:13:40 GMT  
		Size: 3.2 MB (3183613 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a7f3023cbff79e176dd07d004fa09826ea67ee82d804e8625d3e340438b111ed`  
		Last Modified: Tue, 24 Nov 2026 04:13:39 GMT  
		Size: 5.8 KB (5809 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:trixie-backports` - linux; riscv64

```console
$ docker pull debian@sha256:a1574e73e80996f194e1f2b8bb352575b48e4fa22d3e99607bee9b236ba7d384
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.9 MB (47895355 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0faf60754529006da116d6daf656e91dbcf3596b139f205c8fae36ce90b0bc45`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Wed, 25 Nov 2026 17:36:25 GMT
RUN echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:7e2a264f16d9da2cf2c29cfb971a35bc9c10b3f0d4b549dcc67cdd18cd01a72c`  
		Last Modified: Tue, 24 Nov 2026 03:55:41 GMT  
		Size: 47.9 MB (47895133 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76f39673e1a3102d6d622b4912ceef161a36c9893d3f3206c01fd1067f3a7f3a`  
		Last Modified: Wed, 25 Nov 2026 17:37:50 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:trixie-backports` - unknown; unknown

```console
$ docker pull debian@sha256:75ed05a88d62358347f4ded6763d2f02e71777e2f548d2797fe8c31d1fc218b8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3178235 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:01027be4da1b7baa76e32223f3b30cf679c7b8e8bb203e3a7188803d081a8a42`

```dockerfile
```

-	Layers:
	-	`sha256:faa9e2c5d26b45488e3e1e6eaf78507adfc57eaa85f304ad8720f12ab2328574`  
		Last Modified: Wed, 25 Nov 2026 17:37:51 GMT  
		Size: 3.2 MB (3172425 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bc71121bd229bacf47e0166d10800b3d6d5153ead6ddb9a399cd300df87b133e`  
		Last Modified: Wed, 25 Nov 2026 17:37:50 GMT  
		Size: 5.8 KB (5810 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:trixie-backports` - linux; s390x

```console
$ docker pull debian@sha256:4ee6310be490a836991fe20478fec5a126b835fd6d496c4bb9286e0150323564
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.5 MB (49482916 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab8fef45987de6791b5fc3c1c609c4bb7dbbeae0a81919fb1cdb0c9878980b05`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:11:52 GMT
RUN echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:e99295c5b1d848573a03490220a471f79f26f0d941445a1a1aafd0b9580e414f`  
		Last Modified: Tue, 24 Nov 2026 03:39:40 GMT  
		Size: 49.5 MB (49482692 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a20fc24d851e296f7d7d6621d3e6f3cd24808b2fe7426a0bce4e7f99edc5bae`  
		Last Modified: Tue, 24 Nov 2026 04:12:02 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:trixie-backports` - unknown; unknown

```console
$ docker pull debian@sha256:e96ef6c491eb07b51a91a3a4a82bb2c4c92b2aed33419dbad0fc26c39c1c9491
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3187334 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62d2b3bebd16378ad016587f577af81b2a3de1c843648b8f59ef8589c52846c8`

```dockerfile
```

-	Layers:
	-	`sha256:f34a739b22baaa62ef5175d27a49d96726b13a40c2134905b854213632a91665`  
		Last Modified: Tue, 24 Nov 2026 04:12:02 GMT  
		Size: 3.2 MB (3181551 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3608369f6d45aff92fbed60191b5405af5645cde096efded88c3cde098e08a11`  
		Last Modified: Tue, 24 Nov 2026 04:12:02 GMT  
		Size: 5.8 KB (5783 bytes)  
		MIME: application/vnd.in-toto+json
