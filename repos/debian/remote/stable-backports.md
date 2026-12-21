## `debian:stable-backports`

```console
$ docker pull debian@sha256:bb17b98646c023f0636cd88ae27d20f15381978c2e91b00422550cd97a1760ed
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

### `debian:stable-backports` - linux; amd64

```console
$ docker pull debian@sha256:e8357d55fffcfb2f974352d496177636a811f89b7e7b9336bc697622e7a92b66
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.5 MB (49504214 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:318b19fdf7a609fd8bd7a0f5d1e137a7f87b116b1c99fe79e4386b3e752ee152`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'stable' '@1797552000'
# Sat, 19 Dec 2026 02:13:16 GMT
RUN echo 'deb http://deb.debian.org/debian stable-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:b400d91ba22beb42b32329cb71204750d584773d6e28aba9865264f6c71e0697`  
		Last Modified: Sat, 19 Dec 2026 01:16:49 GMT  
		Size: 49.5 MB (49503993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faa271532c7935a3a3d3b9701d0ec801f80a9119c8a2ce40ecb514e43229c227`  
		Last Modified: Sat, 19 Dec 2026 02:13:22 GMT  
		Size: 221.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:stable-backports` - unknown; unknown

```console
$ docker pull debian@sha256:6c03f80b974f0af64da9214f2714e11abf74c39a102ee610d0e35b0bcc8cb73a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3197140 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fdf96c09a041e30aba8cb1ebe0512d2d35e893a403c59a68404c0ec392feb10`

```dockerfile
```

-	Layers:
	-	`sha256:da98a5c604d68ee76d5fbd4ae3bd72cb5b2e3b9b57286d84a71586bd8bb7c564`  
		Last Modified: Sat, 19 Dec 2026 02:13:23 GMT  
		Size: 3.2 MB (3191356 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:651ba3ed17b75824861992c2085c448e0197a62710244545208ea9ceaf6a7c46`  
		Last Modified: Sat, 19 Dec 2026 02:13:22 GMT  
		Size: 5.8 KB (5784 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:stable-backports` - linux; arm variant v5

```console
$ docker pull debian@sha256:3d09760c007fbc7ff8de734e24209f25987065fc76dd55b3ec805258e255def9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.7 MB (47672622 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e068a31cbe478c084b3b7c8313775d0a3751830db0a95c70b5f96be258a919df`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'stable' '@1797552000'
# Sat, 19 Dec 2026 02:12:34 GMT
RUN echo 'deb http://deb.debian.org/debian stable-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:95290f0668d33c2a5ac96c74697e4464a074d4931480147087cfe69afd404b67`  
		Last Modified: Sat, 19 Dec 2026 01:14:55 GMT  
		Size: 47.7 MB (47672399 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2eb192423017677db0b123a0fc9a33705e2d9ce8adb9f626f6129e08421a80ff`  
		Last Modified: Sat, 19 Dec 2026 02:12:40 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:stable-backports` - unknown; unknown

```console
$ docker pull debian@sha256:5c9474b33271ab25a845a4ba1afa06c8fd140d7284ddaff854f62f892058c5cb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3201591 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9175cce8c221bab3741b2d2ffbcb5c2ba2d8dc3f147145f05d8b1b931d9644ba`

```dockerfile
```

-	Layers:
	-	`sha256:a199cf960a56d3adb391d5f75b4108fb9ceea7c6264b118e8820f9be4c200526`  
		Last Modified: Sat, 19 Dec 2026 02:12:41 GMT  
		Size: 3.2 MB (3195754 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b05ba6931eee7a37405d2e339df3ca3051cbfd0168f0b304c30a965e8169de3`  
		Last Modified: Sat, 19 Dec 2026 02:12:40 GMT  
		Size: 5.8 KB (5837 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:stable-backports` - linux; arm variant v7

```console
$ docker pull debian@sha256:ba15b7d379fea4417a880b3736b60e8ecb3f3fd0bd0ce4871a1f5ccbd3aed3fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **45.9 MB (45939843 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b3a2575e4048c93c74c8046baee72836453dc799ebbf0991b4ed44b2906c096`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'stable' '@1797552000'
# Sat, 19 Dec 2026 02:14:12 GMT
RUN echo 'deb http://deb.debian.org/debian stable-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:06de0b7467dab60214a8fb549d13684faa398920ba215b4d0cb5056edcb91495`  
		Last Modified: Sat, 19 Dec 2026 01:15:32 GMT  
		Size: 45.9 MB (45939621 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6839f881a2f14c7333707452285e480bcbae8d0a82308555d5440cab1520b1cc`  
		Last Modified: Sat, 19 Dec 2026 02:14:18 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:stable-backports` - unknown; unknown

```console
$ docker pull debian@sha256:20c2760a8eb63a061ce1d739f66b85811b6312089188172c7da4e35381ef5ec0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3198570 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:94d6fc0b3e3236d5113fe395b3a8156c512e47f2c00e00a579ded0fe8ce4b4ab`

```dockerfile
```

-	Layers:
	-	`sha256:5f4828394259f49cf2644f24a4d792e0aaef54a682812756fadb6aa9e7f157ab`  
		Last Modified: Sat, 19 Dec 2026 02:14:19 GMT  
		Size: 3.2 MB (3192730 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3e0d03890c6a6823ac916bd39446da4c129f2aee638750af64dcae6a1b3c53c0`  
		Last Modified: Sat, 19 Dec 2026 02:14:18 GMT  
		Size: 5.8 KB (5840 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:stable-backports` - linux; arm64 variant v8

```console
$ docker pull debian@sha256:130c1e4d76280518fdc99415fb9cafae565157b1906449e654bc6b5a2e624e5b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.9 MB (49868285 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f4f1fc4bdcb9ed22fda4448fc0a8923055183865df2f2c2438da98b07741fc54`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'stable' '@1797552000'
# Sat, 19 Dec 2026 02:12:49 GMT
RUN echo 'deb http://deb.debian.org/debian stable-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:ab21c80ad5576ae63494b9b50201c8623494eb177332d9d35f50441dc66c3ff4`  
		Last Modified: Sat, 19 Dec 2026 01:16:07 GMT  
		Size: 49.9 MB (49868064 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f89769f73a5858363ddc3caf75985625b82e018dd56d1cf99c9d528c5e23a18`  
		Last Modified: Sat, 19 Dec 2026 02:12:55 GMT  
		Size: 221.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:stable-backports` - unknown; unknown

```console
$ docker pull debian@sha256:85a11c4f0949b6de3038ef2a320e2d76d5b631fa2dd742424c434718e399c489
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3198080 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67cb4baecc83008fa1d1bf11e88d505514a2a770b24abc652ef1957d92bcdaed`

```dockerfile
```

-	Layers:
	-	`sha256:009c59773c0888e4c0844a4a36d3242aece0bd1e2df54ce932dfaa5fee397e06`  
		Last Modified: Sat, 19 Dec 2026 02:12:55 GMT  
		Size: 3.2 MB (3192228 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ba45f108320c9239b663af87c07dcbc2130acef36c1cc9afe2ddd3bdadcd231`  
		Last Modified: Sat, 19 Dec 2026 02:12:55 GMT  
		Size: 5.9 KB (5852 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:stable-backports` - linux; 386

```console
$ docker pull debian@sha256:2404a910415d54f5680c30b20aab206c658c82de612a52d29a57e4261d9decea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.0 MB (51021652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cbb52c496f760bda74d86987425bde9aa1ddc36816f966f902d2ee8319369503`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'stable' '@1797552000'
# Sat, 19 Dec 2026 02:13:06 GMT
RUN echo 'deb http://deb.debian.org/debian stable-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:8dd37715611d9fcf583ac16e951fc99ee2d0dc804dbd66a13cbd1092a75af340`  
		Last Modified: Sat, 19 Dec 2026 01:17:00 GMT  
		Size: 51.0 MB (51021429 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc6a2c2ebbc94a7183adfd98f70b2beebb2ea301b1f2ff0fb66b79b1bd59637a`  
		Last Modified: Sat, 19 Dec 2026 02:13:13 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:stable-backports` - unknown; unknown

```console
$ docker pull debian@sha256:867471d3bb3c338825f179cabbc25a26da626457fb6959f8f86fdd19c440d8f8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3194249 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:92b71737c111cd1c8771054d3fb619ee6e66dae3d92db9e38d56a18de3294012`

```dockerfile
```

-	Layers:
	-	`sha256:d2cdd7f15e1b764fe81229f7fa1ec06c4a05b19830ca8abd0baba1170a6076fe`  
		Last Modified: Sat, 19 Dec 2026 02:13:13 GMT  
		Size: 3.2 MB (3188482 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a86187d5e3cfdb497450405e4dede7100ac62c7a9ade6337b56a4a254a7f87f6`  
		Last Modified: Sat, 19 Dec 2026 02:13:12 GMT  
		Size: 5.8 KB (5767 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:stable-backports` - linux; ppc64le

```console
$ docker pull debian@sha256:59dc27498c1ac008dde12fcbe0907f4b789119eecf984fb52c2a77bb335b27ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.3 MB (53313211 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7bd7d2bf6bf30426de94b2084fd93caf9c477222fa716184227c9013691d58ca`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'stable' '@1797552000'
# Sat, 19 Dec 2026 02:11:50 GMT
RUN echo 'deb http://deb.debian.org/debian stable-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:53a930801d7c0cbe209e81c2be0eca20cd97b0a335602454a9afd99e3cd24a57`  
		Last Modified: Sat, 19 Dec 2026 01:17:26 GMT  
		Size: 53.3 MB (53312991 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:742692e0d902c9c31e87fa38e7d8af226aec7fd4db7c5da4828b4503203a2869`  
		Last Modified: Sat, 19 Dec 2026 02:12:01 GMT  
		Size: 220.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:stable-backports` - unknown; unknown

```console
$ docker pull debian@sha256:6d52c56083c2b20afa1a107c9ceaaa568d2c41c6f988303fdfa87c752d8a0e72
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3200831 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:12ff047e7d7d51f9bc421f169af838f14ed9b03dd903bf0fb92ccad3009f40ec`

```dockerfile
```

-	Layers:
	-	`sha256:06f79aa693e27e9ff6b4418dbcbdc847c792158f2588d15edcade39b64b6edca`  
		Last Modified: Sat, 19 Dec 2026 02:12:01 GMT  
		Size: 3.2 MB (3195021 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0d7320d7cde8873ed466ff58189f56ee480a47bd79efc9e29129eeca0654ba48`  
		Last Modified: Sat, 19 Dec 2026 02:12:01 GMT  
		Size: 5.8 KB (5810 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:stable-backports` - linux; riscv64

```console
$ docker pull debian@sha256:aad48d2a57bb7166fc6d9e456e9aa8d56c4997b88a6e5f068d348301076da110
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.0 MB (47991863 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ffcb822d921d077700406ef63d37122712812dc861b17c3868f875c663f163e`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'stable' '@1797552000'
# Mon, 21 Dec 2026 11:46:57 GMT
RUN echo 'deb http://deb.debian.org/debian stable-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:912eea73ba122200bac10ee690a2d59b28b9ab197cdd3e2cdc2304ce2b41b106`  
		Last Modified: Sun, 20 Dec 2026 18:58:14 GMT  
		Size: 48.0 MB (47991641 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df9ad0a6ada4e313634dca76eda9affacd6a72e561029545178634c526cbca8c`  
		Last Modified: Mon, 21 Dec 2026 11:47:52 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:stable-backports` - unknown; unknown

```console
$ docker pull debian@sha256:fa6a52341f196957e66423aeb58961600ef3438cf88db32c3477b28ec5611b9f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3189900 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:54150651a34a2e2bac8f91bed5337200fdb1cd0b5cdfa5649884694f5b6a2ef5`

```dockerfile
```

-	Layers:
	-	`sha256:3521a6ae07a0e0b0f56f7023944b3ec9c65dc442bd76ae37a47f6a9d09593f05`  
		Last Modified: Mon, 21 Dec 2026 11:47:53 GMT  
		Size: 3.2 MB (3184090 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a24bcaed84232faeb0930320711b6b84463992d8d406cc39bb776f51135208f5`  
		Last Modified: Mon, 21 Dec 2026 11:47:52 GMT  
		Size: 5.8 KB (5810 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:stable-backports` - linux; s390x

```console
$ docker pull debian@sha256:7197c13698f3ea4b18be48e32fbfad2dc8d036a1816d70d9c14933c4ccfc2597
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.6 MB (49571923 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d84bda781c37953e4cda1b2dad9516ef9fdb50cc75701d99706688c84da1816`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'stable' '@1797552000'
# Sat, 19 Dec 2026 02:11:49 GMT
RUN echo 'deb http://deb.debian.org/debian stable-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:b894e91b54496641f6e303e6f2b4bdf38b4757e92a2d7e5d55632e28f168529f`  
		Last Modified: Sat, 19 Dec 2026 01:15:36 GMT  
		Size: 49.6 MB (49571701 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3381906c9fd138cb70cad739421a3ed4d5a1c86a8ca773e9c9b3b0d99da86a2`  
		Last Modified: Sat, 19 Dec 2026 02:11:59 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:stable-backports` - unknown; unknown

```console
$ docker pull debian@sha256:c1f4d9d97c4d5620662756315febe006de9107001e0944c74bcac8eabf02c6e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3198587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:58de3de6dd24a7738749766731820dbcd61af21bb23805122bd8f3c69023e3a9`

```dockerfile
```

-	Layers:
	-	`sha256:ca630751dbc8e58ba3131168f3dd1f708800820915038402d6e9683a9e0e710b`  
		Last Modified: Sat, 19 Dec 2026 02:11:59 GMT  
		Size: 3.2 MB (3192803 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:15490f7eda33d9baa8c5426be90073450c1c35661e66f526be78dbbab6fc711c`  
		Last Modified: Sat, 19 Dec 2026 02:11:59 GMT  
		Size: 5.8 KB (5784 bytes)  
		MIME: application/vnd.in-toto+json
