## `traefik:salers-windowsservercore-ltsc2025`

```console
$ docker pull traefik@sha256:c94dc1ffd6ee54f3aa4d223e2f5b516e494a6102ddc8e87544de1eedb7bc83f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.33828; amd64

### `traefik:salers-windowsservercore-ltsc2025` - windows version 10.0.26100.33828; amd64

```console
$ docker pull traefik@sha256:19bc09fbde8289eca07347226ceca8f857ea3e5a16b94e50ec46cee4769b6b5d
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2468313562 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:631846e0e459ef4245754bd807247b672102e44dd28b7a071da281bd557243eb`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 11 Nov 2026 23:09:50 GMT
RUN Install update 10.0.26100.33828
# Mon, 07 Dec 2026 19:40:35 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Mon, 07 Dec 2026 19:42:35 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v3.8.1/traefik_v3.8.1_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Mon, 07 Dec 2026 19:42:37 GMT
EXPOSE 80
# Mon, 07 Dec 2026 19:42:38 GMT
ENTRYPOINT ["/traefik"]
# Mon, 07 Dec 2026 19:42:39 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.1 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:0938cf51b672b81c9804d1d5f0c57031c931f41b279270e84820c63642d6a3bd`  
		Last Modified: Tue, 10 Feb 2026 18:56:17 GMT  
		Size: 1.5 GB (1523059351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9defc15cca887258ad49b1f75aa00c54b7a6a070717bc0cd09bcae97046b4b3c`  
		Last Modified: Fri, 13 Nov 2026 18:53:03 GMT  
		Size: 884.0 MB (884008369 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:579699a79ebc296affdb498f4b5f143379d4d1a48d2bfc2e777c5b7924a3bd82`  
		Last Modified: Mon, 07 Dec 2026 19:42:48 GMT  
		Size: 1.3 KB (1282 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:44e7de271f549406fb90458dfff7210d68e1648b3d5946d2a6f307c515072def`  
		Last Modified: Mon, 07 Dec 2026 19:42:56 GMT  
		Size: 61.2 MB (61240728 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8a6f8d7fd6400480e0623896afc00c25d6657db434a1b5abaac629975e83dfe3`  
		Last Modified: Mon, 07 Dec 2026 19:42:48 GMT  
		Size: 1.3 KB (1285 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ca0c304718784eb5144faccd4e841968718020c56640fb36a8eeaf46ac1d51ca`  
		Last Modified: Mon, 07 Dec 2026 19:42:48 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:919486f1d5fa9544e6a1ecb175d74fbbc8a01de4d0105661f448f77fe0fae14d`  
		Last Modified: Mon, 07 Dec 2026 19:42:48 GMT  
		Size: 1.3 KB (1260 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
