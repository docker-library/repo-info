## `debian:trixie-backports`

```console
$ docker pull debian@sha256:c28f86f12ea3c26acbb98422e2272c20038116d252efd8b21f5c7468819e8ca6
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
$ docker pull debian@sha256:2dee6876670f047a4f1e14308a63943dc6cc408f2d1eee48b3b08b3ccabb22a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.7 MB (47672628 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50792e3cc9df6123d09a330083fefd0721eef6815854b2f5e0f8b71fe5a36567`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:12:36 GMT
RUN echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:9ea4fc3bbcab2f7f4d3555a195179149f8622ac1fda2b398de6f5ad9e1205747`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 47.7 MB (47672406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2593ee169b8955ec8912599b3c31e7b393ca91bc2819d084d92a0f89d801caf`  
		Last Modified: Sat, 19 Dec 2026 02:12:42 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:trixie-backports` - unknown; unknown

```console
$ docker pull debian@sha256:e7a83751f1f43bcce9189e382a546d65a30fc01aefae4dc2d599da3f164538af
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3201594 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:43f4bb9896bcd539af0bf2c52a1548f72f1d3c640d82a05f71023b45fe9e8d78`

```dockerfile
```

-	Layers:
	-	`sha256:11453f058eb1f4b2acd558e8245e693ef12d99ff4eca3beefea09af269ca4896`  
		Last Modified: Sat, 19 Dec 2026 02:12:42 GMT  
		Size: 3.2 MB (3195754 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e0d8e0163f4e6ae8acf43d9c93767502b6e217ea33e184ea219948df8e2c5ce1`  
		Last Modified: Sat, 19 Dec 2026 02:12:42 GMT  
		Size: 5.8 KB (5840 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:trixie-backports` - linux; arm variant v7

```console
$ docker pull debian@sha256:1cd1ec5b479b1d653f651cfc86c727299800474d788846cc81481ef9052b5891
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **45.9 MB (45939843 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb781a3304d3f4a91abaabb4f1947c01d48f210ca7c032223a2f30bf55d97463`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:13 GMT
RUN echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:bfb052dbbc087b43ce2db26f6b755534d2cb4d8e4f22fb868a0089e835c44bdc`  
		Last Modified: Sat, 19 Dec 2026 01:15:38 GMT  
		Size: 45.9 MB (45939620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc9345c0abcd9d0560bbe3ef704e444f59149f6bc379501dca54df572347ab74`  
		Last Modified: Sat, 19 Dec 2026 02:14:20 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:trixie-backports` - unknown; unknown

```console
$ docker pull debian@sha256:0b36a4153249593f86dda3241572b9614859a2efefad5dd1591a48656dfaf840
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3198570 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b324dd68f386bc61b473f003da4b79b725ca3173fbbcc78b6e017f80600d53c0`

```dockerfile
```

-	Layers:
	-	`sha256:60e24bb76ee02c5a943a78ac6b8adb43348cc2a7899f8a49ce293da46a7545e6`  
		Last Modified: Sat, 19 Dec 2026 02:14:20 GMT  
		Size: 3.2 MB (3192730 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6fca0bdd2c6f93d5603e24134303e48e3502a0f5d65a2cbc4e64e72b0b8d6ada`  
		Last Modified: Sat, 19 Dec 2026 02:14:20 GMT  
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
$ docker pull debian@sha256:4c47149225674b23cf8c960e39d4b85ccd7aabfa97a86d3a4533167c9035bc1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.0 MB (51021653 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab6c7f0f7fb8028877e226115dea0f8bc5bef1b06fcfc295ea6bc5d80d36f4f9`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:12:50 GMT
RUN echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:b5d6bc4dd9660d84d41aa36abe69b542ce5a395d0186425129a5b428b0c744f1`  
		Last Modified: Sat, 19 Dec 2026 01:16:38 GMT  
		Size: 51.0 MB (51021430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14034f384ea4599de8d0dcdba14e69ed6d033043f79ae9e64e3e29f6e088ce5f`  
		Last Modified: Sat, 19 Dec 2026 02:12:57 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:trixie-backports` - unknown; unknown

```console
$ docker pull debian@sha256:481c51eb0d393f2c97d35bc4771ac2e1501cd5500256347d7b73cd86bf79e4ae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3194249 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7001f4cd0473c22c0297f3aba39abcebff6f20ccd0a08e917f5bf1f65a9d9cc4`

```dockerfile
```

-	Layers:
	-	`sha256:ff6e6f5da29b4a09dbe46f88cdaf370acce816d3b7951f61e1b5748e149fc947`  
		Last Modified: Sat, 19 Dec 2026 02:12:57 GMT  
		Size: 3.2 MB (3188482 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:be95a3a03d67a1943e68f7df9ea08eecb840749225dec2160c35e7370734ae3f`  
		Last Modified: Sat, 19 Dec 2026 02:12:57 GMT  
		Size: 5.8 KB (5767 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:trixie-backports` - linux; ppc64le

```console
$ docker pull debian@sha256:47c613e63e2c9df31e4e564e3b30b7f4e2b1b92bb94038c88d8bfc4addac32ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.3 MB (53313222 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6bb446e1ec3bea67c546db5f4ffcc2f149bd9425bcd3733759338ae948b0ae4d`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:12:22 GMT
RUN echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1102f6e15d1f7689764f51e0137ebde215751dfb3495e03a047d12dc85008bb7`  
		Last Modified: Sat, 19 Dec 2026 02:12:34 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:trixie-backports` - unknown; unknown

```console
$ docker pull debian@sha256:60a6b4e0942f60b65ff76e165445c918e180c2cda25777de467293965620f0f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3200831 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e916e7234ebe81c40655d61945f6d527810e6370c2879dee10011874582f1956`

```dockerfile
```

-	Layers:
	-	`sha256:52fde23a72f083946cf9c276f113d034b6d4732a7a59852f0f85e93b799c3b25`  
		Last Modified: Sat, 19 Dec 2026 02:12:34 GMT  
		Size: 3.2 MB (3195021 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:82f895f4c2369aae866ff494fa693c0a1043e29d0b6e506899847f365bed5f2c`  
		Last Modified: Sat, 19 Dec 2026 02:12:34 GMT  
		Size: 5.8 KB (5810 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:trixie-backports` - linux; riscv64

```console
$ docker pull debian@sha256:a045bb68a9dc316fd689dafe8c2b3c3cf18a3e96f2010f9da808a4264767f524
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.0 MB (47991869 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b59854bdd1be252d606c587971a7071c505b3e4d3dc8db986171ed8e5477449`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Mon, 21 Dec 2026 11:50:34 GMT
RUN echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:0689aa6edeaaeab6408a6555eefba2b4e210567030df329e46afdbe9787e3019`  
		Last Modified: Sun, 20 Dec 2026 19:05:39 GMT  
		Size: 48.0 MB (47991644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39fe0ff5e6d15a9f2105e8863144b2b051f6f35a361fa15a15b37c27e2609c9f`  
		Last Modified: Mon, 21 Dec 2026 11:51:29 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:trixie-backports` - unknown; unknown

```console
$ docker pull debian@sha256:a66c762c24edc44ef6628b56ed6f58fb5bcef61caf193f6e3e710ddde1798eb8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3189900 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4aae44f0c1a071b39fa2d339545682e7f76967f70a41cf346ec065a1f7f9651`

```dockerfile
```

-	Layers:
	-	`sha256:8b4edc4dffa2d58f981f5d77348012d80faf55afa229ae88743a06270abfc3e6`  
		Last Modified: Mon, 21 Dec 2026 11:51:30 GMT  
		Size: 3.2 MB (3184090 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:421a2e92dbb132e5f0ada24f1867fd1f5d31dce1e745bbf831457ca259d2329e`  
		Last Modified: Mon, 21 Dec 2026 11:51:29 GMT  
		Size: 5.8 KB (5810 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:trixie-backports` - linux; s390x

```console
$ docker pull debian@sha256:44501d3145bcf8fe46190882d74b904054b3e1fc2813ee4b242d865381b6b290
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.6 MB (49571929 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6b0aafe2b1d0066a92fef025154b3e4d3465eacaed12438f7c2a37ad95f7dbb`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:11:45 GMT
RUN echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:3d0a3b938dbde42d53c7398f89cef5fd98fb2322448babf9dd2500842137b4b4`  
		Last Modified: Sat, 19 Dec 2026 01:22:08 GMT  
		Size: 49.6 MB (49571706 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2adf8cb3897e9d4366c73e4a5da8bd757b25f50178756567603bc7b4c4d51ec7`  
		Last Modified: Sat, 19 Dec 2026 02:11:56 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:trixie-backports` - unknown; unknown

```console
$ docker pull debian@sha256:26ea7c92e43c3ee53c0b4033cfb8305c541a3ca39b1c0c626916b707b6c08d3e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3198587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c62100f3f939597be18b0b5690f995ceadc67139251071b8cb024e52235c56f2`

```dockerfile
```

-	Layers:
	-	`sha256:db84565f5fd9fdf3da73e6c0c7932ed5ac6f127282f0f3352330da05b70ac930`  
		Last Modified: Sat, 19 Dec 2026 02:11:56 GMT  
		Size: 3.2 MB (3192803 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:200325a62a6b1a69ce536f0a9f22d922a8ffa4736ccb2fbde3b7290a3bb80d7f`  
		Last Modified: Sat, 19 Dec 2026 02:11:56 GMT  
		Size: 5.8 KB (5784 bytes)  
		MIME: application/vnd.in-toto+json
