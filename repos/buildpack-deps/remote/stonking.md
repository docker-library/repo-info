## `buildpack-deps:stonking`

```console
$ docker pull buildpack-deps@sha256:da8f1c334df34d46269e270b66735fa4ec241670affc0f457238db6cdbc0511c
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

### `buildpack-deps:stonking` - linux; amd64

```console
$ docker pull buildpack-deps@sha256:359232a4c9d7425d037e3ee7c9d0263d5ccc596a774afac0f7e966639f7875e7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **293.7 MB (293701752 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:393dcad6190c0852883e1aa71e79a7244f9a24d8f95304ec6a06c40f3f69bb5b`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 17 Nov 2026 16:23:25 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/.temp_layer.9001.tar --tag 26.10
# Tue, 17 Nov 2026 16:23:26 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 --clear=config.entrypoint --clear=config.cmd
# Tue, 17 Nov 2026 16:23:26 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 --clear=config.cmd --config.cmd /bin/bash
# Tue, 17 Nov 2026 16:23:26 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 17 Nov 2026 16:23:26 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 --clear=config.labels --config.label org.opencontainers.image.version=26.10 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-17T16:23:26.304308+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Tue, 17 Nov 2026 16:23:26 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.10 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-17T16:23:26.304308+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Tue, 17 Nov 2026 16:23:26 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/.temp_layer.control_data.9001.tar
# Fri, 20 Nov 2026 03:10:01 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Fri, 20 Nov 2026 04:13:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 21:41:20 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:2e3f211e01a0c76a2de6e9e41895da0e65ab9ffc6f6e140454afdcea1a2fa76d`  
		Last Modified: Tue, 17 Nov 2026 22:50:22 GMT  
		Size: 43.0 MB (43037542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a3195e82344696ba47fc19f97209e113bcfef0bdd344245805c4710e3559b60`  
		Last Modified: Tue, 17 Nov 2026 22:50:25 GMT  
		Size: 393.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9072feed2b0b0065be5fdccbab56162f34dc2b51b0cea26e02f1565b060b87fa`  
		Last Modified: Fri, 20 Nov 2026 03:10:12 GMT  
		Size: 20.2 MB (20227798 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f505dcb8e8efca68ec621b9dfdd2706c99cffacbda2e99f636d00ff3f2144cb2`  
		Last Modified: Fri, 20 Nov 2026 04:14:11 GMT  
		Size: 55.8 MB (55832262 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3026d693c511615cac1d9a9e01991b790cf22b0f26a2af31d329d1a4c98c39a`  
		Last Modified: Fri, 04 Dec 2026 21:42:02 GMT  
		Size: 174.6 MB (174603757 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:stonking` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:33a8db7d022b8d1ce80f273818cde5fd780da4729707ba8fa60b65f6b5b5c8f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.7 MB (13677196 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df376ddbb52775d322a8a89ed6877a0030100beabe2997d94208562651cede72`

```dockerfile
```

-	Layers:
	-	`sha256:0ed24c0fefa02b9f33707423b6f2f17f3f314c7defb5ba44116b8fbe43642d1e`  
		Last Modified: Fri, 04 Dec 2026 21:41:58 GMT  
		Size: 13.7 MB (13666651 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eaa99f7ae788dacf534a76fdb97e5ea79799ff5d2c87450ccd99f58bdb8a1999`  
		Last Modified: Fri, 04 Dec 2026 21:41:57 GMT  
		Size: 10.5 KB (10545 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:stonking` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:ae80d00f2196ef48493eefdd48e8187b3ed5555f14f71988fa1e8d2cc4ae7870
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **248.3 MB (248347818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:58a7f870aebb87e366144e35ef883f4f70eaae45f57b06931a52e9bcea619079`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 17 Nov 2026 14:23:32 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/.temp_layer.9000.tar --tag 26.10
# Tue, 17 Nov 2026 14:23:33 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 --clear=config.entrypoint --clear=config.cmd
# Tue, 17 Nov 2026 14:23:33 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 --clear=config.cmd --config.cmd /bin/bash
# Tue, 17 Nov 2026 14:23:33 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 17 Nov 2026 14:23:33 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 --clear=config.labels --config.label org.opencontainers.image.version=26.10 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-17T14:23:33.664894+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Tue, 17 Nov 2026 14:23:33 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.10 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-17T14:23:33.664894+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Tue, 17 Nov 2026 14:23:33 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/.temp_layer.control_data.9000.tar
# Fri, 20 Nov 2026 03:11:03 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Fri, 20 Nov 2026 04:14:22 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 21:37:34 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:f35634e58bb436657121e0e5d125e76d5271c1e1f140050c40ec49c94a738976`  
		Last Modified: Tue, 17 Nov 2026 22:50:12 GMT  
		Size: 40.2 MB (40236451 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa5c282bc8885c0a5073dc5ac88863988025c5a2778e36480eb9b9f153f057d0`  
		Last Modified: Tue, 17 Nov 2026 22:50:15 GMT  
		Size: 390.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:252e881badbe905856064a7f1782e8301ad9ee3e4a8ccdbb6d3f0608d2847026`  
		Last Modified: Fri, 20 Nov 2026 03:11:14 GMT  
		Size: 18.3 MB (18315941 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37baec6a6b3ffe9664ffbad153afe5b120a6ba5136ea37344db4671e8bb02b53`  
		Last Modified: Fri, 20 Nov 2026 04:14:41 GMT  
		Size: 58.5 MB (58510380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2912c081d2b3d87188a723e225bbad77c92df1b11e04d34b9304384df427bfce`  
		Last Modified: Fri, 04 Dec 2026 21:38:10 GMT  
		Size: 131.3 MB (131284656 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:stonking` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:ad026c101d79dd176e405820eed1cd3bebcda0700f4962b44044ebfcc0f33d28
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.4 MB (13443527 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5dde908032f76e56f7196ffe6336779e230b8a0552f11f0c47b9bd988863f382`

```dockerfile
```

-	Layers:
	-	`sha256:78ac4d3bd5d627017d160d45b2708559b45d5c896226711c95a324c9184915ef`  
		Last Modified: Fri, 04 Dec 2026 21:38:05 GMT  
		Size: 13.4 MB (13432918 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ec37caf48f4622d959270683edbfcfd945cc6e4da399a770e1d0697df01e1edd`  
		Last Modified: Fri, 04 Dec 2026 21:38:04 GMT  
		Size: 10.6 KB (10609 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:stonking` - linux; arm64 variant v8

```console
$ docker pull buildpack-deps@sha256:ebf1ed5e4305c32a980ccd52089b492872b4813357b30b556577b23a5ed6b812
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **282.5 MB (282536428 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22a5d5068f60fc77997f725c273dc8e93f42281736d4fda05efdb0367255535f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 17 Nov 2026 14:23:00 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/.temp_layer.9026.tar --tag 26.10
# Tue, 17 Nov 2026 14:23:00 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 --clear=config.entrypoint --clear=config.cmd
# Tue, 17 Nov 2026 14:23:00 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 --clear=config.cmd --config.cmd /bin/bash
# Tue, 17 Nov 2026 14:23:00 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 17 Nov 2026 14:23:00 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 --clear=config.labels --config.label org.opencontainers.image.version=26.10 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-17T14:23:00.468353+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Tue, 17 Nov 2026 14:23:00 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.10 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-17T14:23:00.468353+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Tue, 17 Nov 2026 14:23:00 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/.temp_layer.control_data.9026.tar
# Fri, 20 Nov 2026 03:10:04 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Fri, 20 Nov 2026 04:13:56 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 21:41:23 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:2622a46f922c6da51c25fd533b8ab09f0a119cf621d0637fa4ad44730691b1d9`  
		Last Modified: Tue, 17 Nov 2026 22:50:33 GMT  
		Size: 42.2 MB (42197437 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f76823af551d87b76b51268044bd37f97f791165a582dd59b2d1cf15817169d0`  
		Last Modified: Tue, 17 Nov 2026 22:50:36 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f020e2a421a4c967b671cccbf7b650502535a5f15910d488708e398482562a7`  
		Last Modified: Fri, 20 Nov 2026 03:10:15 GMT  
		Size: 19.6 MB (19586709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff7dbb81e4aca8d79ac931aa3aa6938796aa32f4995c8f08d98bbcf7dac81d46`  
		Last Modified: Fri, 20 Nov 2026 04:14:16 GMT  
		Size: 55.4 MB (55352878 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5112308a3a711a71d3a5dd54cae648de4bb1b8c86fb6e37a0c393f985ad0622`  
		Last Modified: Fri, 04 Dec 2026 21:42:03 GMT  
		Size: 165.4 MB (165399016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:stonking` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:bfeb980d5078cff317e28ff0b85e6caf1b922a2f5da064fdaafcee6b78aed44a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.8 MB (13757224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee4f18aacbfb12062f35e6369f64f0b057e52c2a2854234d2172791419040bd4`

```dockerfile
```

-	Layers:
	-	`sha256:f628490465d3494775a0c038d3c05864882b8f14498aef778a8fbc28b95abd9e`  
		Last Modified: Fri, 04 Dec 2026 21:42:00 GMT  
		Size: 13.7 MB (13746600 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2c1d701635b51f848ffc18ccae94c3a7a73099782f8f8d8e8cc5ae7c61c9cdbd`  
		Last Modified: Fri, 04 Dec 2026 21:41:59 GMT  
		Size: 10.6 KB (10624 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:stonking` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:98c860e4443c25abb23af199bee484a2a56a3bf7df5a8185841c76ec4ec4b0c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **306.8 MB (306766520 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:445826b8cbaba1bb9ed9d02a561fcc5bad7c82b24ece0792ab15c82c7bb35850`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 17 Nov 2026 14:25:35 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/.temp_layer.8882.tar --tag 26.10
# Tue, 17 Nov 2026 14:25:36 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 --clear=config.entrypoint --clear=config.cmd
# Tue, 17 Nov 2026 14:25:36 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 --clear=config.cmd --config.cmd /bin/bash
# Tue, 17 Nov 2026 14:25:36 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 17 Nov 2026 14:25:36 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 --clear=config.labels --config.label org.opencontainers.image.version=26.10 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-17T14:25:36.190272+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Tue, 17 Nov 2026 14:25:36 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.10 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-17T14:25:36.190272+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Tue, 17 Nov 2026 14:25:36 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/.temp_layer.control_data.8882.tar
# Fri, 20 Nov 2026 03:21:43 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Fri, 20 Nov 2026 04:29:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 21:49:55 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:7d5032363411a59515336480f4155a94f1fb3a53736a69b2a13e4bd780dd4478`  
		Last Modified: Tue, 17 Nov 2026 22:50:54 GMT  
		Size: 47.8 MB (47773748 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ff1af29d9c6572f56660eed007dc7078633b2cdd9f8b7d9a16eb07e2d2d6536`  
		Last Modified: Tue, 17 Nov 2026 22:50:57 GMT  
		Size: 391.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d84dd32fafd48e68f81b2138b68dcd3b6d33ff8a263b8982072747bb2d341768`  
		Last Modified: Fri, 20 Nov 2026 03:22:10 GMT  
		Size: 22.9 MB (22947522 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f0ab146649a3cdabde79d2f6de25c1ae1f6853a92ee139206057cff03e1f692`  
		Last Modified: Fri, 20 Nov 2026 04:30:14 GMT  
		Size: 63.4 MB (63388906 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3c4d475dbd35ddde0d9f69ff72e124ea6ecf595576fffcf7f2c6df4f08e403d`  
		Last Modified: Fri, 04 Dec 2026 21:51:30 GMT  
		Size: 172.7 MB (172655953 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:stonking` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:2c79b60b3d55e8dcc1d65a6553ee7bb45e5944048c582245ba91b53ed9ce468b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.7 MB (13675902 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ceb083dd3c5d53e46b72c332f1dfca5444cfaf8f46d7d0389c6f744df14aefd2`

```dockerfile
```

-	Layers:
	-	`sha256:88f5d39ef72f32d2fd42d1349e51d0e78306d0fc4d56a97db2b9a183868863be`  
		Last Modified: Fri, 04 Dec 2026 21:51:26 GMT  
		Size: 13.7 MB (13665325 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2cfe36d18b57292c5c3575fc55ceeb86ca9659528a21ad0720d3036693ba53bf`  
		Last Modified: Fri, 04 Dec 2026 21:51:26 GMT  
		Size: 10.6 KB (10577 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:stonking` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:d667c84e35180bb9ba5aad12adf809f9afa29520322de3439d18ffb683bea15f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **267.4 MB (267426807 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0dfc501cff806556b254f866a5c8d5aed18821277098f67ed6a0591a26dd95d5`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 17 Nov 2026 14:17:51 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/.temp_layer.8911.tar --tag 26.10
# Tue, 17 Nov 2026 14:17:51 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 --clear=config.entrypoint --clear=config.cmd
# Tue, 17 Nov 2026 14:17:51 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 --clear=config.cmd --config.cmd /bin/bash
# Tue, 17 Nov 2026 14:17:51 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 17 Nov 2026 14:17:51 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 --clear=config.labels --config.label org.opencontainers.image.version=26.10 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-17T14:17:51.574808+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Tue, 17 Nov 2026 14:17:51 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.10 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-17T14:17:51.574808+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Tue, 17 Nov 2026 14:17:51 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/ubuntu:26.10 /home/buildd/rockcraft-ubuntu-598fe37b5317ad29c45f1344d9f9b4c2/images/.temp_layer.control_data.8911.tar
# Fri, 20 Nov 2026 03:08:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Fri, 20 Nov 2026 04:15:23 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 21:44:25 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:411e729ece5595bf52a8bbaf07b0aa3623674c27136b8682dce048a23a2a808b`  
		Last Modified: Tue, 17 Nov 2026 22:51:04 GMT  
		Size: 42.6 MB (42576356 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a7a75d168da824a65baa34e266e8f9bbd861831f41459b19937700bd135e076`  
		Last Modified: Tue, 17 Nov 2026 22:51:07 GMT  
		Size: 387.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95752724520f1e2f6467cdb9c932d84396761faa79120dda295ed3b7d6e3bf68`  
		Last Modified: Fri, 20 Nov 2026 03:09:12 GMT  
		Size: 20.3 MB (20284381 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99b182c2d8c10ff2f68193c2415daa3198fed0a1c996da05fdc8ec8e5ea94d14`  
		Last Modified: Fri, 20 Nov 2026 04:16:13 GMT  
		Size: 57.4 MB (57365141 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:414c4b3e8b2946422ea96e319931b2886cd6ed28996a03e1ff865109e6086094`  
		Last Modified: Fri, 04 Dec 2026 21:45:32 GMT  
		Size: 147.2 MB (147200542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:stonking` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:2246a49655b6a0535520d5a119a383a05e5865f179653612300160b7f7499964
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.5 MB (13459291 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80cff841de678cc739633c774973baf3d945d9039c90610d83a0ca88888bb5c2`

```dockerfile
```

-	Layers:
	-	`sha256:283d540bf24971bc4644d6896508f133438b9317071006c8d22c4e42b679e132`  
		Last Modified: Fri, 04 Dec 2026 21:45:29 GMT  
		Size: 13.4 MB (13448746 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:509c825bd271281f9efa2289e7b124d9b2d863a19f9d7cacb13bb45082793986`  
		Last Modified: Fri, 04 Dec 2026 21:45:28 GMT  
		Size: 10.5 KB (10545 bytes)  
		MIME: application/vnd.in-toto+json
