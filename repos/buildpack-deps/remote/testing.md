## `buildpack-deps:testing`

```console
$ docker pull buildpack-deps@sha256:e20cbddc137ba3309509f0617c313f98d952a0856c4fb38bcf3c46f3f80ad981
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
$ docker pull buildpack-deps@sha256:da66318754eff05c1c72cc830f2d313c8cc352997bd60f623e5b786e6dd2877b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **315.7 MB (315717960 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78295a7b993a980d55c752ee554ac5bcfb901325f4e6c352d9ac83558577a32c`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'forky' '@1795392000'
# Tue, 24 Nov 2026 05:16:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 06:42:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 21:34:41 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:ad15e1ccf6667f0b5d63e5965cca3e5ec1c04c4e3f2c41af33d31b007d744dcd`  
		Last Modified: Tue, 24 Nov 2026 03:39:59 GMT  
		Size: 46.8 MB (46761292 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1143882d9322f3f9a5e283934cdafa1116ddb376b1373be2859f35ccd6fc0594`  
		Last Modified: Tue, 24 Nov 2026 05:16:16 GMT  
		Size: 25.7 MB (25652342 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa902717ac1e6162cfdd88e0a136bf97966259da8488a4ea77f525fe4f13e4b1`  
		Last Modified: Tue, 24 Nov 2026 06:42:26 GMT  
		Size: 74.1 MB (74067196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c64476727c2787f40f465e46f0aff87e8e1149a380fa9907cea11fa26bce0626`  
		Last Modified: Fri, 04 Dec 2026 21:35:16 GMT  
		Size: 169.2 MB (169237130 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:7c355becc13528e3709a5c7b3f56745e63275842aaf96a8f39d9398737ae453d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16756364 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f4bda4fe152da8b78a26b31586c2013e4de2bc4baabb6862a257d67af4a5733`

```dockerfile
```

-	Layers:
	-	`sha256:964e14dc50793f675ebd5592977151adcef4f5dd0b5fd389509685d4e1ae9f59`  
		Last Modified: Fri, 04 Dec 2026 21:35:13 GMT  
		Size: 16.7 MB (16746079 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:da8dc08f6b12a2eb5f41e3771683872f5d4541e061e4ca9640971ad61c5a1d31`  
		Last Modified: Fri, 04 Dec 2026 21:35:12 GMT  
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
$ docker pull buildpack-deps@sha256:203303aec54617d34385f9d9c8c2c8c0e17034d1307c25c35851f332d58ca33f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **385.3 MB (385319012 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61999a47cf56e27bec37e70562f165233f14bfcf8e333a12f6c29456aa2d5826`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'forky' '@1795392000'
# Tue, 24 Nov 2026 04:41:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:24:38 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 21:34:15 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:ad24eb7477cf6ec6782c9a4f3e0669cb79bb950b4d715dd6243dfd2cc7f5069c`  
		Last Modified: Tue, 24 Nov 2026 03:40:12 GMT  
		Size: 51.9 MB (51898500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:781446897aa3758123b6f39af00768eaca22b2b0844b2ee8e80b24cfa21f2438`  
		Last Modified: Tue, 24 Nov 2026 04:41:17 GMT  
		Size: 29.6 MB (29647169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7a00a4214059e685e5ab3e79dc3abda6cfd318cf7565117e841bdf688500423`  
		Last Modified: Tue, 24 Nov 2026 05:24:58 GMT  
		Size: 82.5 MB (82450479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e63566da33e82a08409b4cd5025ff9f26a30ac89bb00d1c3362b4d952f2b4de9`  
		Last Modified: Fri, 04 Dec 2026 21:34:56 GMT  
		Size: 221.3 MB (221322864 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:81a6509dc3db125312fe4914cd1087adb4e27ab7fe1478f46d2b1351ab37e343
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.9 MB (16937655 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55958e660d1872aae3e21225b92a48afe9117aedcaa85257c689c4848fc16ee3`

```dockerfile
```

-	Layers:
	-	`sha256:b24ac214ed778058999f17ffc94d1ec78e1ebba49a763bb0e1d668fc94045cf1`  
		Last Modified: Fri, 04 Dec 2026 21:34:52 GMT  
		Size: 16.9 MB (16927455 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d1e5790ec1a22908198d29e1ac047feac6ec7903132fb0d499d771b5c939371c`  
		Last Modified: Fri, 04 Dec 2026 21:34:51 GMT  
		Size: 10.2 KB (10200 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:testing` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:dd72917dfa4e65e8e5331403c54eefc2ecdb63964bb82ca6456a8a1efa6baec4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **383.7 MB (383653478 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e7219533e57d2905e2d6530474d2ed44923a973a1d33035b4449e5b08adc1317`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'forky' '@1795392000'
# Tue, 24 Nov 2026 06:51:43 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 14:03:25 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 21:34:12 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:8c9c871a59639f586eab4e27a4e6dde32d5de918c3c725dcf429285aa24641a4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 55.4 MB (55430740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e972f99456c6523626c70628380eebc3727e7c065093bd8b6cf7ac8785b35726`  
		Last Modified: Tue, 24 Nov 2026 06:52:08 GMT  
		Size: 30.5 MB (30539861 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:366145ec0cb581e04446f24449afbf9beca020bf59560e88131f87aec1f321ad`  
		Last Modified: Tue, 24 Nov 2026 14:04:12 GMT  
		Size: 86.5 MB (86499386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0c359b8c856a6c86f192452df892c6cd54e6ff1c2458ae886141c42b7f7c30b`  
		Last Modified: Fri, 04 Dec 2026 21:35:37 GMT  
		Size: 211.2 MB (211183491 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:ea58de7d967872c974f5d24208c04bff103a419fce2c3e2404cd3735d98d69bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (16973619 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfbe8e2d3ac48902a6c3567a8676aa09539c6fa487fb5fe7e87af38bc90cbe6b`

```dockerfile
```

-	Layers:
	-	`sha256:d9cb49f0b644b87c9aba435e9c49a75f5dfc4757f570c48fcd62beba8be7949c`  
		Last Modified: Fri, 04 Dec 2026 21:35:32 GMT  
		Size: 17.0 MB (16963367 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c676ac277547cd8af25d4f39f25cc1fb7aae3016c192c9c238f0e0b988c4fa73`  
		Last Modified: Fri, 04 Dec 2026 21:35:32 GMT  
		Size: 10.3 KB (10252 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:testing` - linux; riscv64

```console
$ docker pull buildpack-deps@sha256:e7e1f6b20a5b8f26a40a137eddf3354c536aba9c01116cb8f38d6adc8c88779a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **519.3 MB (519331223 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f224abb34c9d29b448223fb74dce4d0c5e676e03d19b940206041780f21b2392`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'forky' '@1795392000'
# Fri, 27 Nov 2026 01:23:49 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sun, 29 Nov 2026 13:51:29 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 05 Dec 2026 11:59:03 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:9ae642270aa4f1e1f8d23fee33eeb561a6e80628179606cfd2f855c39e24bc7d`  
		Last Modified: Tue, 24 Nov 2026 03:41:07 GMT  
		Size: 48.1 MB (48100548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e29622b526a2e1f142ff6b2ac965c08f0897435165cb85f1b793c3afdcc62f5`  
		Last Modified: Fri, 27 Nov 2026 01:25:30 GMT  
		Size: 27.5 MB (27531772 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:079ef001625069136ab7b9607d1b3e6b0df3176910949cab485200dc18cbb16f`  
		Last Modified: Sun, 29 Nov 2026 13:55:31 GMT  
		Size: 78.1 MB (78092678 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:895f0a546110fa8a461973d9f5a2252680b7f9d3849458638d1611bf88789d5c`  
		Last Modified: Sat, 05 Dec 2026 12:17:31 GMT  
		Size: 365.6 MB (365606225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:8f9435022522443069e46468acb069525136b344378b2379dc473bae2632efa6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (17044010 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:25ef1f9b489f4411349ba1c82226ff90b60bdf6355a30d69b4e62b9ed619c3f0`

```dockerfile
```

-	Layers:
	-	`sha256:4073bc50b0fe4079fef2dea42c8b76bbb543a6cf387455a168bdf96c283ee3bc`  
		Last Modified: Sat, 05 Dec 2026 12:16:38 GMT  
		Size: 17.0 MB (17033756 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ef11af6b3e37338ee9ef2acd718e1b2d991548c5ba98fd2f3865e86d694237d3`  
		Last Modified: Sat, 05 Dec 2026 12:16:33 GMT  
		Size: 10.3 KB (10254 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:testing` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:8e73d7ac376bb33ddfb6bf6674ed2ce8fc93f0d36d387c9d39af1753f787ec2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **347.8 MB (347758887 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0fbb54f958ea984403573b41c9799ce60d95cf6430a016e4ae32361620c037b5`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'forky' '@1795392000'
# Tue, 24 Nov 2026 04:52:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:41:56 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 21:37:01 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:a1c5eacac2275bcace23e821f0eb1d47f962bdcf22d863bf28709cb8b3953b7e`  
		Last Modified: Tue, 24 Nov 2026 03:39:06 GMT  
		Size: 49.9 MB (49863272 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4df43e56d4aaaa7b350b094f3202a2410c8a7766c010d1e11839c68a7bf90eb`  
		Last Modified: Tue, 24 Nov 2026 04:53:11 GMT  
		Size: 27.8 MB (27775262 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6689293e6ab97848a0f78f496f0429d7bb6b6532a1149a16738727f98aa1e8ba`  
		Last Modified: Tue, 24 Nov 2026 05:42:24 GMT  
		Size: 80.5 MB (80470982 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf47fde089a72404082a1ee9dbb3eb1d0e1c3ed928ac34db3eae69e5d4a35e82`  
		Last Modified: Fri, 04 Dec 2026 21:38:16 GMT  
		Size: 189.6 MB (189649371 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:79ebfb624ec5f066dc3e68803cfac8548bec037ce44b7484c4390f63bab0c1f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16776367 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9fc1d2bb3186690286e8f2695ac5952ce5db1845748042687904620f63b4a2c`

```dockerfile
```

-	Layers:
	-	`sha256:8f357ee37d6a7ff4f8f3fc433c6ea9f06aea3ce3063295eaca950875fd5b3e3e`  
		Last Modified: Fri, 04 Dec 2026 21:38:13 GMT  
		Size: 16.8 MB (16766145 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b8a8eafc00fc5000e39f54c382daf811ba8d5fb0c6f191d1e894d5717214c2d7`  
		Last Modified: Fri, 04 Dec 2026 21:38:12 GMT  
		Size: 10.2 KB (10222 bytes)  
		MIME: application/vnd.in-toto+json
