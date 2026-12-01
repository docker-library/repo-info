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
