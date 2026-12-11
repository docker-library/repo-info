## `traefik:mimolette-windowsservercore-ltsc2022`

```console
$ docker pull traefik@sha256:4654da8d48c464b53a5effbefd2abf78ffe3788506f76d8bacfb95ce49ed305e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `traefik:mimolette-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull traefik@sha256:4430ea2273b902d4ea828d2208aa869cbc1074e6e606722e7788100d174194b2
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2312708845 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a98250292aae524cf9a7777a953ffd8cce56c6208c864ef6997de0377dd1ab79`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 00:35:03 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:52:03 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v2.11.66/traefik_v2.11.66_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Fri, 11 Dec 2026 00:52:05 GMT
EXPOSE 80
# Fri, 11 Dec 2026 00:52:05 GMT
ENTRYPOINT ["/traefik"]
# Fri, 11 Dec 2026 00:52:05 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.66 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:3cc21a1b754848d23f00aa65cb94ec34c9a5dc6028b3aada42039c824738d02f`  
		Last Modified: Tue, 14 Oct 2025 18:58:34 GMT  
		Size: 1.5 GB (1489019076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:781e36545d6f08e33a84789a6f358b9dfa4f7cef6f2a7b71e85cd631a86d24b6`  
		Last Modified: Thu, 10 Dec 2026 19:19:15 GMT  
		Size: 772.3 MB (772343815 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bf5792b8f92467f7c1346412e895eae6a03fd3389ce6e0d2ba6a7a1df84ebd7e`  
		Last Modified: Fri, 11 Dec 2026 00:37:06 GMT  
		Size: 1.3 KB (1323 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:09abdd1669ae172ecc94b20bec3817de3cbcc3b88a9d15b19e3f49e54c115100`  
		Last Modified: Fri, 11 Dec 2026 00:52:17 GMT  
		Size: 51.3 MB (51340692 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:256fc02985f69af6c689971d82a6b668f627a72218ca254e821161e32b994be0`  
		Last Modified: Fri, 11 Dec 2026 00:52:10 GMT  
		Size: 1.3 KB (1322 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9c6abac187f876bcce9390a0df49a0f1a81f2d7cffbad11c0f69714e6f1d04ae`  
		Last Modified: Fri, 11 Dec 2026 00:52:10 GMT  
		Size: 1.3 KB (1322 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:28b3d1d7a6ce6f9087daae1dc34f48b81e5eccc507252dd9f44c435d799c1d94`  
		Last Modified: Fri, 11 Dec 2026 00:52:10 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
