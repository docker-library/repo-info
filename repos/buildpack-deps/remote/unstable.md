## `buildpack-deps:unstable`

```console
$ docker pull buildpack-deps@sha256:f650f7d390ce3c8a25cbd8ab25d2c2041b832f46ef2f5cd195c8434caa116119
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

### `buildpack-deps:unstable` - linux; amd64

```console
$ docker pull buildpack-deps@sha256:c2b1f6567d619e103ade4c40111d831cdd41beed5d710fe0122e256372459fa7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **387.8 MB (387847932 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:729bc93af79cce23cc0001f77d1bdc7777bfba3c5d7ce6f3b1972b1079f3baa5`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'sid' '@1795392000'
# Tue, 24 Nov 2026 04:39:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:21:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 21:34:18 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:b4bf59dc11d7745e5ddcfcb9b9a074170e9b2ccc7ede1d4670741b1fa0d98245`  
		Last Modified: Tue, 24 Nov 2026 03:40:37 GMT  
		Size: 50.9 MB (50936743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4de6b24fe48c1cd81c1befb37d00d2abbe8f9b1386596d24f87aac96d757087d`  
		Last Modified: Tue, 24 Nov 2026 04:39:30 GMT  
		Size: 28.6 MB (28648842 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a3587b8e5ed77a8e5bc790034188109f39589750338b5912763a913c127273c`  
		Last Modified: Tue, 24 Nov 2026 05:21:30 GMT  
		Size: 81.5 MB (81538131 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd9039423f100ee907cf4c6b6e5a3029218567e8c594a893da73e6e13be75878`  
		Last Modified: Fri, 04 Dec 2026 21:35:02 GMT  
		Size: 226.7 MB (226724216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:unstable` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:889ffe047e0b37be4a3ec73b8c549d1dc90c5e23502f346dcda182e763e2fe58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16945153 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9be7bd1974883c5c7548442317392a103503909ef489bfb8041f0e1abc464b2`

```dockerfile
```

-	Layers:
	-	`sha256:b08820fce066a636ffeaef27aa21f424521714990a4f315eeac7175cdca96b8c`  
		Last Modified: Fri, 04 Dec 2026 21:34:58 GMT  
		Size: 16.9 MB (16934939 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:170d729f4d27204b10aff9e5810c7741a4fc2d747e0c8ae1733b98da64bad436`  
		Last Modified: Fri, 04 Dec 2026 21:34:57 GMT  
		Size: 10.2 KB (10214 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:unstable` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:3663f48ed67422a5f5ec294d5e87c0e121782cceb73f65eb7c04d267603f0730
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **323.0 MB (322959549 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:46c436c8205bfb91a3913988eff13a76fbf758bdadcd1fb6718d1395dccdf8e6`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'sid' '@1795392000'
# Tue, 24 Nov 2026 05:16:13 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 06:42:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 21:34:45 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:d7f021a986c64fa1ab08f219963745c6a93cb79d5f788eb61a6d99af1cd002f5`  
		Last Modified: Tue, 24 Nov 2026 06:42:26 GMT  
		Size: 74.9 MB (74885591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4918293aa2c351d0c12204c7cf1c8b71594598fd48af13b78bd494013dfaa754`  
		Last Modified: Fri, 04 Dec 2026 21:35:20 GMT  
		Size: 175.5 MB (175504379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:unstable` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:2f8e48d6a4bb66e83c21df5586fdd68e9a98c99cb414a9c736a3bd32587371bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.7 MB (16731238 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc220c42f2429116d515a02f1ca7e86ca33d7d5a70f358bb77c02089d59a684c`

```dockerfile
```

-	Layers:
	-	`sha256:f3e0893edf068d7a56d061415d7a1f98963f77a2e553029a2c0c8bfe91012fbe`  
		Last Modified: Fri, 04 Dec 2026 21:35:17 GMT  
		Size: 16.7 MB (16720960 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:23de47d652509d6eb3093ba31c2cdf8496f1a3f683a34de04889a202f5c268e2`  
		Last Modified: Fri, 04 Dec 2026 21:35:16 GMT  
		Size: 10.3 KB (10278 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:unstable` - linux; arm64 variant v8

```console
$ docker pull buildpack-deps@sha256:47fb4af00f0e1b828be1682d82432206f3d039d4b9e1423b3a95046c0286244e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **371.7 MB (371684971 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4e649b556bd8d4ebe5e1ebdff2fd0cdccd725ea13d06b4e1b9106978a169e525`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'sid' '@1795392000'
# Tue, 24 Nov 2026 04:43:31 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:33:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 21:34:20 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:e0251d745f256ccdf7e2644516fa7dcb9490b66fb6c78c0179db84762ba3a203`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 50.1 MB (50059613 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afadab468b21c12cf81914472f5a2f1fe467e4c34110a9cd5f2b16cdfc3ea200`  
		Last Modified: Tue, 24 Nov 2026 04:43:41 GMT  
		Size: 27.4 MB (27433927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6eb2b49c355db1a454d14a5b6f20b39a3563e48c4afb6eec8f8efd942ddc308`  
		Last Modified: Tue, 24 Nov 2026 05:33:32 GMT  
		Size: 79.9 MB (79876741 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2ddeb43343f23b6d3396dcf4b4b6d623c70762e32e1143daec0d23125afcc9b`  
		Last Modified: Fri, 04 Dec 2026 21:35:02 GMT  
		Size: 214.3 MB (214314690 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:unstable` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:7fe9a37b9cfdc13736e841dac8a14d27cf2c55180b9882edea24779c67e8d76a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.1 MB (17050934 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e57897cb7efbc6643ea2db3eca90361f251348297016909ccdecec8dd4ca38e8`

```dockerfile
```

-	Layers:
	-	`sha256:ed33aed3084ea1fe8b69634422431583eaa1e1f91ed5a78cf7d08846ef8dc15a`  
		Last Modified: Fri, 04 Dec 2026 21:34:58 GMT  
		Size: 17.0 MB (17040640 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d7e8fc316962994feee22592741483e317f59246aaf4178e87f2a2d20c3e839f`  
		Last Modified: Fri, 04 Dec 2026 21:34:57 GMT  
		Size: 10.3 KB (10294 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:unstable` - linux; 386

```console
$ docker pull buildpack-deps@sha256:51c7c6991c3348af031f5e430011417b705e26c2593b5449584ff2ae04f59dbd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **393.2 MB (393180112 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc8940bb6349e3772dc8a253d82f79a8bc3403cdcdb46ba025bb8faca5e48b74`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'sid' '@1795392000'
# Tue, 24 Nov 2026 04:41:08 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:24:43 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 21:34:25 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:969e1c2f261b5bca66bd13ddddbb2881de35df7f439d5d7fd57b892acdb23da5`  
		Last Modified: Tue, 24 Nov 2026 05:25:02 GMT  
		Size: 83.4 MB (83414444 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2143a337d331e5e37387bf2530b24d454ac78fa91d54769e556e4fccda84373e`  
		Last Modified: Fri, 04 Dec 2026 21:35:11 GMT  
		Size: 228.0 MB (227985147 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:unstable` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:418df49945bfd067e93aea86c53d522244b8fed6e10b17f3fa0de4adc6b77308
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16914140 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65b984a1f98674f28d33090c5d716b56b290a110b0135c04b55e0ce2cf0d39d4`

```dockerfile
```

-	Layers:
	-	`sha256:efcbba06f2861a7cb50c3f4b9a39d3dbaff09441ab79440c83cb5adb44eb354f`  
		Last Modified: Fri, 04 Dec 2026 21:35:07 GMT  
		Size: 16.9 MB (16903949 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:581585dfeae2d044db44869caaca81606e1f70072336c80f4127ce103a3cc42a`  
		Last Modified: Fri, 04 Dec 2026 21:35:06 GMT  
		Size: 10.2 KB (10191 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:unstable` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:49b63691f56271fbf18aec9d67c8a4997304b3dbc98dec0d76f8e5632d52d796
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **392.9 MB (392908172 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f0497478605f0a5cc54c1522e8f5a175f59fa3ef41858782b56b6933bb24d56f`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'sid' '@1795392000'
# Tue, 24 Nov 2026 06:51:43 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 14:04:31 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 21:37:20 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:31045d3057965cf32866c5dc3f65539bb5ec99589e1a3a01fec6487bf600a827`  
		Last Modified: Tue, 24 Nov 2026 14:05:18 GMT  
		Size: 87.6 MB (87551330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:217419e1a00c243db396511ddf28d02621716ff401ee2345b3a8e90504e9eb77`  
		Last Modified: Fri, 04 Dec 2026 21:38:47 GMT  
		Size: 219.2 MB (219248334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:unstable` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:d4826fb2c6f7bd13e1bee63492d6e5bc4bd44131dd43f7b8da520ec280088eae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16948464 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f5ed5ad7027d64f565aae70cc6b85b4012febe32c420814b2ab14b36c1827191`

```dockerfile
```

-	Layers:
	-	`sha256:0c30b9d625184f2c81f9d16a6122ebaaa1705db6d7e1c1ecd429d25b9c7a240b`  
		Last Modified: Fri, 04 Dec 2026 21:38:43 GMT  
		Size: 16.9 MB (16938218 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:60bbffc8261a7999cb030f37627dd7a54e7e204592ae40654772c33711e13229`  
		Last Modified: Fri, 04 Dec 2026 21:38:42 GMT  
		Size: 10.2 KB (10246 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:unstable` - linux; riscv64

```console
$ docker pull buildpack-deps@sha256:23a286d215e938881c5172c50250557a4e45dc4972c4ab109761cf5450ce99f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **526.4 MB (526432641 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc80c943456a694c2aafe99f73775a1c718390b125dd369d6ccfe33772bc5b0e`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'sid' '@1795392000'
# Fri, 27 Nov 2026 01:27:28 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sun, 29 Nov 2026 13:58:40 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 05 Dec 2026 12:24:42 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:8fabef8421e9c9153c8471f42b874c81a81fea87f63583cc47d69e67122d1ac2`  
		Last Modified: Sun, 29 Nov 2026 14:02:44 GMT  
		Size: 79.7 MB (79718092 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5953ad79aef0faf367f3be2198ee3ce62bc61812b87fd73c4cb70e1ef9aeb80a`  
		Last Modified: Sat, 05 Dec 2026 12:43:50 GMT  
		Size: 370.9 MB (370931888 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:unstable` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:5e522bf86d8873d81bb28de7ae6252c3dd773fff0def97324eca56e4769bf23b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (17023508 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f87c7aa3e2c2ca81b4b263af55f470fd5b62110508604d7e9bd1baeac7910a41`

```dockerfile
```

-	Layers:
	-	`sha256:311ae3cecd574e5a7f1ee04fcaac558eb2cacb9d33e786f23a0489b1d4cf29fe`  
		Last Modified: Sat, 05 Dec 2026 12:42:55 GMT  
		Size: 17.0 MB (17013262 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7def2d55005ce555a9f23d4c05427169e0c2493149183f8f504a6bf9b80cbe9f`  
		Last Modified: Sat, 05 Dec 2026 12:42:50 GMT  
		Size: 10.2 KB (10246 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:unstable` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:d0f0cb9544100cca24c930844941fd0000dd9af4297ef86a5fba0ce1d8118c47
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **354.9 MB (354899840 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63ec1f9bfea6a637f6654f0a942e81418d441622246143966cfd067a2a75a55f`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'sid' '@1795392000'
# Tue, 24 Nov 2026 04:53:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:41:55 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 21:37:27 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:c170c195566ba38f5d5d7999d4839980911ae21ea9d99c90f6fe5e8178091d50`  
		Last Modified: Tue, 24 Nov 2026 05:42:21 GMT  
		Size: 81.4 MB (81353463 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c61ea6639d2b9eb51a684003c53f49569b9fdb183907922330a42a0d9a89865d`  
		Last Modified: Fri, 04 Dec 2026 21:38:42 GMT  
		Size: 195.8 MB (195754201 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:unstable` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:8c663c0f6b99e41ebe198841d4aaff015b7195f2650e467e826788cbbc2b8e8d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16751197 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b205d347dedf38612a69d968d5a69a19dc1bb6c2c28af1dba4cd24b50e495303`

```dockerfile
```

-	Layers:
	-	`sha256:0c82b98cb4f992530fb35da9727ee862a3758297a57a5cde4d59cb1f1a091696`  
		Last Modified: Fri, 04 Dec 2026 21:38:38 GMT  
		Size: 16.7 MB (16740983 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f07a7c2cb1a222230ee5369db8b795df801236c882868ab379641d6ae0dd909e`  
		Last Modified: Fri, 04 Dec 2026 21:38:36 GMT  
		Size: 10.2 KB (10214 bytes)  
		MIME: application/vnd.in-toto+json
