## `traefik:salers-windowsservercore-ltsc2022`

```console
$ docker pull traefik@sha256:53b2dbd7473351a4186dc9fa5ff2e313b5aabe5f917dcc982e64bb10740e11ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `traefik:salers-windowsservercore-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull traefik@sha256:a5ac7525fde8fe8dc9162f58db3d61bb8ce621e47722731cd63ea383e1968189
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2322475007 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dfad302948314d17f52ce843ece9eb0b6157db0d060cc966842a7ea68527a744`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Tue, 08 Dec 2026 22:03:41 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:11:02 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v3.8.1/traefik_v3.8.1_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Tue, 08 Dec 2026 22:11:03 GMT
EXPOSE 80
# Tue, 08 Dec 2026 22:11:04 GMT
ENTRYPOINT ["/traefik"]
# Tue, 08 Dec 2026 22:11:04 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.1 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:655dcf0669aa4150f9ec604aaefa8753dea5f534103c1c794ed5bf58e35ec30a`  
		Last Modified: Tue, 08 Dec 2026 22:04:41 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7aad431fdf4df42af9704185e7c3cced6a1c0218bac8302c173481f9a2b798ce`  
		Last Modified: Tue, 08 Dec 2026 22:11:15 GMT  
		Size: 61.2 MB (61191740 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9b846f25f95ab65739cd73b8e648e0c9a92af580c7121fbb59992157bfbf7788`  
		Last Modified: Tue, 08 Dec 2026 22:11:08 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1c41cff534be35a586e509d188cb35869aadf0644956e7c03056f45589623a04`  
		Last Modified: Tue, 08 Dec 2026 22:11:08 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:370732716cd73194ce130190bd9674f08d783ba2b507b6456b11c7aa05300dc7`  
		Last Modified: Tue, 08 Dec 2026 22:11:08 GMT  
		Size: 1.3 KB (1289 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
