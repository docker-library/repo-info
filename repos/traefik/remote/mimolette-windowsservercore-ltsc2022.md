## `traefik:mimolette-windowsservercore-ltsc2022`

```console
$ docker pull traefik@sha256:74c99a7803ad1440d7e5d26872830f5050ac735486ba528cd7124bd389c647bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `traefik:mimolette-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull traefik@sha256:5fedb9c83e0f2cd64279b4ae4b45186e0f6860e6610f507ff376048ad00a4a6e
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2313408869 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4217bf023f06d03b5ecd26550cac258b6217c812b3a3ec9a645825c4f9d5f508`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Thu, 17 Dec 2026 20:00:26 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Thu, 17 Dec 2026 20:02:31 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v2.11.67/traefik_v2.11.67_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Thu, 17 Dec 2026 20:02:33 GMT
EXPOSE 80
# Thu, 17 Dec 2026 20:02:35 GMT
ENTRYPOINT ["/traefik"]
# Thu, 17 Dec 2026 20:02:36 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.67 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:70e7d58444aba6898768f5eb1950ad71e61450a3bf34a2bdadd24797be47c282`  
		Last Modified: Thu, 17 Dec 2026 20:02:41 GMT  
		Size: 1.3 KB (1318 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ea73c8fcd1bed677758906764bb5f6c154ef7c14d86f012ddfe3cbe465800e54`  
		Last Modified: Thu, 17 Dec 2026 20:03:29 GMT  
		Size: 52.0 MB (52040673 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7ae0f8dd5c2e97090d2cf9e6ac7f0aa0af47c0a0a625f5a461f4f6077350759c`  
		Last Modified: Thu, 17 Dec 2026 20:02:41 GMT  
		Size: 1.3 KB (1328 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:398728133bd40a315dab39405ef0e8de33f3f45f7a56f6634f78057a0e3b5336`  
		Last Modified: Thu, 17 Dec 2026 20:02:41 GMT  
		Size: 1.3 KB (1328 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b50c67ea111c3866e2b9948039d64abf2ef1998518e55aeb06be5ca796a8c579`  
		Last Modified: Thu, 17 Dec 2026 20:02:41 GMT  
		Size: 1.3 KB (1331 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
