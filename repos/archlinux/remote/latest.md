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
