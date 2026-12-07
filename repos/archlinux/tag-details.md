<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `archlinux`

-	[`archlinux:base`](#archlinuxbase)
-	[`archlinux:base-20261206.0.635019`](#archlinuxbase-202612060635019)
-	[`archlinux:base-devel`](#archlinuxbase-devel)
-	[`archlinux:base-devel-20261206.0.635019`](#archlinuxbase-devel-202612060635019)
-	[`archlinux:latest`](#archlinuxlatest)
-	[`archlinux:multilib-devel`](#archlinuxmultilib-devel)
-	[`archlinux:multilib-devel-20261206.0.635019`](#archlinuxmultilib-devel-202612060635019)

## `archlinux:base`

```console
$ docker pull archlinux@sha256:7ce4d7b3fadf988721f261c0905557907eaa30f6edc3ada279b0515cdfe567bc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:base` - linux; amd64

```console
$ docker pull archlinux@sha256:0324bd70c1c4b19f8fbaf4e3e288445ca85fda2b511567e8696e6c395e6c6917
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.4 MB (134422487 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18430017fe50857a2d2e07ebcd206a371bf3d4e3a381dff8cfd68d4b776432cf`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.title=Arch Linux base Image
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.version=20261206.0.635019
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.created=2026-12-06T00:09:15+00:00
# Mon, 07 Dec 2026 19:28:21 GMT
COPY /rootfs/ / # buildkit
# Mon, 07 Dec 2026 19:28:23 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261206.0.635019' /etc/os-release # buildkit
# Mon, 07 Dec 2026 19:28:23 GMT
ENV LANG=C.UTF-8
# Mon, 07 Dec 2026 19:28:23 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:73459c5523363caf4bb4e08335ce44a2146a4dfe493ed16d89c18992e08621f2`  
		Last Modified: Mon, 07 Dec 2026 19:28:48 GMT  
		Size: 134.4 MB (134413772 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44f88817fda9b9407692878a5e4656bdabb2c5d92e83f8b01ec240df7dd28c0d`  
		Last Modified: Mon, 07 Dec 2026 19:28:45 GMT  
		Size: 8.7 KB (8715 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:base` - unknown; unknown

```console
$ docker pull archlinux@sha256:8990dd63f48d7fd6ef65a4d33d4974310792aadf7d311030c64c989b0b0c6d25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.3 MB (8253235 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7ac95f1c786d2d536eb5fcebebbfadf32046b310efd86e828ff3e001ab96063`

```dockerfile
```

-	Layers:
	-	`sha256:9fa327d4b3621b145ee1e0a99d2474481ab8b1385f72336a8b0bf3d90bcb9106`  
		Last Modified: Mon, 07 Dec 2026 19:28:45 GMT  
		Size: 8.2 MB (8241306 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:96de4b8dccb764cabe08d4271d89e1c33e53689fdc5b3abaa7c8f0b057109ecf`  
		Last Modified: Mon, 07 Dec 2026 19:28:45 GMT  
		Size: 11.9 KB (11929 bytes)  
		MIME: application/vnd.in-toto+json

## `archlinux:base-20261206.0.635019`

```console
$ docker pull archlinux@sha256:7ce4d7b3fadf988721f261c0905557907eaa30f6edc3ada279b0515cdfe567bc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:base-20261206.0.635019` - linux; amd64

```console
$ docker pull archlinux@sha256:0324bd70c1c4b19f8fbaf4e3e288445ca85fda2b511567e8696e6c395e6c6917
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.4 MB (134422487 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18430017fe50857a2d2e07ebcd206a371bf3d4e3a381dff8cfd68d4b776432cf`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.title=Arch Linux base Image
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.version=20261206.0.635019
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.created=2026-12-06T00:09:15+00:00
# Mon, 07 Dec 2026 19:28:21 GMT
COPY /rootfs/ / # buildkit
# Mon, 07 Dec 2026 19:28:23 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261206.0.635019' /etc/os-release # buildkit
# Mon, 07 Dec 2026 19:28:23 GMT
ENV LANG=C.UTF-8
# Mon, 07 Dec 2026 19:28:23 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:73459c5523363caf4bb4e08335ce44a2146a4dfe493ed16d89c18992e08621f2`  
		Last Modified: Mon, 07 Dec 2026 19:28:48 GMT  
		Size: 134.4 MB (134413772 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44f88817fda9b9407692878a5e4656bdabb2c5d92e83f8b01ec240df7dd28c0d`  
		Last Modified: Mon, 07 Dec 2026 19:28:45 GMT  
		Size: 8.7 KB (8715 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:base-20261206.0.635019` - unknown; unknown

```console
$ docker pull archlinux@sha256:8990dd63f48d7fd6ef65a4d33d4974310792aadf7d311030c64c989b0b0c6d25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.3 MB (8253235 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7ac95f1c786d2d536eb5fcebebbfadf32046b310efd86e828ff3e001ab96063`

```dockerfile
```

-	Layers:
	-	`sha256:9fa327d4b3621b145ee1e0a99d2474481ab8b1385f72336a8b0bf3d90bcb9106`  
		Last Modified: Mon, 07 Dec 2026 19:28:45 GMT  
		Size: 8.2 MB (8241306 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:96de4b8dccb764cabe08d4271d89e1c33e53689fdc5b3abaa7c8f0b057109ecf`  
		Last Modified: Mon, 07 Dec 2026 19:28:45 GMT  
		Size: 11.9 KB (11929 bytes)  
		MIME: application/vnd.in-toto+json

## `archlinux:base-devel`

```console
$ docker pull archlinux@sha256:4ae23828f35c51930f5c86bb48832100e371907cd9762bd1a1ff5dcee6dae062
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:base-devel` - linux; amd64

```console
$ docker pull archlinux@sha256:6fffcf3bdd36db50c688ec6dbb3cbf563eea7386f952bff0d697af98077ff2a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **312.9 MB (312927881 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5bc201f5ba4fa1dca33ad4979ec0031e490225973d7ecdb8927c814e75f7ba2`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 07 Dec 2026 19:29:34 GMT
LABEL org.opencontainers.image.title=Arch Linux base-devel Image
# Mon, 07 Dec 2026 19:29:34 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 07 Dec 2026 19:29:34 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 07 Dec 2026 19:29:34 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 07 Dec 2026 19:29:34 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 07 Dec 2026 19:29:34 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 07 Dec 2026 19:29:34 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 07 Dec 2026 19:29:34 GMT
LABEL org.opencontainers.image.version=20261206.0.635019
# Mon, 07 Dec 2026 19:29:34 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 07 Dec 2026 19:29:34 GMT
LABEL org.opencontainers.image.created=2026-12-06T00:09:15+00:00
# Mon, 07 Dec 2026 19:29:34 GMT
COPY /rootfs/ / # buildkit
# Mon, 07 Dec 2026 19:29:41 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261206.0.635019' /etc/os-release # buildkit
# Mon, 07 Dec 2026 19:29:41 GMT
ENV LANG=C.UTF-8
# Mon, 07 Dec 2026 19:29:41 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:fafd553962620279b1217d56ed6e2f0fa05edeb66a3fc62193dbdf97bf8390f7`  
		Last Modified: Mon, 07 Dec 2026 19:30:39 GMT  
		Size: 312.9 MB (312916324 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39155a1e607ee3c7c639be122f6dee0c7c437ff311c5136067a54528d8a3440e`  
		Last Modified: Mon, 07 Dec 2026 19:30:33 GMT  
		Size: 11.6 KB (11557 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:base-devel` - unknown; unknown

```console
$ docker pull archlinux@sha256:3b3de29fcf258f64e8a253e95d3e245031ce40515363d767fdcff40c4432ec55
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.6 MB (14583249 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34e19b42bf0a3ef148af13911db6f46810c5d3e5274e2884269425442cc30854`

```dockerfile
```

-	Layers:
	-	`sha256:6b931805d10ed69a599c5c2a080b6b2f7fe65cbb537ce7df1326a847db7b4ec5`  
		Last Modified: Mon, 07 Dec 2026 19:30:33 GMT  
		Size: 14.6 MB (14571537 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dbf23bf9451b85e3f0a29ba71b613d0eda9a990d5a356fa82673dc370257c801`  
		Last Modified: Mon, 07 Dec 2026 19:30:33 GMT  
		Size: 11.7 KB (11712 bytes)  
		MIME: application/vnd.in-toto+json

## `archlinux:base-devel-20261206.0.635019`

```console
$ docker pull archlinux@sha256:4ae23828f35c51930f5c86bb48832100e371907cd9762bd1a1ff5dcee6dae062
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:base-devel-20261206.0.635019` - linux; amd64

```console
$ docker pull archlinux@sha256:6fffcf3bdd36db50c688ec6dbb3cbf563eea7386f952bff0d697af98077ff2a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **312.9 MB (312927881 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5bc201f5ba4fa1dca33ad4979ec0031e490225973d7ecdb8927c814e75f7ba2`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 07 Dec 2026 19:29:34 GMT
LABEL org.opencontainers.image.title=Arch Linux base-devel Image
# Mon, 07 Dec 2026 19:29:34 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 07 Dec 2026 19:29:34 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 07 Dec 2026 19:29:34 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 07 Dec 2026 19:29:34 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 07 Dec 2026 19:29:34 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 07 Dec 2026 19:29:34 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 07 Dec 2026 19:29:34 GMT
LABEL org.opencontainers.image.version=20261206.0.635019
# Mon, 07 Dec 2026 19:29:34 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 07 Dec 2026 19:29:34 GMT
LABEL org.opencontainers.image.created=2026-12-06T00:09:15+00:00
# Mon, 07 Dec 2026 19:29:34 GMT
COPY /rootfs/ / # buildkit
# Mon, 07 Dec 2026 19:29:41 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261206.0.635019' /etc/os-release # buildkit
# Mon, 07 Dec 2026 19:29:41 GMT
ENV LANG=C.UTF-8
# Mon, 07 Dec 2026 19:29:41 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:fafd553962620279b1217d56ed6e2f0fa05edeb66a3fc62193dbdf97bf8390f7`  
		Last Modified: Mon, 07 Dec 2026 19:30:39 GMT  
		Size: 312.9 MB (312916324 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39155a1e607ee3c7c639be122f6dee0c7c437ff311c5136067a54528d8a3440e`  
		Last Modified: Mon, 07 Dec 2026 19:30:33 GMT  
		Size: 11.6 KB (11557 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:base-devel-20261206.0.635019` - unknown; unknown

```console
$ docker pull archlinux@sha256:3b3de29fcf258f64e8a253e95d3e245031ce40515363d767fdcff40c4432ec55
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.6 MB (14583249 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34e19b42bf0a3ef148af13911db6f46810c5d3e5274e2884269425442cc30854`

```dockerfile
```

-	Layers:
	-	`sha256:6b931805d10ed69a599c5c2a080b6b2f7fe65cbb537ce7df1326a847db7b4ec5`  
		Last Modified: Mon, 07 Dec 2026 19:30:33 GMT  
		Size: 14.6 MB (14571537 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dbf23bf9451b85e3f0a29ba71b613d0eda9a990d5a356fa82673dc370257c801`  
		Last Modified: Mon, 07 Dec 2026 19:30:33 GMT  
		Size: 11.7 KB (11712 bytes)  
		MIME: application/vnd.in-toto+json

## `archlinux:latest`

```console
$ docker pull archlinux@sha256:7ce4d7b3fadf988721f261c0905557907eaa30f6edc3ada279b0515cdfe567bc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:latest` - linux; amd64

```console
$ docker pull archlinux@sha256:0324bd70c1c4b19f8fbaf4e3e288445ca85fda2b511567e8696e6c395e6c6917
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.4 MB (134422487 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18430017fe50857a2d2e07ebcd206a371bf3d4e3a381dff8cfd68d4b776432cf`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.title=Arch Linux base Image
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.version=20261206.0.635019
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 07 Dec 2026 19:28:21 GMT
LABEL org.opencontainers.image.created=2026-12-06T00:09:15+00:00
# Mon, 07 Dec 2026 19:28:21 GMT
COPY /rootfs/ / # buildkit
# Mon, 07 Dec 2026 19:28:23 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261206.0.635019' /etc/os-release # buildkit
# Mon, 07 Dec 2026 19:28:23 GMT
ENV LANG=C.UTF-8
# Mon, 07 Dec 2026 19:28:23 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:73459c5523363caf4bb4e08335ce44a2146a4dfe493ed16d89c18992e08621f2`  
		Last Modified: Mon, 07 Dec 2026 19:28:48 GMT  
		Size: 134.4 MB (134413772 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44f88817fda9b9407692878a5e4656bdabb2c5d92e83f8b01ec240df7dd28c0d`  
		Last Modified: Mon, 07 Dec 2026 19:28:45 GMT  
		Size: 8.7 KB (8715 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:latest` - unknown; unknown

```console
$ docker pull archlinux@sha256:8990dd63f48d7fd6ef65a4d33d4974310792aadf7d311030c64c989b0b0c6d25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.3 MB (8253235 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7ac95f1c786d2d536eb5fcebebbfadf32046b310efd86e828ff3e001ab96063`

```dockerfile
```

-	Layers:
	-	`sha256:9fa327d4b3621b145ee1e0a99d2474481ab8b1385f72336a8b0bf3d90bcb9106`  
		Last Modified: Mon, 07 Dec 2026 19:28:45 GMT  
		Size: 8.2 MB (8241306 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:96de4b8dccb764cabe08d4271d89e1c33e53689fdc5b3abaa7c8f0b057109ecf`  
		Last Modified: Mon, 07 Dec 2026 19:28:45 GMT  
		Size: 11.9 KB (11929 bytes)  
		MIME: application/vnd.in-toto+json

## `archlinux:multilib-devel`

```console
$ docker pull archlinux@sha256:835bf0c09642645ef81691e074c9e39e0e5de3cbd0f248be8c3468e841747638
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:multilib-devel` - linux; amd64

```console
$ docker pull archlinux@sha256:e05d9b409b24ba30b5bb9382d7447249110ea7f566587bcbaf757ac1788f0613
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **335.4 MB (335402306 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:72361820fb13e0aa33f65fce0656048a47b0ffb5d3df1ba2cb6c0bd9d0ff32a6`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 07 Dec 2026 19:29:25 GMT
LABEL org.opencontainers.image.title=Arch Linux multilib-devel Image
# Mon, 07 Dec 2026 19:29:25 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 07 Dec 2026 19:29:25 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 07 Dec 2026 19:29:25 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 07 Dec 2026 19:29:25 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 07 Dec 2026 19:29:25 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 07 Dec 2026 19:29:25 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 07 Dec 2026 19:29:25 GMT
LABEL org.opencontainers.image.version=20261206.0.635019
# Mon, 07 Dec 2026 19:29:25 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 07 Dec 2026 19:29:25 GMT
LABEL org.opencontainers.image.created=2026-12-06T00:09:15+00:00
# Mon, 07 Dec 2026 19:29:25 GMT
COPY /rootfs/ / # buildkit
# Mon, 07 Dec 2026 19:29:33 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261206.0.635019' /etc/os-release # buildkit
# Mon, 07 Dec 2026 19:29:33 GMT
ENV LANG=C.UTF-8
# Mon, 07 Dec 2026 19:29:33 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:60daa96c326cd248e8a6e780f5ee8876b5bcb42de5dcffb5b1419c9bf8e81c0f`  
		Last Modified: Mon, 07 Dec 2026 19:30:31 GMT  
		Size: 335.4 MB (335389500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:405e43163191b30b2e28d1396a6ca2adc3173c02552b65e09a9b1baa1b58583d`  
		Last Modified: Mon, 07 Dec 2026 19:30:24 GMT  
		Size: 12.8 KB (12806 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:multilib-devel` - unknown; unknown

```console
$ docker pull archlinux@sha256:0d8e0298706da7dbe7bf124bc1ed6c31f7cde62909b22f691acf8254a1b2daea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.9 MB (14854393 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d020e50431bf2300372f7c7c78d01787bd44aa3551d8c8eda9db2af744a27383`

```dockerfile
```

-	Layers:
	-	`sha256:6c843f613c1d69b1978d57e64d50231cb1346964501a9ee8fe3034c9abc5e26b`  
		Last Modified: Mon, 07 Dec 2026 19:30:24 GMT  
		Size: 14.8 MB (14842625 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:719aff9cdb0aee1d0e4961e50dd71aa8ccecb93e198f2f004dd27eb64bf794c0`  
		Last Modified: Mon, 07 Dec 2026 19:30:24 GMT  
		Size: 11.8 KB (11768 bytes)  
		MIME: application/vnd.in-toto+json

## `archlinux:multilib-devel-20261206.0.635019`

```console
$ docker pull archlinux@sha256:835bf0c09642645ef81691e074c9e39e0e5de3cbd0f248be8c3468e841747638
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:multilib-devel-20261206.0.635019` - linux; amd64

```console
$ docker pull archlinux@sha256:e05d9b409b24ba30b5bb9382d7447249110ea7f566587bcbaf757ac1788f0613
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **335.4 MB (335402306 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:72361820fb13e0aa33f65fce0656048a47b0ffb5d3df1ba2cb6c0bd9d0ff32a6`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 07 Dec 2026 19:29:25 GMT
LABEL org.opencontainers.image.title=Arch Linux multilib-devel Image
# Mon, 07 Dec 2026 19:29:25 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 07 Dec 2026 19:29:25 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 07 Dec 2026 19:29:25 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 07 Dec 2026 19:29:25 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 07 Dec 2026 19:29:25 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 07 Dec 2026 19:29:25 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 07 Dec 2026 19:29:25 GMT
LABEL org.opencontainers.image.version=20261206.0.635019
# Mon, 07 Dec 2026 19:29:25 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 07 Dec 2026 19:29:25 GMT
LABEL org.opencontainers.image.created=2026-12-06T00:09:15+00:00
# Mon, 07 Dec 2026 19:29:25 GMT
COPY /rootfs/ / # buildkit
# Mon, 07 Dec 2026 19:29:33 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261206.0.635019' /etc/os-release # buildkit
# Mon, 07 Dec 2026 19:29:33 GMT
ENV LANG=C.UTF-8
# Mon, 07 Dec 2026 19:29:33 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:60daa96c326cd248e8a6e780f5ee8876b5bcb42de5dcffb5b1419c9bf8e81c0f`  
		Last Modified: Mon, 07 Dec 2026 19:30:31 GMT  
		Size: 335.4 MB (335389500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:405e43163191b30b2e28d1396a6ca2adc3173c02552b65e09a9b1baa1b58583d`  
		Last Modified: Mon, 07 Dec 2026 19:30:24 GMT  
		Size: 12.8 KB (12806 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:multilib-devel-20261206.0.635019` - unknown; unknown

```console
$ docker pull archlinux@sha256:0d8e0298706da7dbe7bf124bc1ed6c31f7cde62909b22f691acf8254a1b2daea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.9 MB (14854393 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d020e50431bf2300372f7c7c78d01787bd44aa3551d8c8eda9db2af744a27383`

```dockerfile
```

-	Layers:
	-	`sha256:6c843f613c1d69b1978d57e64d50231cb1346964501a9ee8fe3034c9abc5e26b`  
		Last Modified: Mon, 07 Dec 2026 19:30:24 GMT  
		Size: 14.8 MB (14842625 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:719aff9cdb0aee1d0e4961e50dd71aa8ccecb93e198f2f004dd27eb64bf794c0`  
		Last Modified: Mon, 07 Dec 2026 19:30:24 GMT  
		Size: 11.8 KB (11768 bytes)  
		MIME: application/vnd.in-toto+json
