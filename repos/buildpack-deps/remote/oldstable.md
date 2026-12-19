## `buildpack-deps:oldstable`

```console
$ docker pull buildpack-deps@sha256:7b33840603e93b1a5ce7bcca1ea536e8bfcc2c2916f176a361641678fb125e4a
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

### `buildpack-deps:oldstable` - linux; amd64

```console
$ docker pull buildpack-deps@sha256:d58d31e7fb9803d0479ba69caa3e077e2653152ab179caa7f8dce7405d60a1d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **348.9 MB (348888811 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f23e2d15b9de6536ef536729732dc5a4560ee10ebfc6ecb748b8d24f3deb0156`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:26:09 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:15:03 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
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
	-	`sha256:d55abb2a91a4b88cbfd3695edc4d0eb74534aa13938e03eff8cc3386bbdeac96`  
		Last Modified: Sat, 19 Dec 2026 04:15:42 GMT  
		Size: 212.0 MB (212049202 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:oldstable` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:98d74fcc27254f37d6b200eef94d52cd0e7a1b85978455220e2695a5ae6cd29d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16098764 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab63bfff815740458ccd1feb425182a0b960b61e09bf8a0248be810adf44e5c9`

```dockerfile
```

-	Layers:
	-	`sha256:8ffb1bab50315b2be1606d068afb37a1d67f70267d8c8ef5bb4a75498127ae2e`  
		Last Modified: Sat, 19 Dec 2026 04:15:38 GMT  
		Size: 16.1 MB (16088499 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:599177b396e982d82bceba3dd27a8aa488f666fb212a5990cbc8ec689444084e`  
		Last Modified: Sat, 19 Dec 2026 04:15:38 GMT  
		Size: 10.3 KB (10265 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:oldstable` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:91c1460d81fbb1f8eb4487a4a16e38a27d527c7fe5fb984273d8fb1fba6435d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.6 MB (301638255 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e606fd6263614c0a1e21e941d30ab5ef868c03e22624c47cd09a253bb63a9864`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:18:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:46:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 05:13:11 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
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
	-	`sha256:570372fe62aa55616a8167c41b3e5bf910cbe4c642273740601ced6e103714d7`  
		Last Modified: Sat, 19 Dec 2026 05:13:44 GMT  
		Size: 175.9 MB (175929737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:oldstable` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:6e93bdce963006165ae759f689712c937b776cea50872649f2c989c39bed044a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.9 MB (15893616 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b714e0ac178a008954e15a167dba13cbf93e19fad43ece02b3ad12f05c2d500e`

```dockerfile
```

-	Layers:
	-	`sha256:7458ec279bf2586398958daf542f700200fb84e6d902b3200e7c235bb692b9a3`  
		Last Modified: Sat, 19 Dec 2026 05:13:41 GMT  
		Size: 15.9 MB (15883286 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7711fd4b1108ae1a835dcb3c524870b833024a23d679b758d345113efa146eed`  
		Last Modified: Sat, 19 Dec 2026 05:13:40 GMT  
		Size: 10.3 KB (10330 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:oldstable` - linux; arm64 variant v8

```console
$ docker pull buildpack-deps@sha256:da0b484afcedc428ca30d455ccc6da5084eaa5bf44697404e35c5372b08f9e78
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **340.0 MB (339973157 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f586f06780099a25f031f236d4be98fca121e1ead068fde915bc92bdc6dcbb5`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:44:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:35:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:15:05 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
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
	-	`sha256:7ec7a37b2aa4aabd81422a07355eba1816572bde488ac81c5af85847c411079b`  
		Last Modified: Sat, 19 Dec 2026 04:15:44 GMT  
		Size: 203.6 MB (203573221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:oldstable` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:b8e18727bd2f175215854c4ff0b6fe82f49c70066d95c74ec8c30a06264af7c7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16127348 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:447ce45eac85ea92ad077b0a7796567f246bd330d07310aa92f10593b1284653`

```dockerfile
```

-	Layers:
	-	`sha256:e90088d80de9ecf5e8edac2bcbcb7b0065dd30c8651a361d861f6c08142d5dc0`  
		Last Modified: Sat, 19 Dec 2026 04:15:41 GMT  
		Size: 16.1 MB (16117002 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d8c207654aa34f9396d90cd3199bc46d18660a10ef677bee02a851dcc9b7f126`  
		Last Modified: Sat, 19 Dec 2026 04:15:40 GMT  
		Size: 10.3 KB (10346 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:oldstable` - linux; 386

```console
$ docker pull buildpack-deps@sha256:0d9a31898a33bf363c351bb50562c4f35a1478facf5f24072eaebae32a2c964c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **351.5 MB (351452697 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6007811789b0da38c16b9fb53a5b25ef1053b20a48503e1df99bf9aebd994b6b`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:43:13 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:21:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:15:06 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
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
	-	`sha256:215922c4240d848290d78c85ed5a909f493192bf4a19a5d2b394f0f909e10f5d`  
		Last Modified: Sat, 19 Dec 2026 04:15:46 GMT  
		Size: 211.0 MB (210954165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:oldstable` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:870268f7fc3ba7dbc2b6e6b9f69dff8f9c950a80597d34f21ed3bee4044f7dc2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16073382 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfd725881a110b792c864517579c367a74da3e0afc7f40fb39976496637dfd90`

```dockerfile
```

-	Layers:
	-	`sha256:b4f2a972e1e8eb30d013e3223ff9254c881dd0342f704f3d7be4649f74663e2e`  
		Last Modified: Sat, 19 Dec 2026 04:15:43 GMT  
		Size: 16.1 MB (16063138 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:638cfd1f8f27fc3239986891c8620f471f8b77d12f1f19b993ee1ef89a50eea5`  
		Last Modified: Sat, 19 Dec 2026 04:15:42 GMT  
		Size: 10.2 KB (10244 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:oldstable` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:75511b0918a194f07d1c23d949032ffe1a470c19310d6defc77fe11b1964f953
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **363.1 MB (363076549 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d7ea9bff7884012966ec092fdb482484723bc1a9bfe998837001821aa36d1223`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 04:46:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 11:48:16 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 14:49:03 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:3ca6c6372adfd8daad98d5b6cc189a99f9807303b30f3e05015b6e191c16b9ad`  
		Last Modified: Sat, 19 Dec 2026 01:15:23 GMT  
		Size: 52.4 MB (52366796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2810d6e59720e7322a93fdc426ed7c88aeb531c55caa57fbd5b42cc982872246`  
		Last Modified: Sat, 19 Dec 2026 04:47:17 GMT  
		Size: 25.5 MB (25515085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be248a8c16616a725bd3acf7c722e13f9a426c08d6de018ff91820b5ee2bbde9`  
		Last Modified: Sat, 19 Dec 2026 11:48:58 GMT  
		Size: 69.9 MB (69899420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:421b1c20a3cec17f3b884038892c48fa6cf37dc63f5ba792749a1524c65522fe`  
		Last Modified: Sat, 19 Dec 2026 14:50:27 GMT  
		Size: 215.3 MB (215295248 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:oldstable` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:26225ac052bf373c3445cfe44178fdbb674cee228c5f5ede9e037e6e6ddda4be
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16074609 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:76ee2b71e18bc02d682b302257f7f22cee06e5cd519b8885f10515c6e14b8588`

```dockerfile
```

-	Layers:
	-	`sha256:e5701a2e84f63c12d2392ff01b2cb44858afd365e38d175dcce99fa603494839`  
		Last Modified: Sat, 19 Dec 2026 14:50:23 GMT  
		Size: 16.1 MB (16064311 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f726227e0584e9cc6241995700814877f3d4cf5d90fc7c3f4f082244960ea1c`  
		Last Modified: Sat, 19 Dec 2026 14:50:22 GMT  
		Size: 10.3 KB (10298 bytes)  
		MIME: application/vnd.in-toto+json
