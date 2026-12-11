## `traefik:mimolette-windowsservercore-ltsc2025`

```console
$ docker pull traefik@sha256:2cdb976572872d677f910642d29de4e6de2f5a23632ad31b825db6428f736896
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `traefik:mimolette-windowsservercore-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull traefik@sha256:8ca717f1a9dd57e3e2be8acd07ccd356e05ddf704330dec5b47d848aaa033386
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2469214509 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:17ce0e56f90d5a375fad30ac8128e32246ddbce78e1f193c39aefe06d91e92e2`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 00:35:23 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:35:39 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v2.11.66/traefik_v2.11.66_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Fri, 11 Dec 2026 00:35:40 GMT
EXPOSE 80
# Fri, 11 Dec 2026 00:35:40 GMT
ENTRYPOINT ["/traefik"]
# Fri, 11 Dec 2026 00:35:41 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.66 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:1162c5669f8e44c8552ba2e09a176465a0e1720cf81c257907046d1c499d3409`  
		Last Modified: Fri, 11 Dec 2026 00:35:45 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bc3d68877c05d2266baa5613614ab284e43070d81d68e20eb2e08c0c1e0a8b23`  
		Last Modified: Fri, 11 Dec 2026 00:35:52 GMT  
		Size: 51.3 MB (51340160 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e9c9d031cc61cc9b12baf26fa6af2dc5a8f2570a81867e27ab75109da3dc4fbd`  
		Last Modified: Fri, 11 Dec 2026 00:35:45 GMT  
		Size: 1.3 KB (1300 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:092936452293580459f9ba927bfd3c953e61e216b65af21ef7013048f441db43`  
		Last Modified: Fri, 11 Dec 2026 00:35:45 GMT  
		Size: 1.3 KB (1286 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1ab8a1604ea47234ed677b3d78614ca23027b794c146cedc3e0139247bdf61d9`  
		Last Modified: Fri, 11 Dec 2026 00:35:45 GMT  
		Size: 1.3 KB (1263 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
