## `traefik:langres-windowsservercore-ltsc2025`

```console
$ docker pull traefik@sha256:6078c3a9f574bf47a7ef1965b91538e27316b4d4efcb27c487904c5833f08a6d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `traefik:langres-windowsservercore-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull traefik@sha256:ba3d2ab9d4406ef5d89fc579cb53488a068ee8b17e0b49c4eb3e42553ca37002
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2470356931 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1c8c6686c1285ba264a4cc51264718396900a5ae08e67266e40dc03c3ce8a03`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Thu, 17 Dec 2026 19:51:24 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Thu, 17 Dec 2026 19:52:46 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v3.7.23/traefik_v3.7.23_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Thu, 17 Dec 2026 19:52:47 GMT
EXPOSE 80
# Thu, 17 Dec 2026 19:52:49 GMT
ENTRYPOINT ["/traefik"]
# Thu, 17 Dec 2026 19:52:51 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.23 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:0938cf51b672b81c9804d1d5f0c57031c931f41b279270e84820c63642d6a3bd`  
		Last Modified: Tue, 10 Feb 2026 18:56:17 GMT  
		Size: 1.5 GB (1523059351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:afaa0cf733bbf0f56db97f47c2740231c9f99d7656a0032313ea07650747bc3d`  
		Last Modified: Thu, 10 Dec 2026 19:04:04 GMT  
		Size: 894.8 MB (894809857 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e1b0b853f188255d15485c3fcbd223a3424d41743c84aec4fcf083b03e15076f`  
		Last Modified: Thu, 17 Dec 2026 19:52:55 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5c9ffdfb6f04975921c64ddd737e71ea120a7fdb657caff38a5772f89f1ddbab`  
		Last Modified: Thu, 17 Dec 2026 19:53:21 GMT  
		Size: 52.5 MB (52482638 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:50ca0e70fd4be01ada9ed7a744997dfcd63b0971dab96a7e5b010f7906b5dd1d`  
		Last Modified: Thu, 17 Dec 2026 19:52:55 GMT  
		Size: 1.3 KB (1259 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:527b86dff7e3627570656b7eddee910de9f132e4a0b65db0485d26c09aa0c2b9`  
		Last Modified: Thu, 17 Dec 2026 19:52:55 GMT  
		Size: 1.3 KB (1257 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f1ac80d3ebd0ed8a4abed93a8cb6ac662626400640c61ecc0c3cf969e3aab612`  
		Last Modified: Thu, 17 Dec 2026 19:52:55 GMT  
		Size: 1.3 KB (1288 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
