## `traefik:langres-windowsservercore-ltsc2022`

```console
$ docker pull traefik@sha256:1816634ac71b6da0f98e95a1614ad5685352418a1fb44891a5273878264d2149
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `traefik:langres-windowsservercore-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull traefik@sha256:04766232499b001fa2668adf43b3063f932e831d7e2882804af9a0ef58759ccb
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2313614562 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb2ed7950550e04fb35f1ab70147c624f6d31aae38c6a2c7bb67fcdaef3e0596`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Thu, 10 Dec 2026 19:49:40 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Thu, 10 Dec 2026 19:51:24 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v3.7.22/traefik_v3.7.22_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Thu, 10 Dec 2026 19:51:25 GMT
EXPOSE 80
# Thu, 10 Dec 2026 19:51:27 GMT
ENTRYPOINT ["/traefik"]
# Thu, 10 Dec 2026 19:51:28 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.22 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:53d71fbe252e7cd8945256df332ac0dfbbd4f6a4d8551415fce4ffec2cf56e4b`  
		Last Modified: Thu, 10 Dec 2026 19:51:37 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:88c7662c0e46b5f399148cac01d4a39d813de82e66f11f2522609624a88a3349`  
		Last Modified: Thu, 10 Dec 2026 19:52:16 GMT  
		Size: 52.3 MB (52331282 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:55d13eca0a69a8873edb6864b73bf09632b57b8141839ef269da208b172b5c81`  
		Last Modified: Thu, 10 Dec 2026 19:51:37 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5bf1a95867b3a225b1a38c6021e4dfa2dc5d013d032dc94ab7937d67c57460ca`  
		Last Modified: Thu, 10 Dec 2026 19:51:37 GMT  
		Size: 1.3 KB (1329 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9fc009b4fb7c7516d1b457d73f8de61dd52bcd661f28c1633ec6779d6f7c55c1`  
		Last Modified: Thu, 10 Dec 2026 19:51:37 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
