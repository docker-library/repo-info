## `archlinux:latest`

```console
$ docker pull archlinux@sha256:2ae190ae22928877ca9c8c3b6f4843db3462597fea2c376958402e05715f731c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:latest` - linux; amd64

```console
$ docker pull archlinux@sha256:9ccca94ec58f71476b79d64470ced56034830c287dc83008586feb05140bc2ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **131.3 MB (131279348 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8db7b866b804eeb8f9ea00497403aee74b0492a35faa6ec8c873d03586716f5`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 28 Dec 2026 22:02:24 GMT
LABEL org.opencontainers.image.title=Arch Linux base Image
# Mon, 28 Dec 2026 22:02:24 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 28 Dec 2026 22:02:24 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 28 Dec 2026 22:02:24 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 28 Dec 2026 22:02:24 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 28 Dec 2026 22:02:24 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 28 Dec 2026 22:02:24 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 28 Dec 2026 22:02:24 GMT
LABEL org.opencontainers.image.version=20261227.0.654923
# Mon, 28 Dec 2026 22:02:24 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 28 Dec 2026 22:02:24 GMT
LABEL org.opencontainers.image.created=2026-12-27T00:09:27+00:00
# Mon, 28 Dec 2026 22:02:24 GMT
COPY /rootfs/ / # buildkit
# Mon, 28 Dec 2026 22:02:27 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261227.0.654923' /etc/os-release # buildkit
# Mon, 28 Dec 2026 22:02:27 GMT
ENV LANG=C.UTF-8
# Mon, 28 Dec 2026 22:02:27 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:fc2a2c0be02e516e2da7af90b275466269a48ccee116e219a778c2bb98f64467`  
		Last Modified: Mon, 28 Dec 2026 22:02:51 GMT  
		Size: 131.3 MB (131270990 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a0da0168956340ee97e67f9baeda0f107cdb376f315740a5a334402fcc70fbc`  
		Last Modified: Mon, 28 Dec 2026 22:02:49 GMT  
		Size: 8.4 KB (8358 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:latest` - unknown; unknown

```console
$ docker pull archlinux@sha256:141ae07548c0c90fc085a88422eb5aa1e724205b3e2fc7afd1a87e09a077571b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.3 MB (8274097 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:678ed262a76fc9bb83a6cbce58abfd4970824d9ed84f47c9871f4ace3be63460`

```dockerfile
```

-	Layers:
	-	`sha256:f11fe21086db16b9d5d6900d0b9149b2be437fa974a1bb01944840a08621c832`  
		Last Modified: Mon, 28 Dec 2026 22:02:49 GMT  
		Size: 8.3 MB (8262168 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:06b3d772014812ab80315121fb5f1a1934f4cafda906a1f4818ba36b8524a8ba`  
		Last Modified: Mon, 28 Dec 2026 22:02:48 GMT  
		Size: 11.9 KB (11929 bytes)  
		MIME: application/vnd.in-toto+json
