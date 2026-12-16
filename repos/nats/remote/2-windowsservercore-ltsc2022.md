## `nats:2-windowsservercore-ltsc2022`

```console
$ docker pull nats@sha256:7afc62671c91f3023b806a33a52051b8c96977ab0d6b3934d2c614962710e7bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:2-windowsservercore-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull nats@sha256:478110eba99f2a1515c34f107b3ccceb948d588fd67d82f44f2ae094f217cd88
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2269858163 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b549492b1f63c840d9dfabcec9e6186a4ceb0768f17334eea66a10e800da042`
-	Entrypoint: `["C:\\nats-server.exe"]`
-	Default Command: `["--config","nats-server.conf"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Tue, 15 Dec 2026 21:14:22 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Tue, 15 Dec 2026 21:14:24 GMT
ENV NATS_DOCKERIZED=1
# Tue, 15 Dec 2026 21:14:25 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 21:14:26 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 21:14:27 GMT
ENV NATS_SERVER_DOWNLOAD=https://github.com/nats-io/nats-server/releases/download/v2.15.4/nats-server-v2.15.4-windows-amd64.zip
# Tue, 15 Dec 2026 21:14:28 GMT
ENV NATS_SERVER_SHASUM=77775b4a249eaceb3c582c3332cd8861ad0588fbdfaef07107cacb8ab601530e
# Tue, 15 Dec 2026 21:15:10 GMT
RUN Set-PSDebug -Trace 2
# Tue, 15 Dec 2026 21:15:29 GMT
RUN Write-Host ('downloading from {0} ...' -f $env:NATS_SERVER_DOWNLOAD); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:NATS_SERVER_DOWNLOAD -OutFile nats.zip; 		Write-Host ('verifying sha256 ({0}) ...' -f $env:NATS_SERVER_SHASUM); 	if ((Get-FileHash nats.zip -Algorithm sha256).Hash -ne $env:NATS_SERVER_SHASUM) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 	Write-Host 'extracting nats.zip'; 	Expand-Archive -Path 'nats.zip' -DestinationPath .; 		Write-Host 'copying binary'; 	Copy-Item nats-server-v*/nats-server.exe -Destination C:\\nats-server.exe; 		Write-Host 'cleaning up'; 	Remove-Item -Force nats.zip; 	Remove-Item -Recurse -Force nats-server-v*; 		Write-Host 'complete.';
# Tue, 15 Dec 2026 21:15:30 GMT
COPY file:955816fff9b6400a43d9954c1d8f3dc8ab654bfbdf5936157955e3e678752b7b in C:\nats-server.conf 
# Tue, 15 Dec 2026 21:15:31 GMT
EXPOSE 4222 6222 8222
# Tue, 15 Dec 2026 21:15:31 GMT
ENTRYPOINT ["C:\\nats-server.exe"]
# Tue, 15 Dec 2026 21:15:32 GMT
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
	-	`sha256:2143a7ca7c5b100e5db8a34e22fd4866f12493dd9073a432adaf241162572dfb`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1d10ce1bca8257a6960303e4319287f9668413a5cdce335b6b18fee51be0f988`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b4ce7181532bff5a82da67da40cbf2dacb3711f90f216798a7801ece0a54599e`  
		Last Modified: Tue, 15 Dec 2026 21:15:40 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:14b02ce431b580bd74e18618e4580a560ffed2ce617b2c35cae62e9c4155201c`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1337 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2df9e1d37ceb84928b05dd9f20ffe471583551399fcf8f1ef621a5bada6601db`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1312 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5793fbd9e24804e90ff8a84d027d938d871750c183aeea7b5ec10c6299a803c8`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b3ffea8ec270dfe5fa8188d3dad8fb6c39eee7e7fb7fc130bcdf30104bcf3984`  
		Last Modified: Tue, 15 Dec 2026 21:15:38 GMT  
		Size: 344.6 KB (344581 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b5164f1fc760a68d3af2bf5ac26642ec0357263ebb45920821fa55a1406a4098`  
		Last Modified: Tue, 15 Dec 2026 21:15:41 GMT  
		Size: 8.1 MB (8137077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1a205f486aae953c175f2925896f947bcc84e410c3dfa99c0819f62a8a58cd3e`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.9 KB (1889 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3d862124e23410b6fdc40576b47a7ef1cfb66e805483eade53125e03409aebc4`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ee24ae0dea031899830d35b38b5788a4e5e1dabdb39a5906fdd1821b5e7b2af1`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:66f56da358441ddac2dfb41ad60e7ffc56fb889cab00e1cd9b4c64e8464afa20`  
		Last Modified: Tue, 15 Dec 2026 21:15:36 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
