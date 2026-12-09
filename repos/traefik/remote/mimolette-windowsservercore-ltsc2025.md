## `traefik:mimolette-windowsservercore-ltsc2025`

```console
$ docker pull traefik@sha256:9dabc42b4fca111de0723de6cedb8317620ad46e225209613a5b2711cdd073b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `traefik:mimolette-windowsservercore-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull traefik@sha256:c04a08210a6be1369bc59f0b503ca766428a7a59248ca5b1b91fa848c2b88b63
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2468906421 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab708889f3802091ce1adf44d245d4d96e6940eddde619734a59cb5fcadad45e`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Sat, 05 Dec 2026 21:01:55 GMT
RUN Install update 10.0.26100.34029
# Tue, 08 Dec 2026 22:11:37 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:11:59 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v2.11.65/traefik_v2.11.65_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Tue, 08 Dec 2026 22:12:00 GMT
EXPOSE 80
# Tue, 08 Dec 2026 22:12:01 GMT
ENTRYPOINT ["/traefik"]
# Tue, 08 Dec 2026 22:12:02 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.65 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:d44de9d3bf3ce82cfef43d249db131a999fade0358987de3d0d6ce8383b990c9`  
		Last Modified: Tue, 08 Dec 2026 22:12:06 GMT  
		Size: 1.3 KB (1285 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:024fbabea6498cfe5afb87f847f14f6c822d0d303f3086bcf39a1df6856db633`  
		Last Modified: Tue, 08 Dec 2026 22:12:13 GMT  
		Size: 51.3 MB (51344837 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f1da62de62894e06da0df5c4f6edc2fb00a4c9b9683d804922e23b533371c47c`  
		Last Modified: Tue, 08 Dec 2026 22:12:06 GMT  
		Size: 1.3 KB (1301 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7af16fa4f0cd04d744feb02988a5177b8ccdcf815178d448dc18f77db3e04d44`  
		Last Modified: Tue, 08 Dec 2026 22:12:06 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:302abad122c49207a49a48203f330fb9d05f19e28426ffbfe880b6312a6820e6`  
		Last Modified: Tue, 08 Dec 2026 22:12:06 GMT  
		Size: 1.3 KB (1261 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
