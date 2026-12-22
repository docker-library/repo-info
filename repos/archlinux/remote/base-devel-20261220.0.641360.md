## `archlinux:base-devel-20261220.0.641360`

```console
$ docker pull archlinux@sha256:754e5935939a70ad97ee24578ecab61bd0d04575d9d6ad0a4063bda57c825d36
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:base-devel-20261220.0.641360` - linux; amd64

```console
$ docker pull archlinux@sha256:9ab5aada7a50a0605f5ec839d8f8ea9213b64739cc9a0e4785d63f3b076eff28
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **312.1 MB (312099337 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb6052c21658a73a12c77864692192be6af83978c7c5a1a56529bc48c6231098`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.title=Arch Linux base-devel Image
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.version=20261220.0.641360
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.created=2026-12-20T00:09:15+00:00
# Tue, 22 Dec 2026 01:06:22 GMT
COPY /rootfs/ / # buildkit
# Tue, 22 Dec 2026 01:06:29 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261220.0.641360' /etc/os-release # buildkit
# Tue, 22 Dec 2026 01:06:29 GMT
ENV LANG=C.UTF-8
# Tue, 22 Dec 2026 01:06:29 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:b8e53f45f4956125c97c14a5ecc923f84acdbb46c735b1b1b0dbe1fe9e411a2a`  
		Last Modified: Tue, 22 Dec 2026 01:07:30 GMT  
		Size: 312.1 MB (312087777 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f29c61bd4eda4a9fdcca006ca4ff305697d881d94ef3eba22d2099505b9b7c6`  
		Last Modified: Tue, 22 Dec 2026 01:07:20 GMT  
		Size: 11.6 KB (11560 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:base-devel-20261220.0.641360` - unknown; unknown

```console
$ docker pull archlinux@sha256:780a8fc07a5a6377c4ac8d2509ed8a0e4d84bf2ff684337b953b8e0c0a8a443e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.6 MB (14614056 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e04579e036ec88806a21db752f4d4b6ee7c20d1697cd4a6bcafff55764fbaf9`

```dockerfile
```

-	Layers:
	-	`sha256:5733092260f22960902843821ef7d23cc72d445fb223efb9b2d2183ce917cec5`  
		Last Modified: Tue, 22 Dec 2026 01:07:21 GMT  
		Size: 14.6 MB (14602345 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:996c8aefe11b3fc11ff6decb9323525f6f580e59972bd9d66085acfdbdf5f44a`  
		Last Modified: Tue, 22 Dec 2026 01:07:20 GMT  
		Size: 11.7 KB (11711 bytes)  
		MIME: application/vnd.in-toto+json
