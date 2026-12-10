## `traefik:langres-windowsservercore-ltsc2025`

```console
$ docker pull traefik@sha256:d1b83ec1879715585b2604e2815295da21fd016f2ed669cb85b49830e863b589
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `traefik:langres-windowsservercore-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull traefik@sha256:38ff192318b6e171eec5837fa8589e2881262d06be9cb40f4a2e5c965504e1bd
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2469904067 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f07079db16ab0ee142c2aaf19f63c173ad12a3ae7a554da3bc54d4517c184033`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Sat, 05 Dec 2026 21:01:55 GMT
RUN Install update 10.0.26100.34029
# Thu, 10 Dec 2026 19:50:25 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Thu, 10 Dec 2026 19:52:12 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v3.7.22/traefik_v3.7.22_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Thu, 10 Dec 2026 19:52:13 GMT
EXPOSE 80
# Thu, 10 Dec 2026 19:52:14 GMT
ENTRYPOINT ["/traefik"]
# Thu, 10 Dec 2026 19:52:15 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.22 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:84af47d52a8f57a7b7f0caff61456c3ffc949c8d629c8d48ecca28a361e53b88`  
		Last Modified: Thu, 10 Dec 2026 19:52:23 GMT  
		Size: 1.3 KB (1284 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:301da83043dc06ff97308e10443e8f5b310c470748f5905dee73f08aeee2e34e`  
		Last Modified: Thu, 10 Dec 2026 19:52:30 GMT  
		Size: 52.3 MB (52342477 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f89b544cdab403ae49913cda364710970d37de6d3ccba92148c3d737503d3c56`  
		Last Modified: Thu, 10 Dec 2026 19:52:23 GMT  
		Size: 1.3 KB (1284 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:069bf549e0e8a8bee4dab5c5cfbc471706bcfc44364fa31eebcf0de2521724e2`  
		Last Modified: Thu, 10 Dec 2026 19:52:23 GMT  
		Size: 1.3 KB (1285 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d6acf34028921e84840e60862ccc1f05f2675573e621ee2e7ab002d18dac6c80`  
		Last Modified: Thu, 10 Dec 2026 19:52:23 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
