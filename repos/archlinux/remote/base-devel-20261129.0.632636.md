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
