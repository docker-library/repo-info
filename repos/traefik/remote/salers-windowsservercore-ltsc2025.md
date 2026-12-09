## `traefik:salers-windowsservercore-ltsc2025`

```console
$ docker pull traefik@sha256:c50e6b2b6c6df53b3d003fea2533fdaf031c6175f8004dd12c5e42ac1a5c9b01
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `traefik:salers-windowsservercore-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull traefik@sha256:5aceebaea9f103ca198dcc7054bffc03b6b4b0613bd4e49ec42f4f323a7759a0
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2478761757 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ef251d1a03f76e6e3b8d357b205556bda1cfb190405803315052cbca9002d850`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Sat, 05 Dec 2026 21:01:55 GMT
RUN Install update 10.0.26100.34029
# Tue, 08 Dec 2026 22:11:48 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:12:07 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v3.8.1/traefik_v3.8.1_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Tue, 08 Dec 2026 22:12:09 GMT
EXPOSE 80
# Tue, 08 Dec 2026 22:12:10 GMT
ENTRYPOINT ["/traefik"]
# Tue, 08 Dec 2026 22:12:11 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.1 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:44cb1cd9b77c9b7313312c26bbeb0260fdfa7454359a93f293805dd95171a035`  
		Last Modified: Tue, 08 Dec 2026 22:12:15 GMT  
		Size: 1.3 KB (1299 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dc2572eb30efb2e51c11755de0d62ab88ad204dd1e2244d25cf3969f4e8bd048`  
		Last Modified: Tue, 08 Dec 2026 22:12:24 GMT  
		Size: 61.2 MB (61200165 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bc2f7ab4fba9389239ddd1abc3b71e775ec6e1dbefc985de4384985738cb88ad`  
		Last Modified: Tue, 08 Dec 2026 22:12:15 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bfa82b7c8e7964ee55a06638f3b05406dceffa5b1845d49d601df5f611008aec`  
		Last Modified: Tue, 08 Dec 2026 22:12:15 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a4f317d5ce3225d6f6cbbba01f5efdc2c736908a53263f41658dfc45ad2bafbd`  
		Last Modified: Tue, 08 Dec 2026 22:12:16 GMT  
		Size: 1.3 KB (1284 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
