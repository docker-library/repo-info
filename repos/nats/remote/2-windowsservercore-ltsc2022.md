## `nats:2-windowsservercore-ltsc2022`

```console
$ docker pull nats@sha256:4f31d7f4b5fe3b3ca3288669291295c0c8df936de9aa9d869984fc02ac444f55
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:2-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull nats@sha256:77058bb652733f2c91f1ddcd8f777fb0e9e478d57b79d764678333b41a5627b8
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2269661867 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48f329c955e5be6979a86255718141920d47b0267c0d89dca2c79fb62fe2039c`
-	Entrypoint: `["C:\\nats-server.exe"]`
-	Default Command: `["--config","nats-server.conf"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 00:48:58 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Fri, 11 Dec 2026 00:48:59 GMT
ENV NATS_DOCKERIZED=1
# Fri, 11 Dec 2026 00:49:00 GMT
ENV NATS_SERVER=2.15.3
# Fri, 11 Dec 2026 00:49:02 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.3
# Fri, 11 Dec 2026 00:49:04 GMT
ENV NATS_SERVER_DOWNLOAD=https://github.com/nats-io/nats-server/releases/download/v2.15.3/nats-server-v2.15.3-windows-amd64.zip
# Fri, 11 Dec 2026 00:49:05 GMT
ENV NATS_SERVER_SHASUM=b202c46689a56b17e88939b6c53a25294021b000b9c7225209bcb1bbda347bad
# Fri, 11 Dec 2026 00:49:13 GMT
RUN Set-PSDebug -Trace 2
# Fri, 11 Dec 2026 00:49:33 GMT
RUN Write-Host ('downloading from {0} ...' -f $env:NATS_SERVER_DOWNLOAD); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:NATS_SERVER_DOWNLOAD -OutFile nats.zip; 		Write-Host ('verifying sha256 ({0}) ...' -f $env:NATS_SERVER_SHASUM); 	if ((Get-FileHash nats.zip -Algorithm sha256).Hash -ne $env:NATS_SERVER_SHASUM) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 	Write-Host 'extracting nats.zip'; 	Expand-Archive -Path 'nats.zip' -DestinationPath .; 		Write-Host 'copying binary'; 	Copy-Item nats-server-v*/nats-server.exe -Destination C:\\nats-server.exe; 		Write-Host 'cleaning up'; 	Remove-Item -Force nats.zip; 	Remove-Item -Recurse -Force nats-server-v*; 		Write-Host 'complete.';
# Fri, 11 Dec 2026 00:49:34 GMT
COPY file:955816fff9b6400a43d9954c1d8f3dc8ab654bfbdf5936157955e3e678752b7b in C:\nats-server.conf 
# Fri, 11 Dec 2026 00:49:35 GMT
EXPOSE 4222 6222 8222
# Fri, 11 Dec 2026 00:49:37 GMT
ENTRYPOINT ["C:\\nats-server.exe"]
# Fri, 11 Dec 2026 00:49:38 GMT
CMD ["--config" "nats-server.conf"]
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
	-	`sha256:26963b86418e6c34a6120b18943c712af655051431a5e90a8a6089e3584f9254`  
		Last Modified: Fri, 11 Dec 2026 00:49:46 GMT  
		Size: 1.3 KB (1320 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d39408ddc8b124e9b15552ab940b03a33e208f86f5c7436968aebf7b3dfaf3d4`  
		Last Modified: Fri, 11 Dec 2026 00:49:46 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cb9703e6751288e07a72f6aefde9c5dafde837eb510a04bbb4be10f24f24d7d2`  
		Last Modified: Fri, 11 Dec 2026 00:49:46 GMT  
		Size: 1.3 KB (1317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fbf31d4bcf1ecfee39279d1b9f88f7fc5ad236d07fa3700f73a8fd7249d9dd4c`  
		Last Modified: Fri, 11 Dec 2026 00:49:44 GMT  
		Size: 1.3 KB (1324 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fabb1766b74fb2f2bcb22308e8102017d78de485cf60a4be8ab95272e5705c5e`  
		Last Modified: Fri, 11 Dec 2026 00:49:44 GMT  
		Size: 1.3 KB (1314 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:902f0b9885f903dd5e58c6248bd49b7f654a3bcf2c542444915322f29a5ef385`  
		Last Modified: Fri, 11 Dec 2026 00:49:44 GMT  
		Size: 1.3 KB (1316 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2bcf8c21c560da5a732d0d01704d72f9a553c504752aeb532afab14e233e30dd`  
		Last Modified: Fri, 11 Dec 2026 00:49:44 GMT  
		Size: 338.2 KB (338198 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:05386a987cb3551dc2605bbd88765619863d836c16a77c12530667fe21ac62e1`  
		Last Modified: Fri, 11 Dec 2026 00:49:47 GMT  
		Size: 7.9 MB (7947086 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:af46b57966d663d8a6b2881ce2c716d290d1cc02f84ee194ce059e2839591977`  
		Last Modified: Fri, 11 Dec 2026 00:49:42 GMT  
		Size: 1.9 KB (1886 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7d90c0ab0f43562d0f2e0d093562a97378682bf8e51af2b75344c6a9ac043b6b`  
		Last Modified: Fri, 11 Dec 2026 00:49:42 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ae8c7b015e2e1dcc077e525cf68be3ca20f85984cf3d8526aa0cab12b2b3df71`  
		Last Modified: Fri, 11 Dec 2026 00:49:42 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c775f6c83e3a0654bf0b7c7f53ca48cf1f1986f61d8b17d32462d2606660a74c`  
		Last Modified: Fri, 11 Dec 2026 00:49:42 GMT  
		Size: 1.3 KB (1317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
