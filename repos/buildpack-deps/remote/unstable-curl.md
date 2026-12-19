## `buildpack-deps:unstable-curl`

```console
$ docker pull buildpack-deps@sha256:12c9798d21ce89298a53c29f856a9fd801dc83fc350d888dc16700547ea30341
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
$ docker pull buildpack-deps@sha256:4b7e1231a5b0ea4f3221848b7eadf3c260ca82f06ebaa1f552b6cb6259687ef7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **72.6 MB (72569579 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:10768fbe55b5f71b38d5e364f3dd56ee073447e0459de0e0d8b58e6da1b6678e`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'sid' '@1795392000'
# Tue, 24 Nov 2026 05:16:13 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:15f7d8845a2966c0d4009c970edb646e84bf944f70c55d612c7ab26026dc690c`  
		Last Modified: Tue, 24 Nov 2026 03:40:39 GMT  
		Size: 46.9 MB (46858051 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:739024664fc98c4cad27ff33ccd71d7511ee41d4052be9a7760d04f0daa22c27`  
		Last Modified: Tue, 24 Nov 2026 05:16:22 GMT  
		Size: 25.7 MB (25711528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:unstable-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:069e648d3cb49e1fe01f07078a0a715109d18aeae8bbb77234c2cc8372d0bf08
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4097910 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:76164aecc2e6387f94d5e6768e8b67b2417639b2f4e087f712c8a493dc9d651a`

```dockerfile
```

-	Layers:
	-	`sha256:5633ea4000a1f723ccb4f866fc73b281a1ee43a9db0d26ce7dd4268b76c705f6`  
		Last Modified: Tue, 24 Nov 2026 05:16:22 GMT  
		Size: 4.1 MB (4091086 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cd5de59973bf7c01ecc3966ea4b156bd40b8275f767863a916cc6b032c1dc5e5`  
		Last Modified: Tue, 24 Nov 2026 05:16:21 GMT  
		Size: 6.8 KB (6824 bytes)  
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
$ docker pull buildpack-deps@sha256:80c26fbbb63dc15bb7fdb16cfb28ada22fdd827931e35c0a9db7d771e4117196
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **81.8 MB (81780521 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4f45420e3e8f877b88d203c256134126e89e10dbbaa5267f8e6692d240663e5`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'sid' '@1795392000'
# Tue, 24 Nov 2026 04:41:08 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:95b9c91a07cce4096de861d03d4aee07ac0ec481852d0a91ee07530ac54eac64`  
		Last Modified: Tue, 24 Nov 2026 03:40:42 GMT  
		Size: 52.0 MB (52015015 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a2c44aab2c9ad7e86708670b706440ea5fa3af7b9d038b561160e5c22f70a04`  
		Last Modified: Tue, 24 Nov 2026 04:41:18 GMT  
		Size: 29.8 MB (29765506 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:unstable-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:350adf3c1f44c87f46c31e1a9571e9309d4e50c02a05fe63dc79676c714e4189
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4093108 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1a61ddd28bfd916fd64d01170174572c703740124e2ccde77f89c2413f8979c5`

```dockerfile
```

-	Layers:
	-	`sha256:ff4bcb5d28962fa3c0671ba98a6c71c1b6fd10b665581ce1f22f9b1407cbe94c`  
		Last Modified: Tue, 24 Nov 2026 04:41:17 GMT  
		Size: 4.1 MB (4086369 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5a7580118ecbd712cbe40ef5a5ad980b2055c84328a95449ec6f9f4757a4cea2`  
		Last Modified: Tue, 24 Nov 2026 04:41:17 GMT  
		Size: 6.7 KB (6739 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:unstable-curl` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:f8f1f176f291d59d04c9181d87b4d5d48c613fe852f3f369ad915e915041d084
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **86.1 MB (86108508 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f54794623d27c5e60daf35e91882eabc5efde62d40c100e24b8692477ebc7c6`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'sid' '@1795392000'
# Tue, 24 Nov 2026 06:51:43 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:4ebf0fbcdccc51c74cfbde249b871cea750097c0d83a090f6131b12b826a125c`  
		Last Modified: Tue, 24 Nov 2026 03:41:07 GMT  
		Size: 55.5 MB (55543208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83a9431370af78b9e5954b48e62965caaa77180aa5e2479421e9276b756446da`  
		Last Modified: Tue, 24 Nov 2026 06:52:09 GMT  
		Size: 30.6 MB (30565300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:unstable-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:11c25d3d34f128783345bb9d6b0b85074bbcaa8c9136c2ebc0a2e76880977ca5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4100360 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6dbe1d2c17aad499d106f664e555beb84bce849031b62e686080a1987672455c`

```dockerfile
```

-	Layers:
	-	`sha256:e73143497c0f29b81205e3415903b1038eb9e8b325f3c890cb00eda96eb8e677`  
		Last Modified: Tue, 24 Nov 2026 06:52:08 GMT  
		Size: 4.1 MB (4093567 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7f70948a03e5d16abdbe89974d9ea278c3e385a7dca9e9d0c0f6dc2ead766c17`  
		Last Modified: Tue, 24 Nov 2026 06:52:08 GMT  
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
$ docker pull buildpack-deps@sha256:f5d48992d9d02624c108996ff82eb94c69da42cb4fcf3cc5737d96663f6cca52
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **77.8 MB (77792176 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2283a0d0dedcd9c2ad7ee460541f95739e75b81fe1b4780f6ea248ca4ecd49d9`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'sid' '@1795392000'
# Tue, 24 Nov 2026 04:53:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:91e68e6c1616381c30fc94dbb11d38e18f243cca44e507b1722a83aafb5cd542`  
		Last Modified: Tue, 24 Nov 2026 03:39:08 GMT  
		Size: 50.0 MB (49961333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fce3bd81cc1ef6e2dafedf27edd1972b4fc22addc139175f9267f2d5a213a33`  
		Last Modified: Tue, 24 Nov 2026 04:53:25 GMT  
		Size: 27.8 MB (27830843 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:unstable-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:081efdc00d42e71757d7c77fea14b70d2a311e7166c918b94d8ced367e0263f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4098305 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:06c250e68f507c14c282f5e05832b73bf572a37a3f510e9bceda427771711ef7`

```dockerfile
```

-	Layers:
	-	`sha256:ad28b211d497997399d4a4acd6dd639ded01c9babb845464967f43eea14a5209`  
		Last Modified: Tue, 24 Nov 2026 04:53:25 GMT  
		Size: 4.1 MB (4091544 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3bdf43b7e6c9e2899016be8211b093eaefdec5b32d4801b993faa3f42ce65e76`  
		Last Modified: Tue, 24 Nov 2026 04:53:25 GMT  
		Size: 6.8 KB (6761 bytes)  
		MIME: application/vnd.in-toto+json
