## `traefik:langres-windowsservercore-ltsc2025`

```console
$ docker pull traefik@sha256:71754f1f2f28c954eb78f2cf47ebea618db0013d93d2e0954cb75a5aca54dc4e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `traefik:langres-windowsservercore-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull traefik@sha256:8aa634d5c50fd0618a4f87c6fa4841e093b1ba50e623b9f485807e75b3479f2d
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2469879316 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:913567bb458dd061a8d24fba3e0723c6ba03ae21ec8d2714fcb30c8bc43c3076`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Sat, 05 Dec 2026 21:01:55 GMT
RUN Install update 10.0.26100.34029
# Tue, 08 Dec 2026 22:11:45 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:12:01 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v3.7.21/traefik_v3.7.21_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Tue, 08 Dec 2026 22:12:02 GMT
EXPOSE 80
# Tue, 08 Dec 2026 22:12:03 GMT
ENTRYPOINT ["/traefik"]
# Tue, 08 Dec 2026 22:12:03 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.21 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:193077a3fdb37136eb8e64455b2c0991736382f6764c4aab5117a0ad390ffceb`  
		Last Modified: Tue, 08 Dec 2026 22:12:08 GMT  
		Size: 1.3 KB (1279 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1486bc6ec01ced1c77690964ba21f1bf99fdfd7c274711bafc9597774a6b626f`  
		Last Modified: Tue, 08 Dec 2026 22:12:14 GMT  
		Size: 52.3 MB (52317742 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:73dfba61e7a8f13d96ebc7b9752d78079be8dc48db5dfc5aeaa771663379f560`  
		Last Modified: Tue, 08 Dec 2026 22:12:08 GMT  
		Size: 1.3 KB (1311 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7c2fb46bd74395d2c96edbafd32c0fd84c0bbe6da31923e57ef3ca3e8bbaf696`  
		Last Modified: Tue, 08 Dec 2026 22:12:08 GMT  
		Size: 1.3 KB (1258 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4391401e2be4e4db42484105c62c0626d64f2c22cb59769c98b12a06abff11d5`  
		Last Modified: Tue, 08 Dec 2026 22:12:08 GMT  
		Size: 1.3 KB (1285 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
