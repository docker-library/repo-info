## `traefik:mimolette-windowsservercore-ltsc2025`

```console
$ docker pull traefik@sha256:5c9de45d8f291f78c40d8b2f1b88913e1dfe0ac8fedc552177b1c7f6ee4c3813
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `traefik:mimolette-windowsservercore-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull traefik@sha256:bb6506d8548dbd4dbe4dc09ee3884414f6b62a6ff5e928e4985d6c95b762c783
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2468917950 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04ca441d43e473c1809bc4f1c26365453f87550d7218ff205f92690d011e5363`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Sat, 05 Dec 2026 21:01:55 GMT
RUN Install update 10.0.26100.34029
# Thu, 10 Dec 2026 19:58:18 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Thu, 10 Dec 2026 20:00:11 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v2.11.66/traefik_v2.11.66_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Thu, 10 Dec 2026 20:00:12 GMT
EXPOSE 80
# Thu, 10 Dec 2026 20:00:13 GMT
ENTRYPOINT ["/traefik"]
# Thu, 10 Dec 2026 20:00:15 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.66 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:0938cf51b672b81c9804d1d5f0c57031c931f41b279270e84820c63642d6a3bd`  
		Last Modified: Tue, 10 Feb 2026 18:56:17 GMT  
		Size: 1.5 GB (1523059351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e16d773b740479fd6c8a2c9f30ce11d52ad7f5584944894ef1df8e0a8d978c71`  
		Last Modified: Tue, 08 Dec 2026 18:59:56 GMT  
		Size: 894.5 MB (894497090 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7cbfdfe5577ffadb38fb2b7031228e93ff76bb71b20408e88adc95006e83b229`  
		Last Modified: Thu, 10 Dec 2026 20:00:20 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bdabd2ca984a0137556da9501f5cc8abd57360837a6b5863c8c82189049f8b63`  
		Last Modified: Thu, 10 Dec 2026 20:00:26 GMT  
		Size: 51.4 MB (51356387 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2419ae5840f03a71b31f9930ecd591820620d24d353529a7282059ba387cb132`  
		Last Modified: Thu, 10 Dec 2026 20:00:19 GMT  
		Size: 1.3 KB (1285 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e2311ddf50c43b2977cab4068640ebd87f83136af864b538c88d348b9d895a95`  
		Last Modified: Thu, 10 Dec 2026 20:00:19 GMT  
		Size: 1.3 KB (1260 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f49d3b1c34f8e87940444454abf891f832906606fe1737e726a736857914e056`  
		Last Modified: Thu, 10 Dec 2026 20:00:19 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
