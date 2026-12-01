<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `archlinux`

-	[`archlinux:base`](#archlinuxbase)
-	[`archlinux:base-20261129.0.632636`](#archlinuxbase-202611290632636)
-	[`archlinux:base-devel`](#archlinuxbase-devel)
-	[`archlinux:base-devel-20261129.0.632636`](#archlinuxbase-devel-202611290632636)
-	[`archlinux:latest`](#archlinuxlatest)
-	[`archlinux:multilib-devel`](#archlinuxmultilib-devel)
-	[`archlinux:multilib-devel-20261129.0.632636`](#archlinuxmultilib-devel-202611290632636)

## `archlinux:base`

```console
$ docker pull archlinux@sha256:2c5ac1ad1892a11f26b77c0de62d15556ab4b11e97c166db9706f13e35ab77a7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:base` - linux; amd64

```console
$ docker pull archlinux@sha256:5d5afbcdeaddc1d57f4ac5dcd65d71d9f4d68469aec2e5398ca9d1406548abc8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.4 MB (134386178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3cf0bd78c12a9ce8fd1278824052b4ae9f5947b35321883870e0221116eb958`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.title=Arch Linux base Image
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.version=20261129.0.632636
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.created=2026-11-29T00:09:11+00:00
# Mon, 30 Nov 2026 20:18:06 GMT
COPY /rootfs/ / # buildkit
# Mon, 30 Nov 2026 20:18:08 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261129.0.632636' /etc/os-release # buildkit
# Mon, 30 Nov 2026 20:18:08 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 20:18:08 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:52ce2dfe644d311786dcc644ac01f8179eb2811d2e0b7febd5a47ffe62c70c73`  
		Last Modified: Mon, 30 Nov 2026 20:18:34 GMT  
		Size: 134.4 MB (134377464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e36ba61cbbef5e2a363b14ca8b2c464cdc254e948195a2752cdb962670d93805`  
		Last Modified: Mon, 30 Nov 2026 20:18:31 GMT  
		Size: 8.7 KB (8714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:base` - unknown; unknown

```console
$ docker pull archlinux@sha256:fc742c76b0afabaa160b9c8b0ce8b0269619abbf27a69d4918cdcb0b65cb6f69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.3 MB (8253247 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff99d3dbe88a4316a99834f316c2b7de189bd39b07a07947b4a5dcd249251415`

```dockerfile
```

-	Layers:
	-	`sha256:aaa2f4e9374f6dd7b69e759f90ea6b7cbf3006861b9fdd75ae32db3abcc82c9b`  
		Last Modified: Mon, 30 Nov 2026 20:18:31 GMT  
		Size: 8.2 MB (8241318 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9a658033056bb111f80e2061754a482d4286a180882e9d7dcfa6d000d6997821`  
		Last Modified: Mon, 30 Nov 2026 20:18:31 GMT  
		Size: 11.9 KB (11929 bytes)  
		MIME: application/vnd.in-toto+json

## `archlinux:base-20261129.0.632636`

```console
$ docker pull archlinux@sha256:2c5ac1ad1892a11f26b77c0de62d15556ab4b11e97c166db9706f13e35ab77a7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:base-20261129.0.632636` - linux; amd64

```console
$ docker pull archlinux@sha256:5d5afbcdeaddc1d57f4ac5dcd65d71d9f4d68469aec2e5398ca9d1406548abc8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.4 MB (134386178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3cf0bd78c12a9ce8fd1278824052b4ae9f5947b35321883870e0221116eb958`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.title=Arch Linux base Image
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.version=20261129.0.632636
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.created=2026-11-29T00:09:11+00:00
# Mon, 30 Nov 2026 20:18:06 GMT
COPY /rootfs/ / # buildkit
# Mon, 30 Nov 2026 20:18:08 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261129.0.632636' /etc/os-release # buildkit
# Mon, 30 Nov 2026 20:18:08 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 20:18:08 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:52ce2dfe644d311786dcc644ac01f8179eb2811d2e0b7febd5a47ffe62c70c73`  
		Last Modified: Mon, 30 Nov 2026 20:18:34 GMT  
		Size: 134.4 MB (134377464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e36ba61cbbef5e2a363b14ca8b2c464cdc254e948195a2752cdb962670d93805`  
		Last Modified: Mon, 30 Nov 2026 20:18:31 GMT  
		Size: 8.7 KB (8714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:base-20261129.0.632636` - unknown; unknown

```console
$ docker pull archlinux@sha256:fc742c76b0afabaa160b9c8b0ce8b0269619abbf27a69d4918cdcb0b65cb6f69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.3 MB (8253247 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff99d3dbe88a4316a99834f316c2b7de189bd39b07a07947b4a5dcd249251415`

```dockerfile
```

-	Layers:
	-	`sha256:aaa2f4e9374f6dd7b69e759f90ea6b7cbf3006861b9fdd75ae32db3abcc82c9b`  
		Last Modified: Mon, 30 Nov 2026 20:18:31 GMT  
		Size: 8.2 MB (8241318 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9a658033056bb111f80e2061754a482d4286a180882e9d7dcfa6d000d6997821`  
		Last Modified: Mon, 30 Nov 2026 20:18:31 GMT  
		Size: 11.9 KB (11929 bytes)  
		MIME: application/vnd.in-toto+json

## `archlinux:base-devel`

```console
$ docker pull archlinux@sha256:25f10772416c8021a1a6bbdc2598c76b71645cc405335b52c02d13bdf37059a3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:base-devel` - linux; amd64

```console
$ docker pull archlinux@sha256:149aff45a4d11214cf7be8fb6d5ec9ff85403acf1302b0cdd4f733cd58599eee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **312.6 MB (312627869 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f7fb16f921414dfb21cd0958fcb8425d74b31fc48b5204ffb6604246a624283`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 30 Nov 2026 20:18:21 GMT
LABEL org.opencontainers.image.title=Arch Linux base-devel Image
# Mon, 30 Nov 2026 20:18:21 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 30 Nov 2026 20:18:21 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 30 Nov 2026 20:18:21 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 30 Nov 2026 20:18:21 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 30 Nov 2026 20:18:21 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 30 Nov 2026 20:18:21 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 30 Nov 2026 20:18:21 GMT
LABEL org.opencontainers.image.version=20261129.0.632636
# Mon, 30 Nov 2026 20:18:21 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 30 Nov 2026 20:18:21 GMT
LABEL org.opencontainers.image.created=2026-11-29T00:09:11+00:00
# Mon, 30 Nov 2026 20:18:21 GMT
COPY /rootfs/ / # buildkit
# Mon, 30 Nov 2026 20:18:29 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261129.0.632636' /etc/os-release # buildkit
# Mon, 30 Nov 2026 20:18:29 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 20:18:29 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:226ec25ab30db523d7d6f473a27852681acecb09fe37334ca592f0de715e2ac5`  
		Last Modified: Mon, 30 Nov 2026 20:19:26 GMT  
		Size: 312.6 MB (312616314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a37adbfdecba7d4dadaf352f3c14144eb51fd6918cba1b38ea0855220205513`  
		Last Modified: Mon, 30 Nov 2026 20:19:14 GMT  
		Size: 11.6 KB (11555 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:base-devel` - unknown; unknown

```console
$ docker pull archlinux@sha256:24195525cafacfc2ad38fab94c0c30b0d65a356274f9bc3052631f1562df6241
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.6 MB (14574493 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9db772760d4bbb5c27aa1c6c895555934928d287199bd9c2bedd0b907a141c91`

```dockerfile
```

-	Layers:
	-	`sha256:eecc7113252ed9114c9e6066e6ffd3279dfa251d2b8aeceaa71b906afd4855a8`  
		Last Modified: Mon, 30 Nov 2026 20:19:15 GMT  
		Size: 14.6 MB (14562781 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:609e6de28854bb091a77baae498458e39277b202f573aeede204929daf06f231`  
		Last Modified: Mon, 30 Nov 2026 20:19:14 GMT  
		Size: 11.7 KB (11712 bytes)  
		MIME: application/vnd.in-toto+json

## `archlinux:base-devel-20261129.0.632636`

```console
$ docker pull archlinux@sha256:25f10772416c8021a1a6bbdc2598c76b71645cc405335b52c02d13bdf37059a3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:base-devel-20261129.0.632636` - linux; amd64

```console
$ docker pull archlinux@sha256:149aff45a4d11214cf7be8fb6d5ec9ff85403acf1302b0cdd4f733cd58599eee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **312.6 MB (312627869 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f7fb16f921414dfb21cd0958fcb8425d74b31fc48b5204ffb6604246a624283`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 30 Nov 2026 20:18:21 GMT
LABEL org.opencontainers.image.title=Arch Linux base-devel Image
# Mon, 30 Nov 2026 20:18:21 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 30 Nov 2026 20:18:21 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 30 Nov 2026 20:18:21 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 30 Nov 2026 20:18:21 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 30 Nov 2026 20:18:21 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 30 Nov 2026 20:18:21 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 30 Nov 2026 20:18:21 GMT
LABEL org.opencontainers.image.version=20261129.0.632636
# Mon, 30 Nov 2026 20:18:21 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 30 Nov 2026 20:18:21 GMT
LABEL org.opencontainers.image.created=2026-11-29T00:09:11+00:00
# Mon, 30 Nov 2026 20:18:21 GMT
COPY /rootfs/ / # buildkit
# Mon, 30 Nov 2026 20:18:29 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261129.0.632636' /etc/os-release # buildkit
# Mon, 30 Nov 2026 20:18:29 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 20:18:29 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:226ec25ab30db523d7d6f473a27852681acecb09fe37334ca592f0de715e2ac5`  
		Last Modified: Mon, 30 Nov 2026 20:19:26 GMT  
		Size: 312.6 MB (312616314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a37adbfdecba7d4dadaf352f3c14144eb51fd6918cba1b38ea0855220205513`  
		Last Modified: Mon, 30 Nov 2026 20:19:14 GMT  
		Size: 11.6 KB (11555 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:base-devel-20261129.0.632636` - unknown; unknown

```console
$ docker pull archlinux@sha256:24195525cafacfc2ad38fab94c0c30b0d65a356274f9bc3052631f1562df6241
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.6 MB (14574493 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9db772760d4bbb5c27aa1c6c895555934928d287199bd9c2bedd0b907a141c91`

```dockerfile
```

-	Layers:
	-	`sha256:eecc7113252ed9114c9e6066e6ffd3279dfa251d2b8aeceaa71b906afd4855a8`  
		Last Modified: Mon, 30 Nov 2026 20:19:15 GMT  
		Size: 14.6 MB (14562781 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:609e6de28854bb091a77baae498458e39277b202f573aeede204929daf06f231`  
		Last Modified: Mon, 30 Nov 2026 20:19:14 GMT  
		Size: 11.7 KB (11712 bytes)  
		MIME: application/vnd.in-toto+json

## `archlinux:latest`

```console
$ docker pull archlinux@sha256:2c5ac1ad1892a11f26b77c0de62d15556ab4b11e97c166db9706f13e35ab77a7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:latest` - linux; amd64

```console
$ docker pull archlinux@sha256:5d5afbcdeaddc1d57f4ac5dcd65d71d9f4d68469aec2e5398ca9d1406548abc8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.4 MB (134386178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3cf0bd78c12a9ce8fd1278824052b4ae9f5947b35321883870e0221116eb958`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.title=Arch Linux base Image
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.version=20261129.0.632636
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 30 Nov 2026 20:18:06 GMT
LABEL org.opencontainers.image.created=2026-11-29T00:09:11+00:00
# Mon, 30 Nov 2026 20:18:06 GMT
COPY /rootfs/ / # buildkit
# Mon, 30 Nov 2026 20:18:08 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261129.0.632636' /etc/os-release # buildkit
# Mon, 30 Nov 2026 20:18:08 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 20:18:08 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:52ce2dfe644d311786dcc644ac01f8179eb2811d2e0b7febd5a47ffe62c70c73`  
		Last Modified: Mon, 30 Nov 2026 20:18:34 GMT  
		Size: 134.4 MB (134377464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e36ba61cbbef5e2a363b14ca8b2c464cdc254e948195a2752cdb962670d93805`  
		Last Modified: Mon, 30 Nov 2026 20:18:31 GMT  
		Size: 8.7 KB (8714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:latest` - unknown; unknown

```console
$ docker pull archlinux@sha256:fc742c76b0afabaa160b9c8b0ce8b0269619abbf27a69d4918cdcb0b65cb6f69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.3 MB (8253247 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff99d3dbe88a4316a99834f316c2b7de189bd39b07a07947b4a5dcd249251415`

```dockerfile
```

-	Layers:
	-	`sha256:aaa2f4e9374f6dd7b69e759f90ea6b7cbf3006861b9fdd75ae32db3abcc82c9b`  
		Last Modified: Mon, 30 Nov 2026 20:18:31 GMT  
		Size: 8.2 MB (8241318 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9a658033056bb111f80e2061754a482d4286a180882e9d7dcfa6d000d6997821`  
		Last Modified: Mon, 30 Nov 2026 20:18:31 GMT  
		Size: 11.9 KB (11929 bytes)  
		MIME: application/vnd.in-toto+json

## `archlinux:multilib-devel`

```console
$ docker pull archlinux@sha256:25c6de412be06738e69a5348aa55b2dd39db11974b947a094e158be9118c3870
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:multilib-devel` - linux; amd64

```console
$ docker pull archlinux@sha256:b00b01cce1a4b37e190370fe0c8bed6804008f0300a04b585e85497a67dd85fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **335.1 MB (335105844 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d0ddb11b22a8c9e534affc7da410525b4c0977b01b7c5ffe85e910b34949041`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.title=Arch Linux multilib-devel Image
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.version=20261129.0.632636
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.created=2026-11-29T00:09:11+00:00
# Mon, 30 Nov 2026 20:18:24 GMT
COPY /rootfs/ / # buildkit
# Mon, 30 Nov 2026 20:18:32 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261129.0.632636' /etc/os-release # buildkit
# Mon, 30 Nov 2026 20:18:32 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 20:18:32 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:7e76e9c1ff6c391a655175aaf966135785bd297254f834da957622aaa49a5857`  
		Last Modified: Mon, 30 Nov 2026 20:19:29 GMT  
		Size: 335.1 MB (335093069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71f77982107d4297e5a85c2028da6f48a4fa9643959cc83c97ed460896e18b18`  
		Last Modified: Mon, 30 Nov 2026 20:19:23 GMT  
		Size: 12.8 KB (12775 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:multilib-devel` - unknown; unknown

```console
$ docker pull archlinux@sha256:e03abbe78dd0f328aa695628c301aad2ee1aa18600459cd5858aa506611f5993
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.8 MB (14845637 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:abf71c92a1fc7080ba07fc86d1c9b993153fc403c30d4a0f564da41b0d6df9b6`

```dockerfile
```

-	Layers:
	-	`sha256:762b804db27cc69d77e6993bafd2bf5746d918ae986fdd3e15594f38e2f8b942`  
		Last Modified: Mon, 30 Nov 2026 20:19:24 GMT  
		Size: 14.8 MB (14833869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:75cbcd26754f8cdc2a34ca0455b64dbdd12235b4ea2fc0e19638f256650d2edb`  
		Last Modified: Mon, 30 Nov 2026 20:19:23 GMT  
		Size: 11.8 KB (11768 bytes)  
		MIME: application/vnd.in-toto+json

## `archlinux:multilib-devel-20261129.0.632636`

```console
$ docker pull archlinux@sha256:25c6de412be06738e69a5348aa55b2dd39db11974b947a094e158be9118c3870
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:multilib-devel-20261129.0.632636` - linux; amd64

```console
$ docker pull archlinux@sha256:b00b01cce1a4b37e190370fe0c8bed6804008f0300a04b585e85497a67dd85fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **335.1 MB (335105844 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d0ddb11b22a8c9e534affc7da410525b4c0977b01b7c5ffe85e910b34949041`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.title=Arch Linux multilib-devel Image
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.version=20261129.0.632636
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.created=2026-11-29T00:09:11+00:00
# Mon, 30 Nov 2026 20:18:24 GMT
COPY /rootfs/ / # buildkit
# Mon, 30 Nov 2026 20:18:32 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261129.0.632636' /etc/os-release # buildkit
# Mon, 30 Nov 2026 20:18:32 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 20:18:32 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:7e76e9c1ff6c391a655175aaf966135785bd297254f834da957622aaa49a5857`  
		Last Modified: Mon, 30 Nov 2026 20:19:29 GMT  
		Size: 335.1 MB (335093069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71f77982107d4297e5a85c2028da6f48a4fa9643959cc83c97ed460896e18b18`  
		Last Modified: Mon, 30 Nov 2026 20:19:23 GMT  
		Size: 12.8 KB (12775 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:multilib-devel-20261129.0.632636` - unknown; unknown

```console
$ docker pull archlinux@sha256:e03abbe78dd0f328aa695628c301aad2ee1aa18600459cd5858aa506611f5993
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.8 MB (14845637 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:abf71c92a1fc7080ba07fc86d1c9b993153fc403c30d4a0f564da41b0d6df9b6`

```dockerfile
```

-	Layers:
	-	`sha256:762b804db27cc69d77e6993bafd2bf5746d918ae986fdd3e15594f38e2f8b942`  
		Last Modified: Mon, 30 Nov 2026 20:19:24 GMT  
		Size: 14.8 MB (14833869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:75cbcd26754f8cdc2a34ca0455b64dbdd12235b4ea2fc0e19638f256650d2edb`  
		Last Modified: Mon, 30 Nov 2026 20:19:23 GMT  
		Size: 11.8 KB (11768 bytes)  
		MIME: application/vnd.in-toto+json
