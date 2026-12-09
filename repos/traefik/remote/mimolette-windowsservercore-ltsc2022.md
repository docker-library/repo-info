## `traefik:mimolette-windowsservercore-ltsc2022`

```console
$ docker pull traefik@sha256:e200b0456b5099d08b08778fe45259baa1b822b68f828303d9890bc7a6bdc076
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `traefik:mimolette-windowsservercore-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull traefik@sha256:01aacac70163a901e581889cce2d8720a1edd8f0774a60e960a21c6253440592
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2312620525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:667006451fe943c4b0a7d69be9b499f7f3976838bbab4a48ddf975233229f71e`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Tue, 08 Dec 2026 22:03:41 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:12:19 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v2.11.65/traefik_v2.11.65_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Tue, 08 Dec 2026 22:12:20 GMT
EXPOSE 80
# Tue, 08 Dec 2026 22:12:20 GMT
ENTRYPOINT ["/traefik"]
# Tue, 08 Dec 2026 22:12:21 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.65 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:eb6f7a77df36f408c701153bdcd69b4cd7877b0d6d08e7348bb498fa0fc6b459`  
		Last Modified: Tue, 08 Dec 2026 22:12:31 GMT  
		Size: 51.3 MB (51337270 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:250731763d04df941b4c87b6aa4145cb8dcf70d6295244f33c760528a461836e`  
		Last Modified: Tue, 08 Dec 2026 22:12:25 GMT  
		Size: 1.3 KB (1289 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ae71d304719c61cb068b9548ad49f1c845a3ccf0d8086656de01490e9cc42ff9`  
		Last Modified: Tue, 08 Dec 2026 22:12:25 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f478c1d7028d4f74f31c2d38682793cf8be45b2fbc5005d0f11ac0bf61e5273d`  
		Last Modified: Tue, 08 Dec 2026 22:12:25 GMT  
		Size: 1.3 KB (1311 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
