## `buildpack-deps:jammy`

```console
$ docker pull buildpack-deps@sha256:db25bd3b60b73e1081e151e2fcdcd584a02ea5a5178bf251fd34bcac628549ee
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `buildpack-deps:jammy` - linux; amd64

```console
$ docker pull buildpack-deps@sha256:310faf58e77251125f23b9ac3dbba687985310cb0780386d92e3443ee4a586e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **254.2 MB (254229684 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f90602eb65144cdcd4336016dcbd3931bbd32fd2a7aff9c03769de9a2a38548c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:09:54 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 04:13:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 21:38:55 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba289bf7917cc3690a1d142485d35c2c92979a691772ec44a0a9ea481ea0619a`  
		Last Modified: Fri, 20 Nov 2026 03:10:02 GMT  
		Size: 7.1 MB (7067016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c29867e9a672253eb57456d7c5091dbf0aedce49dabf10e4abeff430caad5d1`  
		Last Modified: Fri, 20 Nov 2026 04:13:37 GMT  
		Size: 39.5 MB (39509546 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e48ac7a3789daccab5705ff1627890498fd58b87b4ce34faf687298697d5b2ee`  
		Last Modified: Fri, 04 Dec 2026 21:39:28 GMT  
		Size: 177.6 MB (177583307 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:ebbb823b1373459e97d7a9589cdce6e9cf4e9880c4002dd49b603b1945d0d1a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.8 MB (11836649 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0edd3a683deeccba9236e344b06f33cefd21278a2333500ea8a51366e1164240`

```dockerfile
```

-	Layers:
	-	`sha256:4b552b478dde2c3c5586fea0a8f177c6b5070b22100bbfdbaf4cc1fd0da9fb77`  
		Last Modified: Fri, 04 Dec 2026 21:39:25 GMT  
		Size: 11.8 MB (11826413 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5331b7784905159c1ac25751526ad2d279c011be0af01ac739a4ddfa479c969a`  
		Last Modified: Fri, 04 Dec 2026 21:39:24 GMT  
		Size: 10.2 KB (10236 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:jammy` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:1d7f280d86e2991c21ab3d995c30f6f69ebb2f05373dba99906ae22e5620ed91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **220.7 MB (220703195 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:393f6ad6db4bb5710b05bcd3e2403e020b46c4f5f8998133f68dd2e42ae8df25`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:40 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:40 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:40 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:43 GMT
ADD file:a872ab0d3f28a3797c7da6e33a8d7923099a6907c527b58bce44bfad93c122dc in / 
# Tue, 17 Nov 2026 09:18:43 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:10:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 04:14:01 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 21:37:31 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:2fde5ef6b5929fd5892e075a0de0ae7f80762734f112b1892524a5acebc87144`  
		Last Modified: Tue, 17 Nov 2026 10:29:18 GMT  
		Size: 27.2 MB (27174737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d65bec29613007dd234f1af09d77693df4f8932b423186e8d5d177bbeeb4bb3`  
		Last Modified: Fri, 20 Nov 2026 03:10:14 GMT  
		Size: 7.0 MB (6968033 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1b7656961d622e1966ae692094159dce97e90fbbb8e61eaa36953de2d4ea837`  
		Last Modified: Fri, 20 Nov 2026 04:14:15 GMT  
		Size: 42.3 MB (42282524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:282645e408b2eec073ce54f17232e85c64996d90d75fef846e1c90a0d78504fb`  
		Last Modified: Fri, 04 Dec 2026 21:38:00 GMT  
		Size: 144.3 MB (144277901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:40b8bab484b2e5dcc3a06d53e418645ea22eca230ef3f3009db6817a87dd3f1e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.6 MB (11625923 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70fba2de1286d5ffc25ca5cc1a5058baffc709a333dc53af7a68b86e55ea6121`

```dockerfile
```

-	Layers:
	-	`sha256:a09bcc0dac3a769f378d3e2fa6cb95a5d3e8cbb2c67d6e389b0d8ba477b3efec`  
		Last Modified: Fri, 04 Dec 2026 21:37:56 GMT  
		Size: 11.6 MB (11615622 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:684df28e75f6b8c1d79fd9fe398992da8ecff7f96b09517e22847ed96477f8ec`  
		Last Modified: Fri, 04 Dec 2026 21:37:56 GMT  
		Size: 10.3 KB (10301 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:jammy` - linux; arm64 variant v8

```console
$ docker pull buildpack-deps@sha256:d1a0700e94ba4e9ef541e3a977ef8c6e73b299daeabdf2aa274270b950c94d10
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **245.7 MB (245656113 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:142eb52ebc973925fd43f93de5e6ce18acc8363f4837bbcbbb62983741fa9c55`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:10:17 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 04:13:44 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 21:38:28 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc4aad13eb428c7c52aa688d043cc7b27ecee97beae97d644adaaceafc6294c4`  
		Last Modified: Fri, 20 Nov 2026 03:10:24 GMT  
		Size: 7.0 MB (7021928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f54eca1250102a06cfafa108217bf11261785ab2d010da77b66d473eaa48edea`  
		Last Modified: Fri, 20 Nov 2026 04:13:57 GMT  
		Size: 39.4 MB (39439275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7ab2e0a6fae1ce98a9e6934728455481c3ea00cbb36342c5b9de8f6d2936a5a`  
		Last Modified: Fri, 04 Dec 2026 21:39:01 GMT  
		Size: 171.2 MB (171193509 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:c7e8dde8a34d21b38da1cb4dfec7a566f7d44661eee6a21e2d4bd8b215e686fd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.8 MB (11832396 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d48a24069390f7d012c347db53815f1bbd8c1db8ddff88bfaa67e079c8c1f09`

```dockerfile
```

-	Layers:
	-	`sha256:5d8b9bb3337fa2d910342e7a47fb9db3f5bea22f303a63f0162c40bf0ed2655d`  
		Last Modified: Fri, 04 Dec 2026 21:38:57 GMT  
		Size: 11.8 MB (11822080 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d91119270a7180ed3fb9c2bd0c9937ded3dcffaecb9ae93482df0a70a1f0de9f`  
		Last Modified: Fri, 04 Dec 2026 21:38:57 GMT  
		Size: 10.3 KB (10316 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:jammy` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:2adc6ecf2fca3f73c691cd4ce09d6344f20801205cc2236879d4c6eb205fbaea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **275.7 MB (275698871 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2db8e3058b5ef742d6968726b7c11819f072b7b22511a9c03d9c50723afee94d`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 17 Nov 2026 09:20:22 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:20:22 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:20:22 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:25 GMT
ADD file:864e29ad8b1d92dce321e0401fe4ef4bbac836267e9967e73cb6394dc831cccb in / 
# Tue, 17 Nov 2026 09:20:26 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 04:27:59 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 05:55:54 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 21:43:40 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:a7ab357fd9dc2ccd4042230501ebce1346ff82314b13a35f8a4382786359aba5`  
		Last Modified: Tue, 17 Nov 2026 10:29:26 GMT  
		Size: 35.0 MB (35021662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2d091d6bff914e427865c2beafb72a89c485609b6a9241269790526ad6d1ee7`  
		Last Modified: Fri, 20 Nov 2026 04:28:16 GMT  
		Size: 8.1 MB (8147616 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79636d0a78692cd1578783f667cb02e337de653f5ad5d5b76d5fe090928f7ac7`  
		Last Modified: Fri, 20 Nov 2026 05:56:30 GMT  
		Size: 43.8 MB (43802953 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52a45f6a4eaef2bb48eae1a950203430bb396f6a17a07552d9e9928476375064`  
		Last Modified: Fri, 04 Dec 2026 21:44:59 GMT  
		Size: 188.7 MB (188726640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:511c6283bf0e27e02227c322d16effc8b9a1ec43fa89d9ccc2fa5d962373b1ea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.8 MB (11796047 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fbacf4c59e4299b224f58690eefb5e37e6222099a0c7ed76d48c0c5276d4ec5a`

```dockerfile
```

-	Layers:
	-	`sha256:f80eeca819332d607a04df8a36c237c0691ad1e3d25a2d51661fd53d058f4aa0`  
		Last Modified: Fri, 04 Dec 2026 21:44:55 GMT  
		Size: 11.8 MB (11785778 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f056f7225309895de65d76583693310faf389d33067806a348ba324e743960d9`  
		Last Modified: Fri, 04 Dec 2026 21:44:54 GMT  
		Size: 10.3 KB (10269 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:jammy` - linux; riscv64

```console
$ docker pull buildpack-deps@sha256:49242da4f23a2e5717c25e7503337ddabe52780c0da3325a186345c3c75fbfc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **279.0 MB (279015639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2444f1739756dc7ba74696e994eaa36adb21cf5acdc10d3d83305e4bc76cc7c5`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 17 Nov 2026 09:48:46 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:48:46 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:48:47 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:49:47 GMT
ADD file:5cb55490ea5f3b03b8adabd666a708215955e91df90b627429a5fd2bfc0b56cf in / 
# Tue, 17 Nov 2026 09:49:52 GMT
CMD ["/bin/bash"]
# Tue, 24 Nov 2026 06:36:17 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 27 Nov 2026 01:35:05 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 05 Dec 2026 13:12:19 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:57f7480e5d470d9469c16ae82de1e28ee3e3a55326c6c3318db95aeace42add5`  
		Last Modified: Tue, 17 Nov 2026 10:29:33 GMT  
		Size: 27.6 MB (27618859 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5aa88174789ae5df45b7644617411dd9729562614526dcc816beda933be3ae4a`  
		Last Modified: Tue, 24 Nov 2026 06:37:20 GMT  
		Size: 7.1 MB (7074312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f815151f05adaedcfb3cb381c048441d341a654b31aaefd3100d2f8840dc544`  
		Last Modified: Fri, 27 Nov 2026 01:37:35 GMT  
		Size: 42.3 MB (42333862 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93b3d6bbb615bd71722a4c7b80c16e47a4b7595cda5f01d417b60c49171f2449`  
		Last Modified: Sat, 05 Dec 2026 13:22:48 GMT  
		Size: 202.0 MB (201988606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:6959643bcce15d4de28dad88d490222a733687c086f81e0f183f86d7234bb2d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.8 MB (11778403 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6b0a67cf981182c7a73806b6aaf64ba91eea264daf6c87ae456f272b36263bd`

```dockerfile
```

-	Layers:
	-	`sha256:a84a9115937fb1ef460020d554045be27880ed3b400978cda6755cce8d897e37`  
		Last Modified: Sat, 05 Dec 2026 13:22:18 GMT  
		Size: 11.8 MB (11768134 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1480ffa5e413c42f21973ccf0532119daabc2145ee773625808aa5099fe2068a`  
		Last Modified: Sat, 05 Dec 2026 13:22:14 GMT  
		Size: 10.3 KB (10269 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:jammy` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:55ad32485efda7afbcbef855b76da76a3c1ef103a5f809a4a20faab84cb98159
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **227.9 MB (227905805 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4aa439fb056a35f2ffbfd7e4d003583bc26d0ec39860999b5caac29c33bff664`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:34 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:34 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:35 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:36 GMT
ADD file:a83bdb195516c0bca280c16e544e4f0bdf6a82e6b162e8d9b57202bce79791b7 in / 
# Tue, 17 Nov 2026 09:18:36 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:08:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 04:13:09 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 21:38:25 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:0210d82c56b8b437087f28e0731e9e1fcb3ad03a1ea704993d475df7f4fc3a8d`  
		Last Modified: Tue, 17 Nov 2026 10:29:39 GMT  
		Size: 28.5 MB (28539018 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2527ff1e571b75b8f8e5f37c7aff6b58a08c93d10b0ebccf64d7725d804dc935`  
		Last Modified: Fri, 20 Nov 2026 03:09:03 GMT  
		Size: 7.0 MB (6977641 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa32519503bd7ccd53a55b204c5162db38e54daca763996ec5bff9053b80d07e`  
		Last Modified: Fri, 20 Nov 2026 04:13:36 GMT  
		Size: 39.4 MB (39442862 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:048e1348cf326fbc8430148eb41081c53785cf1ab429e8f43303d1f162d4f118`  
		Last Modified: Fri, 04 Dec 2026 21:39:27 GMT  
		Size: 152.9 MB (152946284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:c7bf055db9d7d64989e5dacda6bdcfeef4676ecbbcc53db045b6485958d3015b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.7 MB (11650527 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a0e55bf839f338cb9850d06515a9ad34fa445d72bd1f8e30dad481a8c696d26b`

```dockerfile
```

-	Layers:
	-	`sha256:95346365f33f8ce0fd6f52c20e3d283c5a6384d870292254be4d7bc271c8c3db`  
		Last Modified: Fri, 04 Dec 2026 21:39:24 GMT  
		Size: 11.6 MB (11640290 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:60df1b2a69a3ea98bcd2417b160f602b2a07375de6fe76ee087f89b8c2f42d50`  
		Last Modified: Fri, 04 Dec 2026 21:39:24 GMT  
		Size: 10.2 KB (10237 bytes)  
		MIME: application/vnd.in-toto+json
