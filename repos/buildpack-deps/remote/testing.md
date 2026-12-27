## `buildpack-deps:testing`

```console
$ docker pull buildpack-deps@sha256:e28585c4871ec95f899f8262d6440ab40f385f8cd409ca4afa65c86021408f6b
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

### `buildpack-deps:testing` - linux; amd64

```console
$ docker pull buildpack-deps@sha256:4f1321fc842902216cf0aa5293a7316e03515f3dc295b061ac99113df94dcebc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **375.3 MB (375330680 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e6832eb0808a60055539d87052912782646bc10b33db609b771ab14a2ef5eec`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:40:50 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:26:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:15:13 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:7b481e7e6001646eaa921cee0ad876e53e1cffbf8bae9497c7ee0e3847f53c81`  
		Last Modified: Sat, 19 Dec 2026 03:26:34 GMT  
		Size: 80.6 MB (80586853 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ebf7702762bd52ed7a8395815981b7d18e42f6c3113a03d4fc89f97f7d48fee`  
		Last Modified: Sat, 19 Dec 2026 04:15:53 GMT  
		Size: 214.9 MB (214870994 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:f131fd04da673eb72be9a7c63c5d3a5e9a88c556a5e55c96e76548bbc3f8903d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.2 MB (17240582 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44dead49a3dde9f128763c1eee7300db9d520e542deb45fcc057d6812426d808`

```dockerfile
```

-	Layers:
	-	`sha256:72c11626dac68aa80ee3b983396275aa9a9357424ccf629e1f14fd7d9d4ea82a`  
		Last Modified: Sat, 19 Dec 2026 04:15:49 GMT  
		Size: 17.2 MB (17230360 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c39942f0b0a448168cbd68a084f93843c1f4ce5b00b22e6739c51dea47ca25ed`  
		Last Modified: Sat, 19 Dec 2026 04:15:48 GMT  
		Size: 10.2 KB (10222 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:testing` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:e52582ed4e9299a6eaf6ba73ace79e7c4a7071acf2816dcc00752d76dcfef3e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **309.5 MB (309490284 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2be0edb32b0e703ce435bae0e0ce4a3bdc4f5831b51420845153e644ca75b128`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 03:19:10 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:46:28 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:13:32 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:fbe855d998d722dc8a2a182e06628d1d419e718d4780e6b72d99b94ac80703b3`  
		Last Modified: Sat, 19 Dec 2026 04:46:50 GMT  
		Size: 74.1 MB (74070352 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5863eb5f7c1a1a97e5c019bedcfbe22bf15eab0be273b0c2ac05925af57fec8d`  
		Last Modified: Sat, 19 Dec 2026 05:14:06 GMT  
		Size: 162.6 MB (162629221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:8c598bb294a56f5147eaa06e8f6f6cd0e9c3269c5789dee486a9faa22437053c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (17014629 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35208e83803388f2427b82638d47203e286badadb3bc4fa07e5719dc1282633c`

```dockerfile
```

-	Layers:
	-	`sha256:3337477f59511fe43994bb0901a8c4804e268b2b1b9bd4099e22ca4692f51c3e`  
		Last Modified: Sat, 19 Dec 2026 05:14:03 GMT  
		Size: 17.0 MB (17004344 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c776b40504a5240665c81b986d30877a95fef43536c089135d12e2a8dad1f70d`  
		Last Modified: Sat, 19 Dec 2026 05:14:02 GMT  
		Size: 10.3 KB (10285 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:testing` - linux; arm64 variant v8

```console
$ docker pull buildpack-deps@sha256:250644941d56d1c699a652463f4239c9a32fd5f89c69ad39b44fed391c13aad7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **356.5 MB (356468609 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3135736e626b8f65c5918e5672dd2ff4769c1e120953dfcbae0f5f126817d105`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:44:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:36:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:16:44 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:25d0ccd203c732590da1c989aeeee236ec82f45f83a7762b2784afd232ba1587`  
		Last Modified: Sat, 19 Dec 2026 03:36:29 GMT  
		Size: 79.0 MB (79025999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e9730c7444a66f974fe9b432a715c77c4217772f14c7afbb3916cb895b2827c`  
		Last Modified: Sat, 19 Dec 2026 04:17:25 GMT  
		Size: 199.7 MB (199702271 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:47a5a0679975b90b5a8949da1ef63e09c0a584926682e8e9e5e8850a4aab439f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17344114 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9754912916f4445d8643165716ee4b889d4a8ed33fa8cc2457260cb232a1b2c3`

```dockerfile
```

-	Layers:
	-	`sha256:edaf88e287fce88cd6aadf26b913a70d43acfe00af1049ca91598c608924dce9`  
		Last Modified: Sat, 19 Dec 2026 04:17:21 GMT  
		Size: 17.3 MB (17333812 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:08a7c55a9ce9b3e6faf79872013a8482ae58357a37cfc6e55bb9d0b473d62483`  
		Last Modified: Sat, 19 Dec 2026 04:17:20 GMT  
		Size: 10.3 KB (10302 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:testing` - linux; 386

```console
$ docker pull buildpack-deps@sha256:81c3a94d1038512921a50c8989e0d66989486e784294a06217fea54f8c5925d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **378.2 MB (378166787 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ffdabc515ab091b64caafbb213a584a35a6b63eb6560120165e9f284174c25ba`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:43:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:22:13 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:15:28 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:1c9d441a21794082450e3ca27ba59741d07e9dedd1126bbf99c6ed5d37e32e1f`  
		Last Modified: Sat, 19 Dec 2026 03:22:36 GMT  
		Size: 82.5 MB (82489344 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d93f3848c87dab20cbf46fc6103c58077d59ed7ab32d3753455de4d6ae9375e1`  
		Last Modified: Sat, 19 Dec 2026 04:16:13 GMT  
		Size: 213.6 MB (213631166 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:3f16a0f89e53e6126e9d79ecaf273adc3ba6a0a9ec08db30cf75126cf8ff660a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.2 MB (17204373 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f63809d0921c844f7d5d99c8a932ab13dc53d0d797e6c3ea94efaa6fcc91ef13`

```dockerfile
```

-	Layers:
	-	`sha256:73a405b6c61b17722c6b567500cc5a6c116b96877b403b927de5cada9d3260d4`  
		Last Modified: Sat, 19 Dec 2026 04:16:09 GMT  
		Size: 17.2 MB (17194173 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8c114bb926cf79fa203e89c97afb17b9e97a76aaf72b6a2db35ced16a44a8c59`  
		Last Modified: Sat, 19 Dec 2026 04:16:08 GMT  
		Size: 10.2 KB (10200 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:testing` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:6e742302b14140c35f862ae22cb7af3d3bc0669153d88b383ffbdcd48089ecfc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **375.9 MB (375921043 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d244e8f4c9a81982f58449232e34c8c2c5f1116e19fb329fda81fb6718aa9bb2`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 04:47:36 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 11:48:30 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 14:49:20 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:9e0b3b767a7f499658be8db255b70589ed6836b6b45a2313ddd9d2461175821a`  
		Last Modified: Sat, 19 Dec 2026 11:49:26 GMT  
		Size: 86.4 MB (86384151 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea6cc76c25bb2bbd72061d81da3b99660077de01562844fb0e395a99c0beaac0`  
		Last Modified: Sat, 19 Dec 2026 14:50:51 GMT  
		Size: 203.2 MB (203172431 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:cfcb44f97cc657ff2f4e252650e196a583eab3065978b54d9f9dc9be09af01b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.2 MB (17239928 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f253d8c7f3b4149f98fef5f32543683d7434e852d59225a100d370dafe5c206a`

```dockerfile
```

-	Layers:
	-	`sha256:506356a66f9f73cc1a9eff7fbfb7b6cf920cf5dbf9aba83508a23bb66198b262`  
		Last Modified: Sat, 19 Dec 2026 14:50:47 GMT  
		Size: 17.2 MB (17229674 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f43ecc32d773c78fab84a7a2284644467aec5550b39c47e1a475e8568ee2c1e8`  
		Last Modified: Sat, 19 Dec 2026 14:50:46 GMT  
		Size: 10.3 KB (10254 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:testing` - linux; riscv64

```console
$ docker pull buildpack-deps@sha256:1005a1e6b27f8485efbd39901eda8c026218b884148d4b0143a87a0fae8c9bcb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **522.3 MB (522346285 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3757918dde2b81dd516332da72ed2465a5b17f27f00d089c63bc6c22e2e52f5f`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'forky' '@1797552000'
# Tue, 22 Dec 2026 22:51:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Thu, 24 Dec 2026 11:20:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 26 Dec 2026 21:21:23 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:86fca92b4aef6c35b5af4be82c8a17db30ae4249e93d5dcbbe921fb84257bc00`  
		Last Modified: Thu, 24 Dec 2026 11:25:02 GMT  
		Size: 78.8 MB (78792710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec0376d6526820547e42b1c52f0b5be341a48ce4663bc7b2f7f428856a03f74d`  
		Last Modified: Sat, 26 Dec 2026 21:39:51 GMT  
		Size: 367.5 MB (367512272 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:94477cdc70ff24d87bca0460a1ef84dc7c3b86cfbf6fa1670f7be2ef965eedd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17315053 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2dba68d1adbb4b15888c5a944e1bd038d15c4e95c6d484a18514699ef5c86022`

```dockerfile
```

-	Layers:
	-	`sha256:c3b48033a2a680a4a280ec4b477e1aebd88d7f2582ae1c0cac2b5504e41418b6`  
		Last Modified: Sat, 26 Dec 2026 21:39:00 GMT  
		Size: 17.3 MB (17304799 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1e6e5b7bc7685b29eaa93dc560d301eca6558f5a6f0773c627561acb51725fb4`  
		Last Modified: Sat, 26 Dec 2026 21:38:55 GMT  
		Size: 10.3 KB (10254 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:testing` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:0d59bec16e9377f6de0912aa6a23b236573c874677ff3258f5ae191870a15ef1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **340.7 MB (340721817 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab6e65209470e949e5cbe47a13e3436322806f73a4d4b6debcb84a5d2fdf810f`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 03:21:27 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:23:47 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:11:44 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:0881848a826dc91e602807b19a27498ba99b74e74836082dbb0f6405d2435a4f`  
		Last Modified: Sat, 19 Dec 2026 04:24:23 GMT  
		Size: 80.3 MB (80298592 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b81e295f2535645f01542e32af8e7708fa0933077d120cd92304c9999e03931`  
		Last Modified: Sat, 19 Dec 2026 05:12:34 GMT  
		Size: 182.4 MB (182379446 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:c30c4fc22397c715e9153faa892422a0317f7141a81b4de0b5c9864458fcb8ea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (17039509 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:20f590a7fe528879e857a6dcd8fa3c04a127195f3d86591a737661985171823d`

```dockerfile
```

-	Layers:
	-	`sha256:dec459637072ca555f0aac1fb0ad4c044e35904a9dfddda2d679c84196d8a7c5`  
		Last Modified: Sat, 19 Dec 2026 05:12:30 GMT  
		Size: 17.0 MB (17029287 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de40156c7183eb10e33e638dc3195493ab55a18d832502f559d82a267d7fd70d`  
		Last Modified: Sat, 19 Dec 2026 05:12:29 GMT  
		Size: 10.2 KB (10222 bytes)  
		MIME: application/vnd.in-toto+json
