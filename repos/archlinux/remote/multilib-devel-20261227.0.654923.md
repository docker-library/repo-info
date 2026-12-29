## `archlinux:multilib-devel-20261227.0.654923`

```console
$ docker pull archlinux@sha256:fca141f27623b8ab2d1e4330a0d56f3314b1e3aaed62e73c9d6153881b7c721b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:multilib-devel-20261227.0.654923` - linux; amd64

```console
$ docker pull archlinux@sha256:f2436da7d1ace56db19516dd75114dcab9d0585a147bdf7b12fc45be6e5923a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **334.1 MB (334069128 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b89cd485b85172f782aebc24427b2ba4075b3b26a0cdb150cc64f05781bca2e9`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.title=Arch Linux multilib-devel Image
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.version=20261227.0.654923
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL org.opencontainers.image.created=2026-12-27T00:09:27+00:00
# Mon, 28 Dec 2026 22:02:42 GMT
COPY /rootfs/ / # buildkit
# Mon, 28 Dec 2026 22:02:49 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261227.0.654923' /etc/os-release # buildkit
# Mon, 28 Dec 2026 22:02:49 GMT
ENV LANG=C.UTF-8
# Mon, 28 Dec 2026 22:02:49 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:2f6024d758512470d114f60afb6649f93d19db8c85097273350c50d60672c736`  
		Last Modified: Mon, 28 Dec 2026 22:03:46 GMT  
		Size: 334.1 MB (334056547 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ac2ce80369709140a283beed4588869c946efde2a7342f11533636e14b94ae1`  
		Last Modified: Mon, 28 Dec 2026 22:03:39 GMT  
		Size: 12.6 KB (12581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:multilib-devel-20261227.0.654923` - unknown; unknown

```console
$ docker pull archlinux@sha256:9053ca4e6c1f173480f3d02297cade1965cd9cf4a922049b7000d0f4d2cf8138
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.9 MB (14903979 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c895b6157d5299e2851457e08fb51bfc3f7370180d0a576992421855e156ff4`

```dockerfile
```

-	Layers:
	-	`sha256:5ba5acd2900e1eba1d95c48ee38c8aff7e1018d8fac1e3b62a11ab6f798a870f`  
		Last Modified: Mon, 28 Dec 2026 22:03:40 GMT  
		Size: 14.9 MB (14892211 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eb1ac2bf0584b29c810f081562bafb9869dfead28fcc34a8ad4ded1dfe6f2873`  
		Last Modified: Mon, 28 Dec 2026 22:03:39 GMT  
		Size: 11.8 KB (11768 bytes)  
		MIME: application/vnd.in-toto+json
