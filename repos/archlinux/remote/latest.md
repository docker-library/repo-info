## `archlinux:latest`

```console
$ docker pull archlinux@sha256:ff915a70e9b20e35d4bd0b596df4d5955ad252c3df03b9fcc8f71890ea5ae334
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:latest` - linux; amd64

```console
$ docker pull archlinux@sha256:4d20337386fe97f8da4f9815250ea19adbb813db31a8e2cf47d9c8dceefd6c7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **133.8 MB (133756594 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:10ce2859f6a2d8d692579663dac9ac0d30c1af993dfb9b331468ce486fc3e0fb`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:03 GMT
LABEL org.opencontainers.image.title=Arch Linux base Image
# Tue, 22 Dec 2026 01:06:03 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Tue, 22 Dec 2026 01:06:03 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Tue, 22 Dec 2026 01:06:03 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Tue, 22 Dec 2026 01:06:03 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Tue, 22 Dec 2026 01:06:03 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Tue, 22 Dec 2026 01:06:03 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Tue, 22 Dec 2026 01:06:03 GMT
LABEL org.opencontainers.image.version=20261220.0.641360
# Tue, 22 Dec 2026 01:06:03 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Tue, 22 Dec 2026 01:06:03 GMT
LABEL org.opencontainers.image.created=2026-12-20T00:09:15+00:00
# Tue, 22 Dec 2026 01:06:03 GMT
COPY /rootfs/ / # buildkit
# Tue, 22 Dec 2026 01:06:06 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261220.0.641360' /etc/os-release # buildkit
# Tue, 22 Dec 2026 01:06:06 GMT
ENV LANG=C.UTF-8
# Tue, 22 Dec 2026 01:06:06 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:ad824bf9064968ec9db10b6909f4ba5bf5dd5caaa05cf24045c6040cd8a2bc6f`  
		Last Modified: Tue, 22 Dec 2026 01:06:33 GMT  
		Size: 133.7 MB (133747898 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:844c1e93f594c3fa8e81ba24b999a543d71965d4e2b7515616dbdd25f6938503`  
		Last Modified: Tue, 22 Dec 2026 01:06:30 GMT  
		Size: 8.7 KB (8696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:latest` - unknown; unknown

```console
$ docker pull archlinux@sha256:a5828d41806308b880f731ea13f9e32c49b92469e9d9d42c0dd879e8be17a468
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.3 MB (8288104 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e7879e2843e1ad98406ccf1d878871863d4119966df781bc0e2813a34e6a39b0`

```dockerfile
```

-	Layers:
	-	`sha256:72c0ccfdf8d301bcc0385ddc8afb74588f6fea7a4b8323f6d2dfb87d6c2cddb2`  
		Last Modified: Tue, 22 Dec 2026 01:06:30 GMT  
		Size: 8.3 MB (8276175 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:54bacfda9d55b7649e163d74ecc0ddaffcb5c3d99eab790e8b74fe38dca69e0a`  
		Last Modified: Tue, 22 Dec 2026 01:06:30 GMT  
		Size: 11.9 KB (11929 bytes)  
		MIME: application/vnd.in-toto+json
