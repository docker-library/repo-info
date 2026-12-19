## `buildpack-deps:oldstable-scm`

```console
$ docker pull buildpack-deps@sha256:8d7193fa68bc9f1404061ec5ac90a361486a8f59ef928aefa7a8f69579f565f2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 10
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

### `buildpack-deps:oldstable-scm` - linux; amd64

```console
$ docker pull buildpack-deps@sha256:d21342873cc9628459b443d7a06150126a599dd50f01b7c2ca546ec4ba94768d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.8 MB (136839609 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c5c0e58e74a3e9455f325add05a31aef8cd475ae8e1dc8d51571aee0acd216cb`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:26:09 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed3691e25b330046d75e04544f29e59b59c6b0fd531b884644deae890d083a56`  
		Last Modified: Sat, 19 Dec 2026 03:26:30 GMT  
		Size: 64.4 MB (64432519 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:oldstable-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:67d98b55ed7ac435738cc7f8b2c55da7699677027f653a8ae4de23d4b6d9744a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.0 MB (8017838 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2666e4e3db5474cb43f872e28d11703a3a15d68dfc85738cb3a9af1b41195b05`

```dockerfile
```

-	Layers:
	-	`sha256:e06ac5d36f756f2676784d2c21e7176770fa94b3c7565adb19bec8a19de92f1b`  
		Last Modified: Sat, 19 Dec 2026 03:26:29 GMT  
		Size: 8.0 MB (8010528 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5ac7980c6ddee410ad5511be1ce5823f2271f40c043ed8ea8af2c99cb19fb1d0`  
		Last Modified: Sat, 19 Dec 2026 03:26:28 GMT  
		Size: 7.3 KB (7310 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:oldstable-scm` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:4ac6cfbe653fa4af3e12d220accfbab771bce69a0acdf88a812c4ac2c19f8212
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.7 MB (125690011 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bd37799505b4ad980ab7107269f96d538548776420f6523f5b33f6a12f020fb`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 05:15:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 06:41:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:bf46e8a44ab51f3c808ab48aaf11399ad2da7d0966cd41620337234ab118fa7f`  
		Last Modified: Tue, 24 Nov 2026 03:39:44 GMT  
		Size: 44.2 MB (44223203 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfd6ac0d814892f590af7533060e7d411f4b069b41846d6b77643c1ec671212d`  
		Last Modified: Tue, 24 Nov 2026 05:16:06 GMT  
		Size: 21.8 MB (21769445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22aecb817db0f9e40c6e19edcff5610744501481756bfd0fbc3b3cfe54d407ef`  
		Last Modified: Tue, 24 Nov 2026 06:42:14 GMT  
		Size: 59.7 MB (59697363 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:oldstable-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:9099a4e2b38c4a63dee160c3f4c57c00e742d0e30fb4b7c44bea60ff774c8bfd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.0 MB (7977258 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2518d5a7e03aad831b13f085447f2fd16df4db20cc8332ba2c701d6daabcb7ce`

```dockerfile
```

-	Layers:
	-	`sha256:81d2d6c041d724fd9c65a3e1d499f35d31f10d5b5f90657fce77965182ec43fa`  
		Last Modified: Tue, 24 Nov 2026 06:42:13 GMT  
		Size: 8.0 MB (7969884 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9c69d7e32d5539b3f83fc9604d483874fb8bd941db4fa2a7abcd6b37a9da9a69`  
		Last Modified: Tue, 24 Nov 2026 06:42:13 GMT  
		Size: 7.4 KB (7374 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:oldstable-scm` - linux; arm64 variant v8

```console
$ docker pull buildpack-deps@sha256:7061692da8a54199dd3470d625b140c4d43fe231c69bdfd605a1e6bf2e89cde0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.4 MB (136399936 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ed5e1d8ea23b7dd6d933a9f7d6f880e4696767e9d2b794c213489775b12e345f`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:44:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:35:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e2dcdbb83190b2982a74ce37cdad0665e06f439777b45bcda1ad8ded3889116`  
		Last Modified: Sat, 19 Dec 2026 02:45:05 GMT  
		Size: 23.4 MB (23440423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:462a9581d6a790fc9821b1de2d78a7300a9044759c8a2c74b4aabb0f130077e2`  
		Last Modified: Sat, 19 Dec 2026 03:36:14 GMT  
		Size: 64.5 MB (64528176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:oldstable-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:2782d1a7e59c1b384d3c677a30b71e3e282f17d81b7cd9ff5d181a5ebf49b7e7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.0 MB (8024311 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:995acd81374438aec470e0313eeb5f5c6a89ba0db505713c797818d3751103a3`

```dockerfile
```

-	Layers:
	-	`sha256:299c85716c886b27a79d6a3906e898634f2c0af224f8e7de9016e17b6060b1d5`  
		Last Modified: Sat, 19 Dec 2026 03:36:13 GMT  
		Size: 8.0 MB (8016921 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:215e35d480cb06f51d4a81cf5557dc5081ad85baddca1e15b3f1b2a9bf064fae`  
		Last Modified: Sat, 19 Dec 2026 03:36:12 GMT  
		Size: 7.4 KB (7390 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:oldstable-scm` - linux; 386

```console
$ docker pull buildpack-deps@sha256:f629857b27866e4db2fccb21bf6d3d3d313366e506196b75f2e30e8d937fdaaf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **140.5 MB (140498246 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:023a9e95557689d2b8bd2a7ede09c068b3267b8f82f33e6c3633dc85eb43eebf`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:41:03 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:24:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:09060430fb43c1c139cc1889a4b8e7bb0d465c2c692e898e363029cce671f6ce`  
		Last Modified: Tue, 24 Nov 2026 03:39:50 GMT  
		Size: 49.5 MB (49515532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88783f32aad09b5608dad8e3ae3a279d819927fdfd70306f643bde0f0d4fee0c`  
		Last Modified: Tue, 24 Nov 2026 04:41:12 GMT  
		Size: 24.7 MB (24703788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76dab45eed6abc8d2bffa7ecbd77476aa63bebb9085d90a9465823b63c72419c`  
		Last Modified: Tue, 24 Nov 2026 05:24:37 GMT  
		Size: 66.3 MB (66278926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:oldstable-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:df2175903884bf8e24ee7b5a3732ad1b09acfc3c8620d2fb093b67a9b251d920
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.0 MB (7972055 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5586f7633edc8a9c206f9ffc9740c01dd2933c54669bc22afd913e952673d22`

```dockerfile
```

-	Layers:
	-	`sha256:cb6cce9d7fcec1b8a23114c136bc59410380510484aabdd8838f78efbf78e693`  
		Last Modified: Tue, 24 Nov 2026 05:24:36 GMT  
		Size: 8.0 MB (7964767 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:25e6be28c77e34b94aba1c100a6ddfb58c6a92bf82b2e5e5dd34ae7b3a29e65d`  
		Last Modified: Tue, 24 Nov 2026 05:24:35 GMT  
		Size: 7.3 KB (7288 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:oldstable-scm` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:1a902cc353aeff0732a2cf1b9254cb0ea2203bae6be9bcdabb52a38705b570ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **147.8 MB (147783052 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:862f70311be53b04357926eda1286b80f42b3466386aa2d2f1de3000e6fca0ec`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 06:50:38 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 14:03:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b7ed8c49f58d7cef751e5a8d933be1e5cbede20189d3feec192fcca8c63783a`  
		Last Modified: Tue, 24 Nov 2026 06:51:01 GMT  
		Size: 25.5 MB (25515180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f8a075a611c950b5418ef5c183f5c32939050bc2f1b43d9f568986900fa9b4b`  
		Last Modified: Tue, 24 Nov 2026 14:03:43 GMT  
		Size: 69.9 MB (69899368 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:oldstable-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:e1a3130e41b13dbf891b47c3ae230d4ad3dd4ee8812d634617d67d9afb9c63e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.0 MB (7983818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8c7b5a3ce44323511e2d98140f10f74c53e42e7be627b58d615635a9120c388`

```dockerfile
```

-	Layers:
	-	`sha256:e3bac10978043edd984667b4a5aa2f92945d1502d7c68e09f0dc6ca26ab9d4e0`  
		Last Modified: Tue, 24 Nov 2026 14:03:41 GMT  
		Size: 8.0 MB (7976476 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:45c0de0ffad6101aefc5f728a3e7c99ecdca0129c1483d63ebfc22f0e4c4bcfe`  
		Last Modified: Tue, 24 Nov 2026 14:03:40 GMT  
		Size: 7.3 KB (7342 bytes)  
		MIME: application/vnd.in-toto+json
