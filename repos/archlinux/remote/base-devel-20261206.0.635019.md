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
