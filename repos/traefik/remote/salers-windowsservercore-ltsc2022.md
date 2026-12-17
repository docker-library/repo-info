## `traefik:salers-windowsservercore-ltsc2022`

```console
$ docker pull traefik@sha256:1e622a8dc48566657ac298a4a9f94772071229cace88e4515586bf376e8bf6af
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `traefik:salers-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull traefik@sha256:b9e425252f5d95e1aa8a2cacee3963553308b86f4c4ea0119715c19ac41c1736
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2322916706 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2871eddba58f686262f6f34b7dd9b8ed41f1f8940ad20adc5956659cdfef9739`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Thu, 17 Dec 2026 19:51:09 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Thu, 17 Dec 2026 19:53:29 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v3.8.3/traefik_v3.8.3_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Thu, 17 Dec 2026 19:53:31 GMT
EXPOSE 80
# Thu, 17 Dec 2026 19:53:34 GMT
ENTRYPOINT ["/traefik"]
# Thu, 17 Dec 2026 19:53:35 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.3 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:b442c51ab3cb8f0fc70dedb143f0861534e515851ad0f582d21fafdcd74f1e84`  
		Last Modified: Thu, 17 Dec 2026 19:53:40 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b1d44cdb86062451a89ccdfb660facd8d02afe0d0a03a15e3a601c176fe747ae`  
		Last Modified: Thu, 17 Dec 2026 19:54:33 GMT  
		Size: 61.5 MB (61548567 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3ff1dbd878e64908b1a0589a980644896d91114a2d5b8d23ca6539428f9eea52`  
		Last Modified: Thu, 17 Dec 2026 19:53:40 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c56e60a8edbf3fc84242fa65d782781452038afcd428b2aea20bd034a801fdb6`  
		Last Modified: Thu, 17 Dec 2026 19:53:40 GMT  
		Size: 1.3 KB (1316 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:af68e8c77b9ca885e94dea803cd4110d8e7017ac92b6965192e510f4ecd83dfc`  
		Last Modified: Thu, 17 Dec 2026 19:53:40 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
