## `traefik:salers-windowsservercore-ltsc2022`

```console
$ docker pull traefik@sha256:d30a7907d9a52358abcdb8b75f90d05dc36944b2a0d1740347628e11b9846243
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `traefik:salers-windowsservercore-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull traefik@sha256:a3c9a44c783924c0eb060a647b5559206444c1985f93f38997a6e8cf772cf3ab
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2322784921 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:83f36814a2b4e548f8292de553569a560638779fc8b697053dabffad72c646bc`
-	Entrypoint: `["\/traefik"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Thu, 10 Dec 2026 19:49:18 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Thu, 10 Dec 2026 19:51:24 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/traefik/traefik/releases/download/v3.8.2/traefik_v3.8.2_windows_amd64.zip"         -OutFile "/traefik.zip";     Expand-Archive -Path "/traefik.zip" -DestinationPath "/" -Force;     Remove-Item "/traefik.zip" -Force
# Thu, 10 Dec 2026 19:51:25 GMT
EXPOSE 80
# Thu, 10 Dec 2026 19:51:27 GMT
ENTRYPOINT ["/traefik"]
# Thu, 10 Dec 2026 19:51:29 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.2 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:885d1bf7b6d2419b2139dfc6700c179e54459b9389730add5b409ede26467da8`  
		Last Modified: Thu, 10 Dec 2026 19:51:33 GMT  
		Size: 1.3 KB (1314 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:be2736a4e067c9c809afaaa5325a597d1bd6271796c88d5bd10f33a34364c088`  
		Last Modified: Thu, 10 Dec 2026 19:52:24 GMT  
		Size: 61.5 MB (61501639 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ab7b7ee83d4fc15da3039d23df725b2ffce912055fe393c85bb101e46255465a`  
		Last Modified: Thu, 10 Dec 2026 19:51:33 GMT  
		Size: 1.3 KB (1303 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:32169b9e5f46867c86eac30e4aece3a8851e83a0a20a9d3c7de38e669f489a8c`  
		Last Modified: Thu, 10 Dec 2026 19:51:33 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1a7f627bf410af11a21d7704e7f170fdbd541c56b8e553d872a06aaefd9a8629`  
		Last Modified: Thu, 10 Dec 2026 19:51:33 GMT  
		Size: 1.3 KB (1326 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
