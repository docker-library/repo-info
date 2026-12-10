## `traefik:salers-windowsservercore-ltsc2025`

```console
$ docker pull traefik@sha256:c5448d32e2e25ee56ebcb903e18985239ba2f9fe2d52976633c10434f2d94636
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `traefik:salers-windowsservercore-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull traefik@sha256:847e9a0a64f7aa5440f92af022de3767428cdc5a28d0cf6d6cfe1c52cb9edaa0
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2479075011 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9851b6b4b12dbe55d6289c6a3d13eb1b400ef990dd97d310bca0703dff06ae7`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Sat, 05 Dec 2026 21:01:55 GMT
RUN Install update 10.0.26100.34029
# Thu, 10 Dec 2026 19:48:33 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Thu, 10 Dec 2026 19:50:50 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v3.8.2/traefik_v3.8.2_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Thu, 10 Dec 2026 19:50:51 GMT
EXPOSE 80
# Thu, 10 Dec 2026 19:50:51 GMT
ENTRYPOINT ["/traefik"]
# Thu, 10 Dec 2026 19:50:52 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.2 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:970f809a18d60b299d52b95b5b2f91fa87088e843e25a9475ab706e197df386b`  
		Last Modified: Thu, 10 Dec 2026 19:51:01 GMT  
		Size: 1.3 KB (1282 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c4eaf05ba6457600152cc4ae570cf2eb7fbca51e36090d13aa9b07b70170306b`  
		Last Modified: Thu, 10 Dec 2026 19:51:09 GMT  
		Size: 61.5 MB (61513481 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c39166886bdf0a4d5208ed77cc559bf9b1c7a4da31e5b5f005ae271fab11f217`  
		Last Modified: Thu, 10 Dec 2026 19:51:01 GMT  
		Size: 1.3 KB (1259 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a747ff12a8332d38ff626e3c1b367aed1021e7c158126ab8198bfacb33767930`  
		Last Modified: Thu, 10 Dec 2026 19:51:01 GMT  
		Size: 1.3 KB (1286 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:80ef3b6fbe3957c9efa904e0d20336dd31c76b43523c064275f53391acfe8a24`  
		Last Modified: Thu, 10 Dec 2026 19:51:01 GMT  
		Size: 1.3 KB (1262 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
