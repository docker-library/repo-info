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
