## `archlinux:base-devel-20261213.0.638843`

```console
$ docker pull archlinux@sha256:77c25013573c376b92eb96021aa0e2920d7430c0cb81c44dcfe98838d4b05b4a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:base-devel-20261213.0.638843` - linux; amd64

```console
$ docker pull archlinux@sha256:3dde0fca7dc76d464db92f9efeeb5a2d0559719c94b7dbb646b52f73fc1bff5e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **312.2 MB (312190853 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd39b1358917459b14044d2534b498aa34af6dda481bbc1077107b1ed648e33d`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 19:20:03 GMT
LABEL org.opencontainers.image.title=Arch Linux base-devel Image
# Mon, 14 Dec 2026 19:20:03 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 14 Dec 2026 19:20:03 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 14 Dec 2026 19:20:03 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 14 Dec 2026 19:20:03 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 14 Dec 2026 19:20:03 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 14 Dec 2026 19:20:03 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 14 Dec 2026 19:20:03 GMT
LABEL org.opencontainers.image.version=20261213.0.638843
# Mon, 14 Dec 2026 19:20:03 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 14 Dec 2026 19:20:03 GMT
LABEL org.opencontainers.image.created=2026-12-13T00:08:58+00:00
# Mon, 14 Dec 2026 19:20:03 GMT
COPY /rootfs/ / # buildkit
# Mon, 14 Dec 2026 19:20:10 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261213.0.638843' /etc/os-release # buildkit
# Mon, 14 Dec 2026 19:20:10 GMT
ENV LANG=C.UTF-8
# Mon, 14 Dec 2026 19:20:10 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:e613a21a4da75cbade6b5e10a3ab97f332b102bd949a363e3e4391db7103898e`  
		Last Modified: Mon, 14 Dec 2026 19:21:01 GMT  
		Size: 312.2 MB (312179298 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdab3c208516ac255c473476929747377ecdf28f5dd27a8ee2b9675074e8b7e9`  
		Last Modified: Mon, 14 Dec 2026 19:20:55 GMT  
		Size: 11.6 KB (11555 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:base-devel-20261213.0.638843` - unknown; unknown

```console
$ docker pull archlinux@sha256:e47c8ce29fcacd09c8d46a67e4225aea75cc86e6bab4294d7e3fa3009a915265
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.6 MB (14582649 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b344233f4127d8fe707e214d210cca5891698dca3ab11a868cf922b52f26927`

```dockerfile
```

-	Layers:
	-	`sha256:c204b6a10b1144da3f269eacc75b7f12676b647cdf8876be7e1c73be9ce36b92`  
		Last Modified: Mon, 14 Dec 2026 19:20:56 GMT  
		Size: 14.6 MB (14570937 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4c9734c4ca27febae0cc506f9a91657c4768e4a2cb0c84d15c36ad3cba030682`  
		Last Modified: Mon, 14 Dec 2026 19:20:56 GMT  
		Size: 11.7 KB (11712 bytes)  
		MIME: application/vnd.in-toto+json
