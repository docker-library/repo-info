<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `archlinux`

-	[`archlinux:base`](#archlinuxbase)
-	[`archlinux:base-20261220.0.641360`](#archlinuxbase-202612200641360)
-	[`archlinux:base-devel`](#archlinuxbase-devel)
-	[`archlinux:base-devel-20261220.0.641360`](#archlinuxbase-devel-202612200641360)
-	[`archlinux:latest`](#archlinuxlatest)
-	[`archlinux:multilib-devel`](#archlinuxmultilib-devel)
-	[`archlinux:multilib-devel-20261220.0.641360`](#archlinuxmultilib-devel-202612200641360)

## `archlinux:base`

```console
$ docker pull archlinux@sha256:ff915a70e9b20e35d4bd0b596df4d5955ad252c3df03b9fcc8f71890ea5ae334
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:base` - linux; amd64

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

### `archlinux:base` - unknown; unknown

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

## `archlinux:base-20261220.0.641360`

```console
$ docker pull archlinux@sha256:ff915a70e9b20e35d4bd0b596df4d5955ad252c3df03b9fcc8f71890ea5ae334
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:base-20261220.0.641360` - linux; amd64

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

### `archlinux:base-20261220.0.641360` - unknown; unknown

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

## `archlinux:base-devel`

```console
$ docker pull archlinux@sha256:754e5935939a70ad97ee24578ecab61bd0d04575d9d6ad0a4063bda57c825d36
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:base-devel` - linux; amd64

```console
$ docker pull archlinux@sha256:9ab5aada7a50a0605f5ec839d8f8ea9213b64739cc9a0e4785d63f3b076eff28
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **312.1 MB (312099337 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb6052c21658a73a12c77864692192be6af83978c7c5a1a56529bc48c6231098`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.title=Arch Linux base-devel Image
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.version=20261220.0.641360
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.created=2026-12-20T00:09:15+00:00
# Tue, 22 Dec 2026 01:06:22 GMT
COPY /rootfs/ / # buildkit
# Tue, 22 Dec 2026 01:06:29 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261220.0.641360' /etc/os-release # buildkit
# Tue, 22 Dec 2026 01:06:29 GMT
ENV LANG=C.UTF-8
# Tue, 22 Dec 2026 01:06:29 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:b8e53f45f4956125c97c14a5ecc923f84acdbb46c735b1b1b0dbe1fe9e411a2a`  
		Last Modified: Tue, 22 Dec 2026 01:07:30 GMT  
		Size: 312.1 MB (312087777 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f29c61bd4eda4a9fdcca006ca4ff305697d881d94ef3eba22d2099505b9b7c6`  
		Last Modified: Tue, 22 Dec 2026 01:07:20 GMT  
		Size: 11.6 KB (11560 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:base-devel` - unknown; unknown

```console
$ docker pull archlinux@sha256:780a8fc07a5a6377c4ac8d2509ed8a0e4d84bf2ff684337b953b8e0c0a8a443e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.6 MB (14614056 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e04579e036ec88806a21db752f4d4b6ee7c20d1697cd4a6bcafff55764fbaf9`

```dockerfile
```

-	Layers:
	-	`sha256:5733092260f22960902843821ef7d23cc72d445fb223efb9b2d2183ce917cec5`  
		Last Modified: Tue, 22 Dec 2026 01:07:21 GMT  
		Size: 14.6 MB (14602345 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:996c8aefe11b3fc11ff6decb9323525f6f580e59972bd9d66085acfdbdf5f44a`  
		Last Modified: Tue, 22 Dec 2026 01:07:20 GMT  
		Size: 11.7 KB (11711 bytes)  
		MIME: application/vnd.in-toto+json

## `archlinux:base-devel-20261220.0.641360`

```console
$ docker pull archlinux@sha256:754e5935939a70ad97ee24578ecab61bd0d04575d9d6ad0a4063bda57c825d36
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:base-devel-20261220.0.641360` - linux; amd64

```console
$ docker pull archlinux@sha256:9ab5aada7a50a0605f5ec839d8f8ea9213b64739cc9a0e4785d63f3b076eff28
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **312.1 MB (312099337 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb6052c21658a73a12c77864692192be6af83978c7c5a1a56529bc48c6231098`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.title=Arch Linux base-devel Image
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.version=20261220.0.641360
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Tue, 22 Dec 2026 01:06:22 GMT
LABEL org.opencontainers.image.created=2026-12-20T00:09:15+00:00
# Tue, 22 Dec 2026 01:06:22 GMT
COPY /rootfs/ / # buildkit
# Tue, 22 Dec 2026 01:06:29 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261220.0.641360' /etc/os-release # buildkit
# Tue, 22 Dec 2026 01:06:29 GMT
ENV LANG=C.UTF-8
# Tue, 22 Dec 2026 01:06:29 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:b8e53f45f4956125c97c14a5ecc923f84acdbb46c735b1b1b0dbe1fe9e411a2a`  
		Last Modified: Tue, 22 Dec 2026 01:07:30 GMT  
		Size: 312.1 MB (312087777 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f29c61bd4eda4a9fdcca006ca4ff305697d881d94ef3eba22d2099505b9b7c6`  
		Last Modified: Tue, 22 Dec 2026 01:07:20 GMT  
		Size: 11.6 KB (11560 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:base-devel-20261220.0.641360` - unknown; unknown

```console
$ docker pull archlinux@sha256:780a8fc07a5a6377c4ac8d2509ed8a0e4d84bf2ff684337b953b8e0c0a8a443e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.6 MB (14614056 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e04579e036ec88806a21db752f4d4b6ee7c20d1697cd4a6bcafff55764fbaf9`

```dockerfile
```

-	Layers:
	-	`sha256:5733092260f22960902843821ef7d23cc72d445fb223efb9b2d2183ce917cec5`  
		Last Modified: Tue, 22 Dec 2026 01:07:21 GMT  
		Size: 14.6 MB (14602345 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:996c8aefe11b3fc11ff6decb9323525f6f580e59972bd9d66085acfdbdf5f44a`  
		Last Modified: Tue, 22 Dec 2026 01:07:20 GMT  
		Size: 11.7 KB (11711 bytes)  
		MIME: application/vnd.in-toto+json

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

## `archlinux:multilib-devel`

```console
$ docker pull archlinux@sha256:460c676051880e74da07be791250d8990de9d81a84debe8d8d4cf56e51c8904b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:multilib-devel` - linux; amd64

```console
$ docker pull archlinux@sha256:ab81c73f9bb78f9b3f19329c0855fa210e5e9c8179ca2b3c82e391a4f916b9ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **334.6 MB (334582841 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18bca153a944ab80a2e8511777ecaaef5ad1fa5800cbac40c35800be19d378cf`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.title=Arch Linux multilib-devel Image
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.version=20261220.0.641360
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.created=2026-12-20T00:09:15+00:00
# Tue, 22 Dec 2026 01:06:25 GMT
COPY /rootfs/ / # buildkit
# Tue, 22 Dec 2026 01:06:32 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261220.0.641360' /etc/os-release # buildkit
# Tue, 22 Dec 2026 01:06:32 GMT
ENV LANG=C.UTF-8
# Tue, 22 Dec 2026 01:06:32 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:5aa64b0f1a3ee2f2671384bda646aac133162acc79dfff95cfab5697d3315470`  
		Last Modified: Tue, 22 Dec 2026 01:07:28 GMT  
		Size: 334.6 MB (334570041 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a17ef9ad03431a76615e6661bd185ccfe160f162ca30dcd2505f40027dfc8ed`  
		Last Modified: Tue, 22 Dec 2026 01:07:21 GMT  
		Size: 12.8 KB (12800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:multilib-devel` - unknown; unknown

```console
$ docker pull archlinux@sha256:c63d569f3e5c01ace1d0a2248ea79dc989308c1c7ab939c7e3608145570b5160
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.9 MB (14887989 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b0271feb76d52bfefa894fb124a85b5d25813303c82e7030706074924ffc1e39`

```dockerfile
```

-	Layers:
	-	`sha256:01929b91255fd0f9a3dcd249b45da44f8bb69e955f6fd044d9ae55fa949d0c1f`  
		Last Modified: Tue, 22 Dec 2026 01:07:22 GMT  
		Size: 14.9 MB (14876221 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f34bb25255403bfe5806e30e1a5919f91ec96b1af11ecb59a4e35076ea212c92`  
		Last Modified: Tue, 22 Dec 2026 01:07:21 GMT  
		Size: 11.8 KB (11768 bytes)  
		MIME: application/vnd.in-toto+json

## `archlinux:multilib-devel-20261220.0.641360`

```console
$ docker pull archlinux@sha256:460c676051880e74da07be791250d8990de9d81a84debe8d8d4cf56e51c8904b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:multilib-devel-20261220.0.641360` - linux; amd64

```console
$ docker pull archlinux@sha256:ab81c73f9bb78f9b3f19329c0855fa210e5e9c8179ca2b3c82e391a4f916b9ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **334.6 MB (334582841 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18bca153a944ab80a2e8511777ecaaef5ad1fa5800cbac40c35800be19d378cf`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.title=Arch Linux multilib-devel Image
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.version=20261220.0.641360
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Tue, 22 Dec 2026 01:06:25 GMT
LABEL org.opencontainers.image.created=2026-12-20T00:09:15+00:00
# Tue, 22 Dec 2026 01:06:25 GMT
COPY /rootfs/ / # buildkit
# Tue, 22 Dec 2026 01:06:32 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261220.0.641360' /etc/os-release # buildkit
# Tue, 22 Dec 2026 01:06:32 GMT
ENV LANG=C.UTF-8
# Tue, 22 Dec 2026 01:06:32 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:5aa64b0f1a3ee2f2671384bda646aac133162acc79dfff95cfab5697d3315470`  
		Last Modified: Tue, 22 Dec 2026 01:07:28 GMT  
		Size: 334.6 MB (334570041 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a17ef9ad03431a76615e6661bd185ccfe160f162ca30dcd2505f40027dfc8ed`  
		Last Modified: Tue, 22 Dec 2026 01:07:21 GMT  
		Size: 12.8 KB (12800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:multilib-devel-20261220.0.641360` - unknown; unknown

```console
$ docker pull archlinux@sha256:c63d569f3e5c01ace1d0a2248ea79dc989308c1c7ab939c7e3608145570b5160
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.9 MB (14887989 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b0271feb76d52bfefa894fb124a85b5d25813303c82e7030706074924ffc1e39`

```dockerfile
```

-	Layers:
	-	`sha256:01929b91255fd0f9a3dcd249b45da44f8bb69e955f6fd044d9ae55fa949d0c1f`  
		Last Modified: Tue, 22 Dec 2026 01:07:22 GMT  
		Size: 14.9 MB (14876221 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f34bb25255403bfe5806e30e1a5919f91ec96b1af11ecb59a4e35076ea212c92`  
		Last Modified: Tue, 22 Dec 2026 01:07:21 GMT  
		Size: 11.8 KB (11768 bytes)  
		MIME: application/vnd.in-toto+json
