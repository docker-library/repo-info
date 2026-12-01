## `archlinux:multilib-devel-20261129.0.632636`

```console
$ docker pull archlinux@sha256:25c6de412be06738e69a5348aa55b2dd39db11974b947a094e158be9118c3870
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `archlinux:multilib-devel-20261129.0.632636` - linux; amd64

```console
$ docker pull archlinux@sha256:b00b01cce1a4b37e190370fe0c8bed6804008f0300a04b585e85497a67dd85fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **335.1 MB (335105844 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d0ddb11b22a8c9e534affc7da410525b4c0977b01b7c5ffe85e910b34949041`
-	Default Command: `["\/usr\/bin\/bash"]`

```dockerfile
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.title=Arch Linux multilib-devel Image
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.description=Official containerd image of Arch Linux, a simple, lightweight Linux distribution aimed for flexibility.
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.authors=Santiago Torres-Arias <santiago@archlinux.org> (@SantiagoTorres), Christian Rebischke <Chris.Rebischke@archlinux.org> (@shibumi), Justin Kromlinger <hashworks@archlinux.org> (@hashworks)
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.url=https://gitlab.archlinux.org/archlinux/archlinux-docker/-/blob/master/README.md
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.documentation=https://wiki.archlinux.org/title/Docker#Arch_Linux
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.source=https://gitlab.archlinux.org/archlinux/archlinux-docker
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.licenses=GPL-3.0-or-later
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.version=20261129.0.632636
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.revision=d9f7a01562208910488140c54ffe402c3e7a231e
# Mon, 30 Nov 2026 20:18:24 GMT
LABEL org.opencontainers.image.created=2026-11-29T00:09:11+00:00
# Mon, 30 Nov 2026 20:18:24 GMT
COPY /rootfs/ / # buildkit
# Mon, 30 Nov 2026 20:18:32 GMT
RUN ldconfig &&     sed -i '/BUILD_ID/a VERSION_ID=20261129.0.632636' /etc/os-release # buildkit
# Mon, 30 Nov 2026 20:18:32 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 20:18:32 GMT
CMD ["/usr/bin/bash"]
```

-	Layers:
	-	`sha256:7e76e9c1ff6c391a655175aaf966135785bd297254f834da957622aaa49a5857`  
		Last Modified: Mon, 30 Nov 2026 20:19:29 GMT  
		Size: 335.1 MB (335093069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71f77982107d4297e5a85c2028da6f48a4fa9643959cc83c97ed460896e18b18`  
		Last Modified: Mon, 30 Nov 2026 20:19:23 GMT  
		Size: 12.8 KB (12775 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `archlinux:multilib-devel-20261129.0.632636` - unknown; unknown

```console
$ docker pull archlinux@sha256:e03abbe78dd0f328aa695628c301aad2ee1aa18600459cd5858aa506611f5993
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.8 MB (14845637 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:abf71c92a1fc7080ba07fc86d1c9b993153fc403c30d4a0f564da41b0d6df9b6`

```dockerfile
```

-	Layers:
	-	`sha256:762b804db27cc69d77e6993bafd2bf5746d918ae986fdd3e15594f38e2f8b942`  
		Last Modified: Mon, 30 Nov 2026 20:19:24 GMT  
		Size: 14.8 MB (14833869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:75cbcd26754f8cdc2a34ca0455b64dbdd12235b4ea2fc0e19638f256650d2edb`  
		Last Modified: Mon, 30 Nov 2026 20:19:23 GMT  
		Size: 11.8 KB (11768 bytes)  
		MIME: application/vnd.in-toto+json
