## `buildpack-deps:oldstable-scm`

```console
$ docker pull buildpack-deps@sha256:af860758459423af93cbcd54f0491e1e51b7e3b4eca4ff599304edf8bb1ec19e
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
$ docker pull buildpack-deps@sha256:f123a866a252f0a32dc928b395b295be2a2fa97d64562c03f90facaf8ac097a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.7 MB (125708518 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:945a6ec4faace58113275e4e3baf0850eace57e5132cb0de77b7f2a9bc8c0e9e`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:18:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:46:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:766fc48bba9e646f0893b8fb21c8c4ca716cc5619338ad7c38029678c716ec16`  
		Last Modified: Sat, 19 Dec 2026 01:15:02 GMT  
		Size: 44.2 MB (44241637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48861370a35c70ab0c13ad494c9cb012361f8f4666472169fcb043e6e50e8706`  
		Last Modified: Sat, 19 Dec 2026 03:19:01 GMT  
		Size: 21.8 MB (21769665 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4469759ae5a335c426bad8001b34907385a99d6ebb8d12fabd4118eff77fcaad`  
		Last Modified: Sat, 19 Dec 2026 04:46:41 GMT  
		Size: 59.7 MB (59697216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:oldstable-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:4fd585a9cffcdded19382490dd111314cffdfed04cef632115f2662dd59c1643
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.0 MB (8019179 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0cc83c6bc2d51ecb9342da330adacfecdbce0e0f4073ab2e1fd26bb2e9984d1d`

```dockerfile
```

-	Layers:
	-	`sha256:189db16ed70b9c8a83cee8ad787e5ee694877c365768eb08fa86c670c1f024a1`  
		Last Modified: Sat, 19 Dec 2026 04:46:39 GMT  
		Size: 8.0 MB (8011805 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:418ea0fcfeb60a49d3a4421d4817d20fcb269c774d290ba2f645e0be0fa76796`  
		Last Modified: Sat, 19 Dec 2026 04:46:38 GMT  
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
$ docker pull buildpack-deps@sha256:16660219b438362128eb645eb6de7a17dc913c0a6b424976084a0d36ec25789f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **140.5 MB (140498532 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2732ba25110bcb3ec39091209aeab095975d4557d8b7164a7f27df57c772b30f`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:43:13 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:21:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:7c43c7c39ec52ac0a1c2030ba9fad46d160831a4a01f51cad33512e855da174e`  
		Last Modified: Sat, 19 Dec 2026 01:16:07 GMT  
		Size: 49.5 MB (49515737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afc494102fedce1851c368ea4eeef26bca13b4ad68722485d58ce3b1cbfedf63`  
		Last Modified: Sat, 19 Dec 2026 02:43:21 GMT  
		Size: 24.7 MB (24703984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e8e9e36d255b2ef4cd5527092e156cd8c1ef374563fd7d38004c59dbb1238cf`  
		Last Modified: Sat, 19 Dec 2026 03:22:10 GMT  
		Size: 66.3 MB (66278811 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:oldstable-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:91b3f4a125702bc9abb79d4b69f66334c853033981ded330160d72d88cbeb98c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.0 MB (8013812 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e7d7a6eebe9a7bb306e2c681b1a5feda79ea84f008df8880ff0632639a25345e`

```dockerfile
```

-	Layers:
	-	`sha256:f2bb72ce7c4afad362a3684953e2230e46193999aa5caa55ff9ae3e057314961`  
		Last Modified: Sat, 19 Dec 2026 03:22:09 GMT  
		Size: 8.0 MB (8006525 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ce5567212b8f2ebbe6a301c070ba76a33941ed3b9a64c76045c32cb069feea3`  
		Last Modified: Sat, 19 Dec 2026 03:22:08 GMT  
		Size: 7.3 KB (7287 bytes)  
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
