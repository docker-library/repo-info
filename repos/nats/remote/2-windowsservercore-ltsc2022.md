## `nats:2-windowsservercore-ltsc2022`

```console
$ docker pull nats@sha256:eb095de9fc655f702c09dd0d7c06d93e2acf22b4f1bc159077d17e6f07dda980
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `nats:2-windowsservercore-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull nats@sha256:e42a21dd31eba403f90363b592bea16c93c6c78e8e6897a15295e86260fb1d61
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2269577884 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d75b22faa6349690a4f2a728945828413c8b529f53b27ba3816aadacf0233121`
-	Entrypoint: `["C:\\nats-server.exe"]`
-	Default Command: `["--config","nats-server.conf"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Tue, 08 Dec 2026 22:09:19 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Tue, 08 Dec 2026 22:09:20 GMT
ENV NATS_DOCKERIZED=1
# Tue, 08 Dec 2026 22:09:21 GMT
ENV NATS_SERVER=2.15.3
# Tue, 08 Dec 2026 22:09:22 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.3
# Tue, 08 Dec 2026 22:09:23 GMT
ENV NATS_SERVER_DOWNLOAD=https://github.com/nats-io/nats-server/releases/download/v2.15.3/nats-server-v2.15.3-windows-amd64.zip
# Tue, 08 Dec 2026 22:09:24 GMT
ENV NATS_SERVER_SHASUM=b202c46689a56b17e88939b6c53a25294021b000b9c7225209bcb1bbda347bad
# Tue, 08 Dec 2026 22:09:30 GMT
RUN Set-PSDebug -Trace 2
# Tue, 08 Dec 2026 22:09:42 GMT
RUN Write-Host ('downloading from {0} ...' -f $env:NATS_SERVER_DOWNLOAD); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:NATS_SERVER_DOWNLOAD -OutFile nats.zip; 		Write-Host ('verifying sha256 ({0}) ...' -f $env:NATS_SERVER_SHASUM); 	if ((Get-FileHash nats.zip -Algorithm sha256).Hash -ne $env:NATS_SERVER_SHASUM) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 	Write-Host 'extracting nats.zip'; 	Expand-Archive -Path 'nats.zip' -DestinationPath .; 		Write-Host 'copying binary'; 	Copy-Item nats-server-v*/nats-server.exe -Destination C:\\nats-server.exe; 		Write-Host 'cleaning up'; 	Remove-Item -Force nats.zip; 	Remove-Item -Recurse -Force nats-server-v*; 		Write-Host 'complete.';
# Tue, 08 Dec 2026 22:09:43 GMT
COPY file:955816fff9b6400a43d9954c1d8f3dc8ab654bfbdf5936157955e3e678752b7b in C:\nats-server.conf 
# Tue, 08 Dec 2026 22:09:44 GMT
EXPOSE 4222 6222 8222
# Tue, 08 Dec 2026 22:09:44 GMT
ENTRYPOINT ["C:\\nats-server.exe"]
# Tue, 08 Dec 2026 22:09:45 GMT
CMD ["--config" "nats-server.conf"]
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
	-	`sha256:a5670ba3fd5a04498be0a3a482c46cceae9bc9cf61af7fc6fc9ac032df07c3a9`  
		Last Modified: Tue, 08 Dec 2026 22:09:52 GMT  
		Size: 1.3 KB (1317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dbf59812a78c52a93015de7bed6ba44bddec7058fea98f13cd897c6c1c5e8348`  
		Last Modified: Tue, 08 Dec 2026 22:09:52 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7f7e13cc40e6a537dd7a736d445f37b3dec14c7f9188da8c86bd00263a8453d4`  
		Last Modified: Tue, 08 Dec 2026 22:09:52 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5dec6a166d50f7f4d3e66152c167ca3ebc3fc1f284df2cc1d6174470a271e896`  
		Last Modified: Tue, 08 Dec 2026 22:09:50 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e7dff0e9973e17056298ccd866c3b263cca139d2b92488e29f223e0f4b0263ac`  
		Last Modified: Tue, 08 Dec 2026 22:09:51 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b43e9ce822bd2b06a44b432d2326b894c9868cad289b6255028f1df1e570a881`  
		Last Modified: Tue, 08 Dec 2026 22:09:50 GMT  
		Size: 1.3 KB (1283 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:73444ca92e7cf40756738a956c79683b09162f7b067bb8ca04380712e038191c`  
		Last Modified: Tue, 08 Dec 2026 22:09:51 GMT  
		Size: 338.6 KB (338645 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:23659bcd0338a082e6251c0f635ec06fe680749ae1f4e2bcb07438f9d820beb3`  
		Last Modified: Tue, 08 Dec 2026 22:09:50 GMT  
		Size: 7.9 MB (7947591 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d2e585e44a5f5a4ab478aef18ffd4d85b0d1e413c658d49453c21d3c8d429f16`  
		Last Modified: Tue, 08 Dec 2026 22:09:49 GMT  
		Size: 1.9 KB (1862 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:253ff198cba670476fdc56d56c42d5f0d4980eefa8c2ea4c2de19e3abea1a677`  
		Last Modified: Tue, 08 Dec 2026 22:09:49 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:82f084a15cf1f3d553c2caee963f0e92fca8f851767e22d150f2e2d45c7dc3c8`  
		Last Modified: Tue, 08 Dec 2026 22:09:49 GMT  
		Size: 1.3 KB (1312 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5c7f0357757d1e144cdfe88437ead405961af254bbfafe1ad535979a77693145`  
		Last Modified: Tue, 08 Dec 2026 22:09:49 GMT  
		Size: 1.3 KB (1316 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
