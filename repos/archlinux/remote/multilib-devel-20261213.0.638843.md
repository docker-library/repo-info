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
