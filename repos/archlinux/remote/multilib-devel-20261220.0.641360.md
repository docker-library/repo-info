## `archlinux:multilib-devel-20261220.0.641360`

```console
$ docker pull archlinux@sha256:460c676051880e74da07be791250d8990de9d81a84debe8d8d4cf56e51c8904b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:multilib-devel-20261220.0.641360` - linux; amd64

```console
$ docker pull archlinux@sha256:ab81c73f9bb78f9b3f19329c0855fa210e5e9c8179ca2b3c82e391a4f916b9ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **334.6 MB (334582841 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18bca153a944ab80a2e8511777ecaaef5ad1fa5800cbac40c35800be19d378cf`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.title=Arch Linux multilib-devel Image
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.version=20261220.0.641360
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.created=2026-12-20T00:09:15+00:00
# Tue, 22 Dec 2026 01:06:25 GMT
COPY /rootfs/ / # buildkit
# Tue, 22 Dec 2026 01:06:32 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261220.0.641360' /etc/os-release # buildkit
# Tue, 22 Dec 2026 01:06:32 GMT
ENV LANG=C.UTF-8
# Tue, 22 Dec 2026 01:06:32 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:5aa64b0f1a3ee2f2671384bda646aac133162acc79dfff95cfab5697d3315470`  
		Last Modified: Tue, 22 Dec 2026 01:07:28 GMT  
		Size: 334.6 MB (334570041 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a17ef9ad03431a76615e6661bd185ccfe160f162ca30dcd2505f40027dfc8ed`  
		Last Modified: Tue, 22 Dec 2026 01:07:21 GMT  
		Size: 12.8 KB (12800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:multilib-devel-20261220.0.641360` - unknown; unknown

```console
$ docker pull archlinux@sha256:c63d569f3e5c01ace1d0a2248ea79dc989308c1c7ab939c7e3608145570b5160
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.9 MB (14887989 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b0271feb76d52bfefa894fb124a85b5d25813303c82e7030706074924ffc1e39`

```dockerfile
```

-	Layers:
	-	`sha256:01929b91255fd0f9a3dcd249b45da44f8bb69e955f6fd044d9ae55fa949d0c1f`  
		Last Modified: Tue, 22 Dec 2026 01:07:22 GMT  
		Size: 14.9 MB (14876221 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f34bb25255403bfe5806e30e1a5919f91ec96b1af11ecb59a4e35076ea212c92`  
		Last Modified: Tue, 22 Dec 2026 01:07:21 GMT  
		Size: 11.8 KB (11768 bytes)  
		MIME: application/vnd.in-toto+json
