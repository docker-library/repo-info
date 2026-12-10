## `traefik:mimolette-windowsservercore-ltsc2022`

```console
$ docker pull traefik@sha256:ac85182eeed87677f8b56a3b632c4de01282267bf2f881c5090f4ee5f37292b5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `traefik:mimolette-windowsservercore-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull traefik@sha256:266c3f6527150fdabd5fc0d9319824996703fa894c1f305bdf48794b3e8f8922
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2312625746 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cbe817d9e2fb07f9d2fd5c933bf8c4d5caca95d2729b78a3db750abf6843b3ad`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Thu, 10 Dec 2026 19:58:12 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Thu, 10 Dec 2026 20:00:10 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v2.11.66/traefik_v2.11.66_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Thu, 10 Dec 2026 20:00:11 GMT
EXPOSE 80
# Thu, 10 Dec 2026 20:00:14 GMT
ENTRYPOINT ["/traefik"]
# Thu, 10 Dec 2026 20:00:14 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.66 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:3cc21a1b754848d23f00aa65cb94ec34c9a5dc6028b3aada42039c824738d02f`  
		Last Modified: Tue, 14 Oct 2025 18:58:34 GMT  
		Size: 1.5 GB (1489019076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:59e1b28cb235d4a139933672e8845aaf1a3eb04e08fee3883654c068e747aff4`  
		Last Modified: Tue, 08 Dec 2026 18:20:08 GMT  
		Size: 772.3 MB (772258968 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:255709eb897cac6068b1000c1fbd70b17e3edd518ef5416b2063ede5c549529c`  
		Last Modified: Thu, 10 Dec 2026 20:00:24 GMT  
		Size: 1.3 KB (1307 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4bfde8736600df7e6f3b8208425b3e725ad2e096dbb7b86db9dca4585533ea4b`  
		Last Modified: Thu, 10 Dec 2026 20:01:11 GMT  
		Size: 51.3 MB (51342465 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a698274d2cab873d7cc0b89b7502c63afc5e4181f3270abdebc5faeef28b4e09`  
		Last Modified: Thu, 10 Dec 2026 20:00:24 GMT  
		Size: 1.3 KB (1318 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ee163312e761b2de87a6ed7c23d0436852db2ea57308b6d97a699a6710678770`  
		Last Modified: Thu, 10 Dec 2026 20:00:25 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6e0fa691d557845d5e3f4987c4ddd17daa8cd238ba8a7568222e81f5454982ae`  
		Last Modified: Thu, 10 Dec 2026 20:00:24 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
