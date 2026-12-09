## `mongo:9-nanoserver-ltsc2022`

```console
$ docker pull mongo@sha256:53c89ff216a50ef96b9ab488a43c01b19ed63acb6bf5016b71c1e7de7c4bca1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `mongo:9-nanoserver-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull mongo@sha256:728ed54ba8b277624a7a46d483246d0d414437540315b32ba75d379db04d01b2
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 GB (1127859902 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:60e46c3e60a8e1ef3b1c980fad342d14f4f672b5735f65e66550f18b335882b3`
-	Default Command: `["mongod","--bind_ip_all"]`
-	`SHELL`: `["cmd","\/S","\/C"]`

```dockerfile
# Mon, 07 Dec 2026 01:29:53 GMT
RUN Apply image 10.0.20348.6016
# Tue, 08 Dec 2026 23:17:23 GMT
SHELL [cmd /S /C]
# Tue, 08 Dec 2026 23:17:23 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 23:17:25 GMT
RUN setx /m PATH "C:\mongodb\bin;%PATH%"
# Tue, 08 Dec 2026 23:17:25 GMT
USER ContainerUser
# Tue, 08 Dec 2026 23:17:26 GMT
COPY multi:edf1670f741f0c0f034ec218dc51015484becee19afd9d4d712d1a864fd379ff in C:\Windows\System32\ 
# Tue, 08 Dec 2026 23:17:26 GMT
ENV MONGO_VERSION=9.0.9
# Tue, 08 Dec 2026 23:18:17 GMT
COPY dir:cda46eb5906090ee34c1ac4eaf0fcccf42638b064ee0c026abf3f4b9ba1c6b46 in C:\mongodb 
# Tue, 08 Dec 2026 23:18:44 GMT
RUN mongod --version
# Tue, 08 Dec 2026 23:18:45 GMT
VOLUME [C:\data\db C:\data\configdb]
# Tue, 08 Dec 2026 23:18:45 GMT
EXPOSE 27017
# Tue, 08 Dec 2026 23:18:46 GMT
CMD ["mongod" "--bind_ip_all"]
```

-	Layers:
	-	`sha256:c30dc64c2e3bd5f7d413ae35842a94874dfe4ed5ed13e786d272e29666bba899`  
		Last Modified: Tue, 08 Dec 2026 19:05:37 GMT  
		Size: 126.7 MB (126656363 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:49e48f09beed751fff1ceb4f07caf37dc1b90a32e100a960092e3a89f6902457`  
		Last Modified: Tue, 08 Dec 2026 23:18:55 GMT  
		Size: 1.1 KB (1070 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0bac0cd147fc62e15d86055b5877490e0b118202ca6d592999e4426a3efae677`  
		Last Modified: Tue, 08 Dec 2026 23:18:55 GMT  
		Size: 1.1 KB (1069 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:afc9eeb5569ba432a60c7355a55fad3b7af126315cfd1537ed50fa5898320e48`  
		Last Modified: Tue, 08 Dec 2026 23:18:53 GMT  
		Size: 76.9 KB (76933 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9340505c0ac21d9ae777ceb0efd9acb6bc2a30e4caf3d0a2f5017b7c69793697`  
		Last Modified: Tue, 08 Dec 2026 23:18:53 GMT  
		Size: 1.1 KB (1067 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:00d9eb610e374208152ed1d96e30a75805373d9337f8c0484cc0ab7bed2792f0`  
		Last Modified: Tue, 08 Dec 2026 23:18:53 GMT  
		Size: 300.4 KB (300366 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:68552b5d219bfd559f8e9c248e8ae22ad7fe463353a727bf622b3b3a96f3bd88`  
		Last Modified: Tue, 08 Dec 2026 23:18:53 GMT  
		Size: 1.0 KB (1042 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7a179d0c01cc1cc8947197fdf952202f112a4d21afd26592e4915f7f2e74921b`  
		Last Modified: Tue, 08 Dec 2026 23:20:07 GMT  
		Size: 1000.7 MB (1000728843 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d9e9ad4fcfb9692007d1541b036023dd5d3407d2cda429888b4a7e26c8584fd7`  
		Last Modified: Tue, 08 Dec 2026 23:18:51 GMT  
		Size: 90.0 KB (89969 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:309cdfac35e5f7fec496062ba7efbcaa763d5186cedd2741f6b0ad165639de32`  
		Last Modified: Tue, 08 Dec 2026 23:18:51 GMT  
		Size: 1.1 KB (1073 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:30034a39572081dbb498cd8d315bd410d5fa2d777f6079e3b5622ebf3e49ceb7`  
		Last Modified: Tue, 08 Dec 2026 23:18:51 GMT  
		Size: 1.0 KB (1041 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:373b6800b39b42d0007c5b5255298cd0c2c5852035f18b6c67deea6086b250ac`  
		Last Modified: Tue, 08 Dec 2026 23:18:51 GMT  
		Size: 1.1 KB (1066 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
