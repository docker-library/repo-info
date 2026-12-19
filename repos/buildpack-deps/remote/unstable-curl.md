## `buildpack-deps:unstable-curl`

```console
$ docker pull buildpack-deps@sha256:84d085918b96cc7ace9e20c406062b88cea61c8202b427b952ecb22153eb3c4e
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

### `buildpack-deps:unstable-curl` - linux; amd64

```console
$ docker pull buildpack-deps@sha256:d29d4da645c53db9368259908138ed0b0c022c00fe4e7202933dc981381885bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **81.7 MB (81677927 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ceb12cd203166e158eee0faeebf307228f8de079f52ca9bdbe347f1d5d4c90e1`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:40:47 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:f92402774096c516e6291befa71cb5744b7e17fa197a6d4b38553ed2cef8a8ce`  
		Last Modified: Sat, 19 Dec 2026 01:16:47 GMT  
		Size: 53.0 MB (53040212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2deca5030d2601c7144ba7609f40fa0c7332b838e7648392903edbf4beb293bd`  
		Last Modified: Sat, 19 Dec 2026 02:40:55 GMT  
		Size: 28.6 MB (28637715 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:unstable-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:f5c49d172f3f582f3235a45e9f92b396540d34dc7f1c6d9d990dfc9a2d65de13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4252090 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfe99c33f0869b2c749c3d9760311f025c34b1c1b00e73a94cbfc622149046aa`

```dockerfile
```

-	Layers:
	-	`sha256:b84f59b6f32604c98e2df9f38feaa1c2f185c464a02dff36883168905df43c95`  
		Last Modified: Sat, 19 Dec 2026 02:40:55 GMT  
		Size: 4.2 MB (4245329 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e04858c65d080754fd590199bce91d8d97f53d751ac22ab63ee05a894916d6d0`  
		Last Modified: Sat, 19 Dec 2026 02:40:55 GMT  
		Size: 6.8 KB (6761 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:unstable-curl` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:5012cad333736cb20a9fb29a677aa62cb295f10b5f23d1488c0e76a89a5c017a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **74.5 MB (74516062 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eaba4984899b637c2f6f7872f0ef5e2de7137dda2d35d28acbab67800be96def`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 03:19:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:642d476496107101bda6442502806f1c2144664d095e239a31b1b004dae83a87`  
		Last Modified: Sat, 19 Dec 2026 01:15:18 GMT  
		Size: 48.8 MB (48810108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3028dd6a8bae14733bfea0e74e6a6ec02aff80e778af770ab5c57289a5f7ccd`  
		Last Modified: Sat, 19 Dec 2026 03:19:27 GMT  
		Size: 25.7 MB (25705954 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:unstable-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:2f25aaa5a3ffaa1105a2feb2098e0aacfb8ce0671f326e47731a2802bf517040
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4255515 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e40c08ef212a9d48572a7d06383feb80244b75d697cd08a08c2160260cf6433`

```dockerfile
```

-	Layers:
	-	`sha256:38a04fcb1929552a7fbfc07224271d4d775e73daec9560849d3f85690e729312`  
		Last Modified: Sat, 19 Dec 2026 03:19:26 GMT  
		Size: 4.2 MB (4248690 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bd64d3d708c0de093cdb3dc428f4ec06fcb085763dc4c211029b6204866a6b2f`  
		Last Modified: Sat, 19 Dec 2026 03:19:26 GMT  
		Size: 6.8 KB (6825 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:unstable-curl` - linux; arm64 variant v8

```console
$ docker pull buildpack-deps@sha256:3710891d9947e2c8bc1bf70959e98c7205cb0fea334423fb5bffece0e8c1d997
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.5 MB (79517739 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79ec5a0c144c156d4b96a135bbf6a00d0f36a31d05628b0841cc3fc770adf9d4`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:44:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:a3f14cae041a5431fdab9920ac629f4e934b4af858599ca82666321fad7a8366`  
		Last Modified: Sat, 19 Dec 2026 01:16:28 GMT  
		Size: 52.1 MB (52108295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28bee6430b37e70440eff24679b840772591978206b7879369c303d651722fd1`  
		Last Modified: Sat, 19 Dec 2026 02:45:08 GMT  
		Size: 27.4 MB (27409444 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:unstable-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:26f31b7d5b702420fadd01abe3164d4bd86c933e524ad1d05885a52bcf52b00a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4255178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dcaf8854decafdee88c8881531fd54df109bd0ecf5996aa2d370b3d93c72df33`

```dockerfile
```

-	Layers:
	-	`sha256:dd522c2c34a9efcfe4b4573de6742185617d5e7f527d28a32080dea03bad0635`  
		Last Modified: Sat, 19 Dec 2026 02:45:08 GMT  
		Size: 4.2 MB (4248338 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dc3dc5a0d9a2426bb34ccd5fb8fcd76d424b69fd1dd5c1c7770fd78b557526b0`  
		Last Modified: Sat, 19 Dec 2026 02:45:07 GMT  
		Size: 6.8 KB (6840 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:unstable-curl` - linux; 386

```console
$ docker pull buildpack-deps@sha256:ef1129ad8d3ebca57ab5112f76b5af8bd81f06b04bb98892308f648e484ea7f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **83.9 MB (83909770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9316904a5ed19cda65a613416513b508f32663f0a7c5cd2a42bc4e3d901f207a`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:43:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:5095ab182a1c83773af02a30182353d209926846a1b36572cc6038d49ea70f91`  
		Last Modified: Sat, 19 Dec 2026 01:16:23 GMT  
		Size: 54.2 MB (54160329 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36baa0d5ee5d458d769e9226bdaaa12cfa53412be98a74dfe9b11c6bd3337fb9`  
		Last Modified: Sat, 19 Dec 2026 02:43:30 GMT  
		Size: 29.7 MB (29749441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:unstable-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:ade013a5f012e64da6d92dee2125f244ba75b4ad734c3f2fdcbeb1ec720347b8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4248920 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:410f6353b2da287182727ae06cbb21d58cab6fc54e246692b594913f469f6e3a`

```dockerfile
```

-	Layers:
	-	`sha256:265cbb9a7995e46f7dceab0fda5c34a3325296ad74d6fa3485ec08313143ee81`  
		Last Modified: Sat, 19 Dec 2026 02:43:30 GMT  
		Size: 4.2 MB (4242182 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:30c4ee1b926a1653be60c8e968c39be5bd7d60aa2409f5f514dafe25304b4f1b`  
		Last Modified: Sat, 19 Dec 2026 02:43:29 GMT  
		Size: 6.7 KB (6738 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:unstable-curl` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:35fe95cb7f348fe2ae0f36cf0c30c4ef3eeeb8d28f0f624890ccd1de40c9627c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **88.2 MB (88232614 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a7a199051c559c5436d6fa70a2667f1ec35d69c411882e3fe6339bbb61b8546`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 04:47:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:1b60dd4ffbf02490e5caf77d9dd532d481414a1ba7cda55c5fe232a8d7e918ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:52 GMT  
		Size: 57.7 MB (57698426 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bbc4d8a5d16e321de032d225efba320496a4a4a672b168e45fa38fcc04b1c37`  
		Last Modified: Sat, 19 Dec 2026 04:48:14 GMT  
		Size: 30.5 MB (30534188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:unstable-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:15f461a297d0ac533e39aff53ef1617fa8ef84c17dd5f0a0fb1b444bb6c6f590
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4258228 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3acfc9e5ac30552d46587705c6d020b03c8ddc650644ee148ac29476d498fcb5`

```dockerfile
```

-	Layers:
	-	`sha256:3275957f2a85809cd7c919d08c09f6040c8c6b66a6f6c4073b7cd62b889dfb59`  
		Last Modified: Sat, 19 Dec 2026 04:48:13 GMT  
		Size: 4.3 MB (4251435 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f94e5fc159095419e707c939675e3c07e27168823ca1052917c914a609459190`  
		Last Modified: Sat, 19 Dec 2026 04:48:13 GMT  
		Size: 6.8 KB (6793 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:unstable-curl` - linux; riscv64

```console
$ docker pull buildpack-deps@sha256:deaf31107c2c65efc8b910d642201bea9d73febc4e1b84caf82e7cea050e4028
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **75.8 MB (75782661 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e552f851a5e85d0915681bbf06d1cec8783eb9d73b080c3b8edd547f3c8dc44`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'sid' '@1795392000'
# Fri, 27 Nov 2026 01:27:28 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:a678bb71c66f6195cc7b0918da06d9de5b82cfe46a857c9e08763de761fea92e`  
		Last Modified: Tue, 24 Nov 2026 03:44:44 GMT  
		Size: 48.2 MB (48208497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e3f1f957c8249f4d998e91d08b8f7f8e714cb454bb40187b0f6cc2a7a516e7d`  
		Last Modified: Fri, 27 Nov 2026 01:29:11 GMT  
		Size: 27.6 MB (27574164 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:unstable-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:c40964caca951a30a0468939e46c111fdcda233f25e6babe70ace82c345a1107
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4089530 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:89b1965f6043770751dd61008d4c89581f1708879f1ce57606936f1bf25427e5`

```dockerfile
```

-	Layers:
	-	`sha256:9dbfa09b85fffa8c3883f30fbc5f76157d0a0a68c7f56059c94df5795d204394`  
		Last Modified: Fri, 27 Nov 2026 01:29:08 GMT  
		Size: 4.1 MB (4082738 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:84c42f15aac46177fce7f391616af6f89780a7ad00723f52e2a64a113d0b0391`  
		Last Modified: Fri, 27 Nov 2026 01:29:06 GMT  
		Size: 6.8 KB (6792 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:unstable-curl` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:5c740b612485e09e527645585e808c4ff40aa34770d61cc67317ad8d826b3fbc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.8 MB (79802485 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8b8c4e27d95783b05fccec99e879aaefd0607201f83923c537d09810a9280c8c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 03:21:59 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:691f32aa7306594d93ec2d5a7839ab2ffea01f06a825a78e3631e47188540d1d`  
		Last Modified: Sat, 19 Dec 2026 01:15:34 GMT  
		Size: 52.0 MB (51994365 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a22297b483ed0a1fd2103c107b54ad6b23bb96282e1e2ee518be0f5174ae1806`  
		Last Modified: Sat, 19 Dec 2026 03:22:16 GMT  
		Size: 27.8 MB (27808120 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:unstable-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:e936b2a3f3dd45bf286ce6238f10d41558bad7616edc1c7651281a4dbdf6e092
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4253429 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fca7d31a7c51768df54e3c8472d3128f0b4664f987839944b6d4853f7680493d`

```dockerfile
```

-	Layers:
	-	`sha256:f906acee4f422b89b66cb2bae7acd256e1ab797c9c76e3f7931a9d3be51a90bb`  
		Last Modified: Sat, 19 Dec 2026 03:22:15 GMT  
		Size: 4.2 MB (4246668 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:db6a4fc7507103f0c4bc077e58d3808536abce9c9d4461a12f63ec6063548c8f`  
		Last Modified: Sat, 19 Dec 2026 03:22:15 GMT  
		Size: 6.8 KB (6761 bytes)  
		MIME: application/vnd.in-toto+json
