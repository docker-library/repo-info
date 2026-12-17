## `traefik:mimolette-windowsservercore-ltsc2025`

```console
$ docker pull traefik@sha256:f27083d070d9fa9016a72a94d3d469f9f24fa1bfa211cc71ec83f849918dc303
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `traefik:mimolette-windowsservercore-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull traefik@sha256:b4e60a86506887bdf6076a1a36e8955bbe2eaa4fa2821d95347d7cecd4035c6e
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2469937002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3ff935c1704b39a5f1f4d20a59b73513a39b3c66eaa1860ef5564413ef7604e`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Thu, 17 Dec 2026 21:26:04 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Thu, 17 Dec 2026 21:28:35 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v2.11.67/traefik_v2.11.67_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Thu, 17 Dec 2026 21:28:36 GMT
EXPOSE 80
# Thu, 17 Dec 2026 21:28:37 GMT
ENTRYPOINT ["/traefik"]
# Thu, 17 Dec 2026 21:28:38 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.67 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:245945c9bce5f3a95d328496364d9c7a275ae127d7fa9c5b7b279871fc3ab8bd`  
		Last Modified: Thu, 17 Dec 2026 21:28:44 GMT  
		Size: 1.3 KB (1289 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:60789ccc1034b1a92d54816072ae902e7772ea47867796c8583764136fdd1d4a`  
		Last Modified: Thu, 17 Dec 2026 21:29:07 GMT  
		Size: 52.1 MB (52062624 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d8641ad13c982a1acf680fb4f8e07c56000653f03fcd69220ec6a6d448481564`  
		Last Modified: Thu, 17 Dec 2026 21:28:44 GMT  
		Size: 1.3 KB (1301 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:300ce2339f4bac22c3d7ecd3d185b75c9065c9b5e8808cd34a659c52eb29a579`  
		Last Modified: Thu, 17 Dec 2026 21:28:44 GMT  
		Size: 1.3 KB (1278 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:43596e434522f26313aacf2a5e0721d5c229251f2dcacd29694563e9d08b9518`  
		Last Modified: Thu, 17 Dec 2026 21:28:44 GMT  
		Size: 1.3 KB (1302 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
