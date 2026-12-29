<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `archlinux`

-	[`archlinux:base`](#archlinuxbase)
-	[`archlinux:base-20261227.0.654923`](#archlinuxbase-202612270654923)
-	[`archlinux:base-devel`](#archlinuxbase-devel)
-	[`archlinux:base-devel-20261227.0.654923`](#archlinuxbase-devel-202612270654923)
-	[`archlinux:latest`](#archlinuxlatest)
-	[`archlinux:multilib-devel`](#archlinuxmultilib-devel)
-	[`archlinux:multilib-devel-20261227.0.654923`](#archlinuxmultilib-devel-202612270654923)

## `archlinux:base`

```console
$ docker pull archlinux@sha256:2ae190ae22928877ca9c8c3b6f4843db3462597fea2c376958402e05715f731c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:base` - linux; amd64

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

### `archlinux:base` - unknown; unknown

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

## `archlinux:base-20261227.0.654923`

```console
$ docker pull archlinux@sha256:2ae190ae22928877ca9c8c3b6f4843db3462597fea2c376958402e05715f731c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:base-20261227.0.654923` - linux; amd64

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

### `archlinux:base-20261227.0.654923` - unknown; unknown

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

## `archlinux:base-devel`

```console
$ docker pull archlinux@sha256:b24d40a3edadc14246e3a45f250e92e4f3b64a2ba56d0ba9af91e22e3f5f9dd8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:base-devel` - linux; amd64

```console
$ docker pull archlinux@sha256:5156130a76cb30d6ac51cf4eddc9973337d5f8cf07eb40cea830850fac016f69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **311.6 MB (311587294 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b532c9c26a590d0faaa2e23e42608fc1594a6b8da04b2e3afc7c32883cfac32c`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.title=Arch Linux base-devel Image
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.version=20261227.0.654923
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.created=2026-12-27T00:09:27+00:00
# Mon, 28 Dec 2026 22:02:52 GMT
COPY /rootfs/ / # buildkit
# Mon, 28 Dec 2026 22:02:59 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261227.0.654923' /etc/os-release # buildkit
# Mon, 28 Dec 2026 22:02:59 GMT
ENV LANG=C.UTF-8
# Mon, 28 Dec 2026 22:02:59 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:49bc9a919fdeb4a695651a89b0879a7836cf7656a80258c861d5e6a1aad0d8f2`  
		Last Modified: Mon, 28 Dec 2026 22:03:52 GMT  
		Size: 311.6 MB (311575907 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8f3e636b3420ecbec97b63aad523f4db5da2f86d3b881826091b741b0dcf325`  
		Last Modified: Mon, 28 Dec 2026 22:03:46 GMT  
		Size: 11.4 KB (11387 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:base-devel` - unknown; unknown

```console
$ docker pull archlinux@sha256:6f7981ec7e8ae769e73e49ac8f8926e6d0d442ff824a9edac5b7b23e9cd49bfd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.6 MB (14630047 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:645e52841f548d61f199b9012cde73058423a6496248785627c891a959a8ec8a`

```dockerfile
```

-	Layers:
	-	`sha256:85373c4af5ab85927143ff5fbdd8f5b295670cd6d841af3f92ac8c192e87d2a5`  
		Last Modified: Mon, 28 Dec 2026 22:03:46 GMT  
		Size: 14.6 MB (14618335 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:23c3ef62c3f10a0caa50f55b5bd2724925aa5c386d3a926d503a2c0c0ce5abe3`  
		Last Modified: Mon, 28 Dec 2026 22:03:46 GMT  
		Size: 11.7 KB (11712 bytes)  
		MIME: application/vnd.in-toto+json

## `archlinux:base-devel-20261227.0.654923`

```console
$ docker pull archlinux@sha256:b24d40a3edadc14246e3a45f250e92e4f3b64a2ba56d0ba9af91e22e3f5f9dd8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:base-devel-20261227.0.654923` - linux; amd64

```console
$ docker pull archlinux@sha256:5156130a76cb30d6ac51cf4eddc9973337d5f8cf07eb40cea830850fac016f69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **311.6 MB (311587294 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b532c9c26a590d0faaa2e23e42608fc1594a6b8da04b2e3afc7c32883cfac32c`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.title=Arch Linux base-devel Image
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.version=20261227.0.654923
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.created=2026-12-27T00:09:27+00:00
# Mon, 28 Dec 2026 22:02:52 GMT
COPY /rootfs/ / # buildkit
# Mon, 28 Dec 2026 22:02:59 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261227.0.654923' /etc/os-release # buildkit
# Mon, 28 Dec 2026 22:02:59 GMT
ENV LANG=C.UTF-8
# Mon, 28 Dec 2026 22:02:59 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:49bc9a919fdeb4a695651a89b0879a7836cf7656a80258c861d5e6a1aad0d8f2`  
		Last Modified: Mon, 28 Dec 2026 22:03:52 GMT  
		Size: 311.6 MB (311575907 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8f3e636b3420ecbec97b63aad523f4db5da2f86d3b881826091b741b0dcf325`  
		Last Modified: Mon, 28 Dec 2026 22:03:46 GMT  
		Size: 11.4 KB (11387 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:base-devel-20261227.0.654923` - unknown; unknown

```console
$ docker pull archlinux@sha256:6f7981ec7e8ae769e73e49ac8f8926e6d0d442ff824a9edac5b7b23e9cd49bfd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.6 MB (14630047 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:645e52841f548d61f199b9012cde73058423a6496248785627c891a959a8ec8a`

```dockerfile
```

-	Layers:
	-	`sha256:85373c4af5ab85927143ff5fbdd8f5b295670cd6d841af3f92ac8c192e87d2a5`  
		Last Modified: Mon, 28 Dec 2026 22:03:46 GMT  
		Size: 14.6 MB (14618335 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:23c3ef62c3f10a0caa50f55b5bd2724925aa5c386d3a926d503a2c0c0ce5abe3`  
		Last Modified: Mon, 28 Dec 2026 22:03:46 GMT  
		Size: 11.7 KB (11712 bytes)  
		MIME: application/vnd.in-toto+json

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

## `archlinux:multilib-devel`

```console
$ docker pull archlinux@sha256:fca141f27623b8ab2d1e4330a0d56f3314b1e3aaed62e73c9d6153881b7c721b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:multilib-devel` - linux; amd64

```console
$ docker pull archlinux@sha256:f2436da7d1ace56db19516dd75114dcab9d0585a147bdf7b12fc45be6e5923a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **334.1 MB (334069128 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b89cd485b85172f782aebc24427b2ba4075b3b26a0cdb150cc64f05781bca2e9`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.title=Arch Linux multilib-devel Image
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.version=20261227.0.654923
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.created=2026-12-27T00:09:27+00:00
# Mon, 28 Dec 2026 22:02:42 GMT
COPY /rootfs/ / # buildkit
# Mon, 28 Dec 2026 22:02:49 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261227.0.654923' /etc/os-release # buildkit
# Mon, 28 Dec 2026 22:02:49 GMT
ENV LANG=C.UTF-8
# Mon, 28 Dec 2026 22:02:49 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:2f6024d758512470d114f60afb6649f93d19db8c85097273350c50d60672c736`  
		Last Modified: Mon, 28 Dec 2026 22:03:46 GMT  
		Size: 334.1 MB (334056547 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ac2ce80369709140a283beed4588869c946efde2a7342f11533636e14b94ae1`  
		Last Modified: Mon, 28 Dec 2026 22:03:39 GMT  
		Size: 12.6 KB (12581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:multilib-devel` - unknown; unknown

```console
$ docker pull archlinux@sha256:9053ca4e6c1f173480f3d02297cade1965cd9cf4a922049b7000d0f4d2cf8138
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.9 MB (14903979 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c895b6157d5299e2851457e08fb51bfc3f7370180d0a576992421855e156ff4`

```dockerfile
```

-	Layers:
	-	`sha256:5ba5acd2900e1eba1d95c48ee38c8aff7e1018d8fac1e3b62a11ab6f798a870f`  
		Last Modified: Mon, 28 Dec 2026 22:03:40 GMT  
		Size: 14.9 MB (14892211 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eb1ac2bf0584b29c810f081562bafb9869dfead28fcc34a8ad4ded1dfe6f2873`  
		Last Modified: Mon, 28 Dec 2026 22:03:39 GMT  
		Size: 11.8 KB (11768 bytes)  
		MIME: application/vnd.in-toto+json

## `archlinux:multilib-devel-20261227.0.654923`

```console
$ docker pull archlinux@sha256:fca141f27623b8ab2d1e4330a0d56f3314b1e3aaed62e73c9d6153881b7c721b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:multilib-devel-20261227.0.654923` - linux; amd64

```console
$ docker pull archlinux@sha256:f2436da7d1ace56db19516dd75114dcab9d0585a147bdf7b12fc45be6e5923a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **334.1 MB (334069128 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b89cd485b85172f782aebc24427b2ba4075b3b26a0cdb150cc64f05781bca2e9`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.title=Arch Linux multilib-devel Image
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.version=20261227.0.654923
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.created=2026-12-27T00:09:27+00:00
# Mon, 28 Dec 2026 22:02:42 GMT
COPY /rootfs/ / # buildkit
# Mon, 28 Dec 2026 22:02:49 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261227.0.654923' /etc/os-release # buildkit
# Mon, 28 Dec 2026 22:02:49 GMT
ENV LANG=C.UTF-8
# Mon, 28 Dec 2026 22:02:49 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:2f6024d758512470d114f60afb6649f93d19db8c85097273350c50d60672c736`  
		Last Modified: Mon, 28 Dec 2026 22:03:46 GMT  
		Size: 334.1 MB (334056547 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ac2ce80369709140a283beed4588869c946efde2a7342f11533636e14b94ae1`  
		Last Modified: Mon, 28 Dec 2026 22:03:39 GMT  
		Size: 12.6 KB (12581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:multilib-devel-20261227.0.654923` - unknown; unknown

```console
$ docker pull archlinux@sha256:9053ca4e6c1f173480f3d02297cade1965cd9cf4a922049b7000d0f4d2cf8138
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.9 MB (14903979 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c895b6157d5299e2851457e08fb51bfc3f7370180d0a576992421855e156ff4`

```dockerfile
```

-	Layers:
	-	`sha256:5ba5acd2900e1eba1d95c48ee38c8aff7e1018d8fac1e3b62a11ab6f798a870f`  
		Last Modified: Mon, 28 Dec 2026 22:03:40 GMT  
		Size: 14.9 MB (14892211 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eb1ac2bf0584b29c810f081562bafb9869dfead28fcc34a8ad4ded1dfe6f2873`  
		Last Modified: Mon, 28 Dec 2026 22:03:39 GMT  
		Size: 11.8 KB (11768 bytes)  
		MIME: application/vnd.in-toto+json
