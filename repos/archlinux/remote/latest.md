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
