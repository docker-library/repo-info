## `archlinux:base-devel-20261227.0.654923`

```console
$ docker pull archlinux@sha256:b24d40a3edadc14246e3a45f250e92e4f3b64a2ba56d0ba9af91e22e3f5f9dd8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:base-devel-20261227.0.654923` - linux; amd64

```console
$ docker pull archlinux@sha256:5156130a76cb30d6ac51cf4eddc9973337d5f8cf07eb40cea830850fac016f69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **311.6 MB (311587294 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b532c9c26a590d0faaa2e23e42608fc1594a6b8da04b2e3afc7c32883cfac32c`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.title=Arch Linux base-devel Image
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.version=20261227.0.654923
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 28 Dec 2026 22:02:52 GMT
LABEL org.opencontainers.image.created=2026-12-27T00:09:27+00:00
# Mon, 28 Dec 2026 22:02:52 GMT
COPY /rootfs/ / # buildkit
# Mon, 28 Dec 2026 22:02:59 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261227.0.654923' /etc/os-release # buildkit
# Mon, 28 Dec 2026 22:02:59 GMT
ENV LANG=C.UTF-8
# Mon, 28 Dec 2026 22:02:59 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:49bc9a919fdeb4a695651a89b0879a7836cf7656a80258c861d5e6a1aad0d8f2`  
		Last Modified: Mon, 28 Dec 2026 22:03:52 GMT  
		Size: 311.6 MB (311575907 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8f3e636b3420ecbec97b63aad523f4db5da2f86d3b881826091b741b0dcf325`  
		Last Modified: Mon, 28 Dec 2026 22:03:46 GMT  
		Size: 11.4 KB (11387 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:base-devel-20261227.0.654923` - unknown; unknown

```console
$ docker pull archlinux@sha256:6f7981ec7e8ae769e73e49ac8f8926e6d0d442ff824a9edac5b7b23e9cd49bfd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.6 MB (14630047 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:645e52841f548d61f199b9012cde73058423a6496248785627c891a959a8ec8a`

```dockerfile
```

-	Layers:
	-	`sha256:85373c4af5ab85927143ff5fbdd8f5b295670cd6d841af3f92ac8c192e87d2a5`  
		Last Modified: Mon, 28 Dec 2026 22:03:46 GMT  
		Size: 14.6 MB (14618335 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:23c3ef62c3f10a0caa50f55b5bd2724925aa5c386d3a926d503a2c0c0ce5abe3`  
		Last Modified: Mon, 28 Dec 2026 22:03:46 GMT  
		Size: 11.7 KB (11712 bytes)  
		MIME: application/vnd.in-toto+json
