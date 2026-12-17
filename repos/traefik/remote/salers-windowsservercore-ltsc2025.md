## `traefik:salers-windowsservercore-ltsc2025`

```console
$ docker pull traefik@sha256:23352e55507275069ffe016bff5bf320b29c9adfbf6b0290a96dc1a8727fad73
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `traefik:salers-windowsservercore-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull traefik@sha256:19373eb45ca76a716e1348e80bf6a01deb98c64e0beeb38be6a6290e9cf59c53
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2479452734 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a69b6fae73bf688b7df6763ebffad2077b0a00cddde0d4f8c1f86e17efe2c9b9`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Thu, 17 Dec 2026 19:50:45 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Thu, 17 Dec 2026 19:52:54 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v3.8.3/traefik_v3.8.3_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Thu, 17 Dec 2026 19:52:55 GMT
EXPOSE 80
# Thu, 17 Dec 2026 19:52:56 GMT
ENTRYPOINT ["/traefik"]
# Thu, 17 Dec 2026 19:52:57 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.3 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:70baabd2366b842b1e2b3e7ccc2dceb1fda299aebe5662e5188456067aea56d5`  
		Last Modified: Thu, 17 Dec 2026 19:53:13 GMT  
		Size: 1.3 KB (1349 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9c0c173ca66ca7b4c8e8bbc224b205cc0b2b9f52aa3b96130506ec9bfa6ef5a4`  
		Last Modified: Thu, 17 Dec 2026 19:53:21 GMT  
		Size: 61.6 MB (61578290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c9c844016a78c77b9e3bbe837fcfa8f920cc3fa93c241e5f11b9aabc69951177`  
		Last Modified: Thu, 17 Dec 2026 19:53:13 GMT  
		Size: 1.3 KB (1306 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4e055f1bf8d0407e2ba920867375424f34ac660b72f93c6d151e263005a97f80`  
		Last Modified: Thu, 17 Dec 2026 19:53:13 GMT  
		Size: 1.3 KB (1322 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4a620ba9a1b2dfa3e6c6dcc8ed75c2fe6a04d8d6643b9d629735f8f6a1bf83f3`  
		Last Modified: Thu, 17 Dec 2026 19:53:13 GMT  
		Size: 1.3 KB (1259 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
