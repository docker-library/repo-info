## `buildpack-deps:tenacious`

```console
$ docker pull buildpack-deps@sha256:810304c3dee78cb376b7f507b7aea0cf62b9e58dc97baa75e3f96bd34361a613
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 10
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `buildpack-deps:tenacious` - linux; amd64

```console
$ docker pull buildpack-deps@sha256:427729a9f9d2c9bdaa9ba726e95ae29d8c8116d60a84ddaa6b35e0fdd0422de9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.0 MB (300999741 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d131c231d2a7f2780595a7b3f05e22de4ca81c8b28291680fd6175560943971`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 15 Dec 2026 08:05:56 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/.temp_layer.9241.tar --tag 27.04
# Tue, 15 Dec 2026 08:05:56 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --clear=config.entrypoint --clear=config.cmd
# Tue, 15 Dec 2026 08:05:56 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --clear=config.cmd --config.cmd /bin/bash
# Tue, 15 Dec 2026 08:05:56 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 08:05:56 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --clear=config.labels --config.label org.opencontainers.image.version=27.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-12-15T08:05:56.621457+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Tue, 15 Dec 2026 08:05:56 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=27.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-12-15T08:05:56.621457+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Tue, 15 Dec 2026 08:05:56 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/ubuntu:27.04 /home/buildd/rockcraft-ubuntu-32f6b118c29c554837583574ed509201/images/.temp_layer.control_data.9241.tar
# Wed, 16 Dec 2026 02:25:47 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Wed, 16 Dec 2026 03:26:28 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Wed, 16 Dec 2026 04:34:17 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:687cca50abbec36c2bbea8c11568cac630d4a6f723ae19ccd2d19a7eb1b0be52`  
		Last Modified: Tue, 15 Dec 2026 10:04:24 GMT  
		Size: 39.9 MB (39947561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1954df2c73711084787887c4ed4eb99c4405fa14ee1d14d31ec6c407b1026cc7`  
		Last Modified: Tue, 15 Dec 2026 10:04:27 GMT  
		Size: 389.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81d8593b29afe67bdda995e724516f53f5ff938f2571ae1dbd59751a70270808`  
		Last Modified: Wed, 16 Dec 2026 02:25:58 GMT  
		Size: 20.6 MB (20554872 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5062609b538b14caac24050cdf7e0ee4aa8da9f52f04b1f9a9f355c9547d1ddc`  
		Last Modified: Wed, 16 Dec 2026 03:26:49 GMT  
		Size: 57.2 MB (57222168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c86efb96c364cbf3636effe90fe54722ceec9ea4f66152c0e3df74530fe6548`  
		Last Modified: Wed, 16 Dec 2026 04:34:57 GMT  
		Size: 183.3 MB (183274751 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:tenacious` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:d468ace0ff1f83045a187985bad99d8d7284551233384af9558a1b52749849c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.0 MB (13994911 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:699f05d3b071f536c19a625fab24130655cde0a55a39bc3ff56d445a7fb5c9ff`

```dockerfile
```

-	Layers:
	-	`sha256:f4638ec1813737888c682e0e126a73b2f7570bcd2d1b835fa39baeaddf7dc2b0`  
		Last Modified: Wed, 16 Dec 2026 04:34:54 GMT  
		Size: 14.0 MB (13984357 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f394888fec37c0f34e8c9ab25da02e51117a4cbb78eb27ba3ec076d6bca37502`  
		Last Modified: Wed, 16 Dec 2026 04:34:53 GMT  
		Size: 10.6 KB (10554 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:tenacious` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:7da75cae1d83a95d18222e37d37b8f5c447c753e1cc943633097bd4aa68047b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **252.9 MB (252922474 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:38b4965fb1630b495a1216a2dfdd5eb44664e8ab32adf6a3ab45f38d3f879e08`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sun, 29 Nov 2026 16:15:23 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/.temp_layer.9065.tar --tag 27.04
# Sun, 29 Nov 2026 16:15:23 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.entrypoint --clear=config.cmd
# Sun, 29 Nov 2026 16:15:23 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.cmd --config.cmd /bin/bash
# Sun, 29 Nov 2026 16:15:23 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 29 Nov 2026 16:15:23 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.labels --config.label org.opencontainers.image.version=27.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-29T16:15:23.983398+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Sun, 29 Nov 2026 16:15:23 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=27.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-29T16:15:23.983398+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Sun, 29 Nov 2026 16:15:24 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/.temp_layer.control_data.9065.tar
# Fri, 04 Dec 2026 21:35:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 22:09:19 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 23:28:44 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:e1375e2d4ba22bfcbdf5bdaf1d983ad674b9f9b22af70361fb49efb76e6181ac`  
		Last Modified: Sun, 29 Nov 2026 21:27:20 GMT  
		Size: 37.0 MB (37045478 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13d1051eab08860b110502b48522d020ac061cf7d7c21ab3664758f07a733f00`  
		Last Modified: Sun, 29 Nov 2026 21:27:23 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:def264250ef09305fe279b436053cf66b720f5c580d9e4b2808a3c7b17667df7`  
		Last Modified: Fri, 04 Dec 2026 21:36:08 GMT  
		Size: 18.5 MB (18512078 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46dca31253ee69b7bbaed6713273a65e0587504fe2a66abbfa382506afda12b0`  
		Last Modified: Fri, 04 Dec 2026 22:09:38 GMT  
		Size: 59.3 MB (59333311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ec9985505d33bc6c37b22fad67ea5bfa9c0f4d42c2910b3097d33027035edda`  
		Last Modified: Fri, 04 Dec 2026 23:29:18 GMT  
		Size: 138.0 MB (138031219 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:tenacious` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:49ffd2a8cc8dbc6a7c3fb40e3d250c2370b093a18289af7404f82f652c5d7c58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.4 MB (13380027 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff9ba95f13535ab2a18b1b0cb68798b80a63536b541aa2d6a6bad0434444f0c1`

```dockerfile
```

-	Layers:
	-	`sha256:82b8c9b66e061a29f0753c3459ac2329b1c46a7692834963c8623c489829f6bc`  
		Last Modified: Fri, 04 Dec 2026 23:29:15 GMT  
		Size: 13.4 MB (13369409 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:43d94b981f39d37a41be224f63c6ca8d89de347024cb398507f3b1c4409e36b0`  
		Last Modified: Fri, 04 Dec 2026 23:29:15 GMT  
		Size: 10.6 KB (10618 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:tenacious` - linux; arm64 variant v8

```console
$ docker pull buildpack-deps@sha256:5e26206ed7eeba1dc967b7ed1fc34f08b4b951f1f09c3bdbdc0df11225e4c13a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **287.5 MB (287457351 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db8e5ce92c339c4946634124771e911d2f5819e31b3c0477c014e7802ca81fd0`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sun, 29 Nov 2026 16:15:01 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/.temp_layer.9095.tar --tag 27.04
# Sun, 29 Nov 2026 16:15:02 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.entrypoint --clear=config.cmd
# Sun, 29 Nov 2026 16:15:02 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.cmd --config.cmd /bin/bash
# Sun, 29 Nov 2026 16:15:02 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 29 Nov 2026 16:15:02 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.labels --config.label org.opencontainers.image.version=27.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-29T16:15:02.187559+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Sun, 29 Nov 2026 16:15:02 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=27.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-29T16:15:02.187559+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Sun, 29 Nov 2026 16:15:02 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/.temp_layer.control_data.9095.tar
# Fri, 04 Dec 2026 21:39:15 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 22:09:37 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 23:25:11 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:0e2b3b0bdd6750dd044bf532e793c5d35abe3d8317afbff4456c5d23e9782589`  
		Last Modified: Sun, 29 Nov 2026 21:27:29 GMT  
		Size: 39.0 MB (39013787 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:803b494dff11ef3f4d14caabe1669750b8723f2a63f06720a9bbc3be10f0393f`  
		Last Modified: Sun, 29 Nov 2026 21:27:32 GMT  
		Size: 392.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1991e149bb12dd29a5a2596d4238f5f746cc50d130cacba646718ec59ecc1378`  
		Last Modified: Fri, 04 Dec 2026 21:39:26 GMT  
		Size: 19.9 MB (19870540 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d5dfa057fd6193c0a21b9be6aca4ad02ad1d73a55b2a2ab688c500f85bacbcf`  
		Last Modified: Fri, 04 Dec 2026 22:09:56 GMT  
		Size: 56.2 MB (56202717 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68998fc39210e27634ec6010e237491a44e8ade442770d8ace5dd4d938ecbc85`  
		Last Modified: Fri, 04 Dec 2026 23:25:51 GMT  
		Size: 172.4 MB (172369915 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:tenacious` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:1b435b7377c7dd790d5adc5a50055eb0c1b2367479f174cc84a41d9be54603ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.7 MB (13693713 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1949ff0274a60e781b8a3b7dd94f3276cf35ee471abc4bc806ea7a253933bd96`

```dockerfile
```

-	Layers:
	-	`sha256:8796da7d6ac3d85fc71f2575901aa73725003f797954d6f4f8cc5346e14ad14c`  
		Last Modified: Fri, 04 Dec 2026 23:25:48 GMT  
		Size: 13.7 MB (13683079 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d366a07008faa3be8a9ca5dfc4c874118a12c44b2e5f9ec9071ee77e499ec83a`  
		Last Modified: Fri, 04 Dec 2026 23:25:47 GMT  
		Size: 10.6 KB (10634 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:tenacious` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:5d3c057b598fda4685da49d65081ca79792814dabd316cb2f2406931a66889b8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **312.3 MB (312285497 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3700bacfd2e954d195578422d688ddcb777b09e6053b0e43b557ddc27b935a91`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sun, 29 Nov 2026 16:13:41 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/.temp_layer.8962.tar --tag 27.04
# Sun, 29 Nov 2026 16:13:42 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.entrypoint --clear=config.cmd
# Sun, 29 Nov 2026 16:13:42 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.cmd --config.cmd /bin/bash
# Sun, 29 Nov 2026 16:13:42 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 29 Nov 2026 16:13:42 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.labels --config.label org.opencontainers.image.version=27.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-29T16:13:42.518266+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Sun, 29 Nov 2026 16:13:42 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=27.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-29T16:13:42.518266+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Sun, 29 Nov 2026 16:13:42 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/.temp_layer.control_data.8962.tar
# Fri, 04 Dec 2026 21:52:35 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 22:09:09 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 05 Dec 2026 04:05:34 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:51da39a25c96e19217537ab7368b8176e6e1d074b915a2b3bad72e9e74f923a5`  
		Last Modified: Sun, 29 Nov 2026 21:27:56 GMT  
		Size: 44.0 MB (44036266 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3362a082fe7a849437e37385e592265bded2fa92ab6f7da677618af9c6e7685`  
		Last Modified: Sun, 29 Nov 2026 21:27:59 GMT  
		Size: 393.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf80c7aa0d8c629d89d115596511236384b834a9de2b84c88d0be456ba020026`  
		Last Modified: Fri, 04 Dec 2026 21:53:08 GMT  
		Size: 23.2 MB (23218214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4dde9d2b77f4f9529d0ea29c0afaafa3a5ff3b517a3780bbfc32d524b7f019eb`  
		Last Modified: Fri, 04 Dec 2026 22:09:58 GMT  
		Size: 64.4 MB (64413645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24844ef5dfd45b0a5e73707df555a331e6793a1a1218931149cc7922d84a8e0f`  
		Last Modified: Sat, 05 Dec 2026 04:07:12 GMT  
		Size: 180.6 MB (180616979 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:tenacious` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:f23e4005d4eeb5f4c9808514dccc58ca0a011ecf4f5030945839a910b2df5c4b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.6 MB (13612449 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1328f7cfe46575478ddf5df5f3a1efe3b13f5bc31071ae5a61492a7db0c09e78`

```dockerfile
```

-	Layers:
	-	`sha256:3edfd5ab527caeed67b7a07b22e9f8ad109c8dd30de507fde9c56fb791c9eb8a`  
		Last Modified: Sat, 05 Dec 2026 04:07:08 GMT  
		Size: 13.6 MB (13601863 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eb5a74a3db7c94920fbdc0968d317e45ec5d2d96af9b251eff1007e8754c2505`  
		Last Modified: Sat, 05 Dec 2026 04:07:07 GMT  
		Size: 10.6 KB (10586 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:tenacious` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:ffc1cd35bd9cc6f91a19858a9f9c6f3ca5446539b5ec6d5f2ab973206a13fbb7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **271.5 MB (271483393 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5aae235b9f02846621524570bdf01c12eecc72c82f36067f40dc33d146d9544`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sun, 29 Nov 2026 16:13:06 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/.temp_layer.8978.tar --tag 27.04
# Sun, 29 Nov 2026 16:13:06 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.entrypoint --clear=config.cmd
# Sun, 29 Nov 2026 16:13:06 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.cmd --config.cmd /bin/bash
# Sun, 29 Nov 2026 16:13:06 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 29 Nov 2026 16:13:06 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=config.labels --config.label org.opencontainers.image.version=27.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-29T16:13:06.545787+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Sun, 29 Nov 2026 16:13:06 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=27.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-29T16:13:06.545787+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Sun, 29 Nov 2026 16:13:06 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/ubuntu:27.04 /home/buildd/rockcraft-ubuntu-862058b87b5190e336c123ac10f4bec9/images/.temp_layer.control_data.8978.tar
# Fri, 04 Dec 2026 21:41:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 22:08:47 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 23:49:19 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:6e1a23e42ab39a44428df2199cd4a95cded6a72f0f4baf2e13d75594c15dd110`  
		Last Modified: Sun, 29 Nov 2026 21:28:05 GMT  
		Size: 39.1 MB (39123411 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd875111b0f72ee07575df1ed0f653ded72691c7f8375e9cac1407f479d10555`  
		Last Modified: Sun, 29 Nov 2026 21:28:07 GMT  
		Size: 391.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6da55aa2592393f8a80e39a384b12e854c4780baa6e58d6e87951a1386563e58`  
		Last Modified: Fri, 04 Dec 2026 21:42:01 GMT  
		Size: 20.7 MB (20663514 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86792628e6cb8d2427ff18a3fb5e81a979f6e3ab5b81bb62ac952bb9f111fba5`  
		Last Modified: Fri, 04 Dec 2026 22:09:22 GMT  
		Size: 58.2 MB (58247107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b20718a27fd57385202f9acd09ad134c1f9614422d51ba60093a82f6cb285fc7`  
		Last Modified: Fri, 04 Dec 2026 23:50:14 GMT  
		Size: 153.4 MB (153448970 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:tenacious` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:c19e61c9f89dacd37d7dc4ef075ad4caf56146de855fbe273a322b6389b12032
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.4 MB (13395703 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c962871c1a3e29530e24ec66425fa67c7c483abf9175667f787bea4955d3510`

```dockerfile
```

-	Layers:
	-	`sha256:47e1068d6ebe4d8d99f2b488e8cfd2bf86cd929983820960cd3ffb8bc3938db7`  
		Last Modified: Fri, 04 Dec 2026 23:50:11 GMT  
		Size: 13.4 MB (13385149 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:397c9b3904acaa8087d34b05ce03be4821542c978818abe1261bf2a8897d9232`  
		Last Modified: Fri, 04 Dec 2026 23:50:11 GMT  
		Size: 10.6 KB (10554 bytes)  
		MIME: application/vnd.in-toto+json
