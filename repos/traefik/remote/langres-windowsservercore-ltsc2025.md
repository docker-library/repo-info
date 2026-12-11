## `traefik:langres-windowsservercore-ltsc2025`

```console
$ docker pull traefik@sha256:1490428a518efad0367a0049ab75b33813f4a5b1671a9b2fde175e6078193af6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `traefik:langres-windowsservercore-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull traefik@sha256:03f66472277afa87d53db68fa707d6e21e9977d63ba4f6712a025ecbd30a58e0
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2470213204 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d982f47c046574ff835f38ef2d399b61305f12df71947a4cbce3bf8b26318e21`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 00:35:08 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:35:26 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v3.7.22/traefik_v3.7.22_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Fri, 11 Dec 2026 00:35:27 GMT
EXPOSE 80
# Fri, 11 Dec 2026 00:35:27 GMT
ENTRYPOINT ["/traefik"]
# Fri, 11 Dec 2026 00:35:28 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.22 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:921b4c3dbc6bbbc202af864b0613fbeb89444735ce886bd860b6e9fbcb3958be`  
		Last Modified: Fri, 11 Dec 2026 00:35:32 GMT  
		Size: 1.3 KB (1329 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:358c811e2e0b487eb6587a730d9154f81d3a7298a2d5061a4ffc00cef3e35f72`  
		Last Modified: Fri, 11 Dec 2026 00:35:39 GMT  
		Size: 52.3 MB (52338807 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0f65391ea0bc3ed01871df5cdf2422170d8cf87082014eb040a7f4e0ff496bea`  
		Last Modified: Fri, 11 Dec 2026 00:35:32 GMT  
		Size: 1.3 KB (1288 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:774a356bafeef6bc37cd15d47e35b7dc84b1175ab2b99eac336d50eb1144d906`  
		Last Modified: Fri, 11 Dec 2026 00:35:32 GMT  
		Size: 1.3 KB (1285 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cbac8a5ac2e89c342783c7a3085d66c14b15127b45a3e9765ceb68e494b0bfc8`  
		Last Modified: Fri, 11 Dec 2026 00:35:32 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
