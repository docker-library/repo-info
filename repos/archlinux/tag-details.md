<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `archlinux`

-	[`archlinux:base`](#archlinuxbase)
-	[`archlinux:base-20261213.0.638843`](#archlinuxbase-202612130638843)
-	[`archlinux:base-devel`](#archlinuxbase-devel)
-	[`archlinux:base-devel-20261213.0.638843`](#archlinuxbase-devel-202612130638843)
-	[`archlinux:latest`](#archlinuxlatest)
-	[`archlinux:multilib-devel`](#archlinuxmultilib-devel)
-	[`archlinux:multilib-devel-20261213.0.638843`](#archlinuxmultilib-devel-202612130638843)

## `archlinux:base`

```console
$ docker pull archlinux@sha256:41533ff3bb032b592d715e3b9cb77853bb2135778af096eb618cec6e80eac08c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:base` - linux; amd64

```console
$ docker pull archlinux@sha256:02487d5634a88ef78f93874fa4008dfd60c20cd785cb7dccb0757b130cf49662
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **133.7 MB (133691938 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:815bb91015ca087e17529cb5346f89da5cf5d5cbce7d556acc2f0f2c0245ebf9`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.title=Arch Linux base Image
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.version=20261213.0.638843
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.created=2026-12-13T00:08:58+00:00
# Mon, 14 Dec 2026 19:19:22 GMT
COPY /rootfs/ / # buildkit
# Mon, 14 Dec 2026 19:19:24 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261213.0.638843' /etc/os-release # buildkit
# Mon, 14 Dec 2026 19:19:24 GMT
ENV LANG=C.UTF-8
# Mon, 14 Dec 2026 19:19:24 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:b5148c52040d61e0d5c0dc280c73f62c084004cbd4830e2af4fbe77f80a0bc4d`  
		Last Modified: Mon, 14 Dec 2026 19:19:50 GMT  
		Size: 133.7 MB (133683229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:388afbf03cc33d9c9048b67e4ba8d8f44e6c97effec1188cbbe34b7a685c7848`  
		Last Modified: Mon, 14 Dec 2026 19:19:47 GMT  
		Size: 8.7 KB (8709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:base` - unknown; unknown

```console
$ docker pull archlinux@sha256:cc896dd3cb6c4dc4d4cdce83ee1b8cc4a5e354ccdfa432a5a73e7ce4e7d524f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.3 MB (8252635 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ee8dd5b0da20e270b264a22e52811167a644a36a5a9ac7006059c1bf1ab8bba`

```dockerfile
```

-	Layers:
	-	`sha256:4a345c9e63ddc938219668dac3c66798797b5e7edeae3199461e47fb41552923`  
		Last Modified: Mon, 14 Dec 2026 19:19:47 GMT  
		Size: 8.2 MB (8240706 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c66c72a8e6dd6b89379197d9b205f8eca0beaeda658f6e893d96f5d2d97cc642`  
		Last Modified: Mon, 14 Dec 2026 19:19:47 GMT  
		Size: 11.9 KB (11929 bytes)  
		MIME: application/vnd.in-toto+json

## `archlinux:base-20261213.0.638843`

```console
$ docker pull archlinux@sha256:41533ff3bb032b592d715e3b9cb77853bb2135778af096eb618cec6e80eac08c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:base-20261213.0.638843` - linux; amd64

```console
$ docker pull archlinux@sha256:02487d5634a88ef78f93874fa4008dfd60c20cd785cb7dccb0757b130cf49662
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **133.7 MB (133691938 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:815bb91015ca087e17529cb5346f89da5cf5d5cbce7d556acc2f0f2c0245ebf9`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.title=Arch Linux base Image
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.version=20261213.0.638843
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.created=2026-12-13T00:08:58+00:00
# Mon, 14 Dec 2026 19:19:22 GMT
COPY /rootfs/ / # buildkit
# Mon, 14 Dec 2026 19:19:24 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261213.0.638843' /etc/os-release # buildkit
# Mon, 14 Dec 2026 19:19:24 GMT
ENV LANG=C.UTF-8
# Mon, 14 Dec 2026 19:19:24 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:b5148c52040d61e0d5c0dc280c73f62c084004cbd4830e2af4fbe77f80a0bc4d`  
		Last Modified: Mon, 14 Dec 2026 19:19:50 GMT  
		Size: 133.7 MB (133683229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:388afbf03cc33d9c9048b67e4ba8d8f44e6c97effec1188cbbe34b7a685c7848`  
		Last Modified: Mon, 14 Dec 2026 19:19:47 GMT  
		Size: 8.7 KB (8709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:base-20261213.0.638843` - unknown; unknown

```console
$ docker pull archlinux@sha256:cc896dd3cb6c4dc4d4cdce83ee1b8cc4a5e354ccdfa432a5a73e7ce4e7d524f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.3 MB (8252635 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ee8dd5b0da20e270b264a22e52811167a644a36a5a9ac7006059c1bf1ab8bba`

```dockerfile
```

-	Layers:
	-	`sha256:4a345c9e63ddc938219668dac3c66798797b5e7edeae3199461e47fb41552923`  
		Last Modified: Mon, 14 Dec 2026 19:19:47 GMT  
		Size: 8.2 MB (8240706 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c66c72a8e6dd6b89379197d9b205f8eca0beaeda658f6e893d96f5d2d97cc642`  
		Last Modified: Mon, 14 Dec 2026 19:19:47 GMT  
		Size: 11.9 KB (11929 bytes)  
		MIME: application/vnd.in-toto+json

## `archlinux:base-devel`

```console
$ docker pull archlinux@sha256:77c25013573c376b92eb96021aa0e2920d7430c0cb81c44dcfe98838d4b05b4a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:base-devel` - linux; amd64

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

### `archlinux:base-devel` - unknown; unknown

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

## `archlinux:latest`

```console
$ docker pull archlinux@sha256:41533ff3bb032b592d715e3b9cb77853bb2135778af096eb618cec6e80eac08c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:latest` - linux; amd64

```console
$ docker pull archlinux@sha256:02487d5634a88ef78f93874fa4008dfd60c20cd785cb7dccb0757b130cf49662
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **133.7 MB (133691938 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:815bb91015ca087e17529cb5346f89da5cf5d5cbce7d556acc2f0f2c0245ebf9`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.title=Arch Linux base Image
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.version=20261213.0.638843
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 14 Dec 2026 19:19:22 GMT
LABEL org.opencontainers.image.created=2026-12-13T00:08:58+00:00
# Mon, 14 Dec 2026 19:19:22 GMT
COPY /rootfs/ / # buildkit
# Mon, 14 Dec 2026 19:19:24 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261213.0.638843' /etc/os-release # buildkit
# Mon, 14 Dec 2026 19:19:24 GMT
ENV LANG=C.UTF-8
# Mon, 14 Dec 2026 19:19:24 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:b5148c52040d61e0d5c0dc280c73f62c084004cbd4830e2af4fbe77f80a0bc4d`  
		Last Modified: Mon, 14 Dec 2026 19:19:50 GMT  
		Size: 133.7 MB (133683229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:388afbf03cc33d9c9048b67e4ba8d8f44e6c97effec1188cbbe34b7a685c7848`  
		Last Modified: Mon, 14 Dec 2026 19:19:47 GMT  
		Size: 8.7 KB (8709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:latest` - unknown; unknown

```console
$ docker pull archlinux@sha256:cc896dd3cb6c4dc4d4cdce83ee1b8cc4a5e354ccdfa432a5a73e7ce4e7d524f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.3 MB (8252635 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ee8dd5b0da20e270b264a22e52811167a644a36a5a9ac7006059c1bf1ab8bba`

```dockerfile
```

-	Layers:
	-	`sha256:4a345c9e63ddc938219668dac3c66798797b5e7edeae3199461e47fb41552923`  
		Last Modified: Mon, 14 Dec 2026 19:19:47 GMT  
		Size: 8.2 MB (8240706 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c66c72a8e6dd6b89379197d9b205f8eca0beaeda658f6e893d96f5d2d97cc642`  
		Last Modified: Mon, 14 Dec 2026 19:19:47 GMT  
		Size: 11.9 KB (11929 bytes)  
		MIME: application/vnd.in-toto+json

## `archlinux:multilib-devel`

```console
$ docker pull archlinux@sha256:0632eef1b70c5e21765ea092e04b02069d6040e43072e193c5612a416e086e02
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:multilib-devel` - linux; amd64

```console
$ docker pull archlinux@sha256:137edf9cd26cc1e5d7f44b8b593120d448ed85633e2dd0264abb02f0a37ac9b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **334.7 MB (334667819 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d7bb9723715dc80c8c8afe8c70ab14b9fb6b18eea31713a340b9f84aa172355b`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 19:20:27 GMT
LABEL org.opencontainers.image.title=Arch Linux multilib-devel Image
# Mon, 14 Dec 2026 19:20:27 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 14 Dec 2026 19:20:27 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 14 Dec 2026 19:20:27 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 14 Dec 2026 19:20:27 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 14 Dec 2026 19:20:27 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 14 Dec 2026 19:20:27 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 14 Dec 2026 19:20:27 GMT
LABEL org.opencontainers.image.version=20261213.0.638843
# Mon, 14 Dec 2026 19:20:27 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 14 Dec 2026 19:20:27 GMT
LABEL org.opencontainers.image.created=2026-12-13T00:08:58+00:00
# Mon, 14 Dec 2026 19:20:27 GMT
COPY /rootfs/ / # buildkit
# Mon, 14 Dec 2026 19:20:34 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261213.0.638843' /etc/os-release # buildkit
# Mon, 14 Dec 2026 19:20:34 GMT
ENV LANG=C.UTF-8
# Mon, 14 Dec 2026 19:20:34 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:6a6fab1550489f8a2f9aa91f0f32159cb9bc6f4479a7d1d6dbb20bc88d7a0331`  
		Last Modified: Mon, 14 Dec 2026 19:21:33 GMT  
		Size: 334.7 MB (334655035 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11360a4abeea65b0f2d9eef9e16a6c0b41f8e5ddbf4958d2723ab95afec00d1a`  
		Last Modified: Mon, 14 Dec 2026 19:21:27 GMT  
		Size: 12.8 KB (12784 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:multilib-devel` - unknown; unknown

```console
$ docker pull archlinux@sha256:639c1c29763d58921c32cad7f6bcc3cfc8a59cbd23011f5bda2d0fe077fa54dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.9 MB (14853793 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09a0b738de4b2b356afefdc45138366f93ac6154381672e5df794bebcca49707`

```dockerfile
```

-	Layers:
	-	`sha256:1b5e0d436be3b4ac8daacae19841fb4df829af30e67bb815fc97b32f558aba00`  
		Last Modified: Mon, 14 Dec 2026 19:21:27 GMT  
		Size: 14.8 MB (14842025 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c1080965258052d9d901d3e356693ee7f7c0c41c2946af9cac9ff35d93b61783`  
		Last Modified: Mon, 14 Dec 2026 19:21:27 GMT  
		Size: 11.8 KB (11768 bytes)  
		MIME: application/vnd.in-toto+json

## `archlinux:multilib-devel-20261213.0.638843`

```console
$ docker pull archlinux@sha256:0632eef1b70c5e21765ea092e04b02069d6040e43072e193c5612a416e086e02
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:multilib-devel-20261213.0.638843` - linux; amd64

```console
$ docker pull archlinux@sha256:137edf9cd26cc1e5d7f44b8b593120d448ed85633e2dd0264abb02f0a37ac9b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **334.7 MB (334667819 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d7bb9723715dc80c8c8afe8c70ab14b9fb6b18eea31713a340b9f84aa172355b`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 19:20:27 GMT
LABEL org.opencontainers.image.title=Arch Linux multilib-devel Image
# Mon, 14 Dec 2026 19:20:27 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 14 Dec 2026 19:20:27 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 14 Dec 2026 19:20:27 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 14 Dec 2026 19:20:27 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 14 Dec 2026 19:20:27 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 14 Dec 2026 19:20:27 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 14 Dec 2026 19:20:27 GMT
LABEL org.opencontainers.image.version=20261213.0.638843
# Mon, 14 Dec 2026 19:20:27 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 14 Dec 2026 19:20:27 GMT
LABEL org.opencontainers.image.created=2026-12-13T00:08:58+00:00
# Mon, 14 Dec 2026 19:20:27 GMT
COPY /rootfs/ / # buildkit
# Mon, 14 Dec 2026 19:20:34 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261213.0.638843' /etc/os-release # buildkit
# Mon, 14 Dec 2026 19:20:34 GMT
ENV LANG=C.UTF-8
# Mon, 14 Dec 2026 19:20:34 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:6a6fab1550489f8a2f9aa91f0f32159cb9bc6f4479a7d1d6dbb20bc88d7a0331`  
		Last Modified: Mon, 14 Dec 2026 19:21:33 GMT  
		Size: 334.7 MB (334655035 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11360a4abeea65b0f2d9eef9e16a6c0b41f8e5ddbf4958d2723ab95afec00d1a`  
		Last Modified: Mon, 14 Dec 2026 19:21:27 GMT  
		Size: 12.8 KB (12784 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:multilib-devel-20261213.0.638843` - unknown; unknown

```console
$ docker pull archlinux@sha256:639c1c29763d58921c32cad7f6bcc3cfc8a59cbd23011f5bda2d0fe077fa54dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.9 MB (14853793 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09a0b738de4b2b356afefdc45138366f93ac6154381672e5df794bebcca49707`

```dockerfile
```

-	Layers:
	-	`sha256:1b5e0d436be3b4ac8daacae19841fb4df829af30e67bb815fc97b32f558aba00`  
		Last Modified: Mon, 14 Dec 2026 19:21:27 GMT  
		Size: 14.8 MB (14842025 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c1080965258052d9d901d3e356693ee7f7c0c41c2946af9cac9ff35d93b61783`  
		Last Modified: Mon, 14 Dec 2026 19:21:27 GMT  
		Size: 11.8 KB (11768 bytes)  
		MIME: application/vnd.in-toto+json
