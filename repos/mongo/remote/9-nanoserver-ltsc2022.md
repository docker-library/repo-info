## `mongo:9-nanoserver-ltsc2022`

```console
$ docker pull mongo@sha256:e6990c18d187647c88bbe9a25dadbf8b33fce267106a4a9933e1a3f84541f020
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `mongo:9-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull mongo@sha256:f3b092c9fedd0a1b9e2f28a2743d51d182d1a9da15016f3f808db7e0d92c19b0
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 GB (1127861418 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2806a4de2c0928357cfe0b967f82fbbd07c90db94a8d8eac28c464f7bd83a7fd`
-	Default Command: `["mongod","--bind_ip_all"]`
-	`SHELL`: `["cmd","\/S","\/C"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 11 Dec 2026 01:34:08 GMT
SHELL [cmd /S /C]
# Fri, 11 Dec 2026 01:34:08 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:34:10 GMT
RUN setx /m PATH "C:\mongodb\bin;%PATH%"
# Fri, 11 Dec 2026 01:34:11 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:34:12 GMT
COPY multi:edf1670f741f0c0f034ec218dc51015484becee19afd9d4d712d1a864fd379ff in C:\Windows\System32\ 
# Fri, 11 Dec 2026 01:34:13 GMT
ENV MONGO_VERSION=9.0.9
# Fri, 11 Dec 2026 01:35:08 GMT
COPY dir:cda46eb5906090ee34c1ac4eaf0fcccf42638b064ee0c026abf3f4b9ba1c6b46 in C:\mongodb 
# Fri, 11 Dec 2026 01:35:36 GMT
RUN mongod --version
# Fri, 11 Dec 2026 01:35:36 GMT
VOLUME [C:\data\db C:\data\configdb]
# Fri, 11 Dec 2026 01:35:37 GMT
EXPOSE 27017
# Fri, 11 Dec 2026 01:35:37 GMT
CMD ["mongod" "--bind_ip_all"]
```

-	Layers:
	-	`sha256:19d474e8e07a14abf46c7d65a8961be5526ae676cfbb43ebf0ac2c3c71b7a3f9`  
		Last Modified: Fri, 11 Dec 2026 00:33:55 GMT  
		Size: 126.7 MB (126655052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:346410e2d04a7a0d4035ed031096221689f9787489a698a1436590c3db669255`  
		Last Modified: Fri, 11 Dec 2026 01:35:45 GMT  
		Size: 1.0 KB (1041 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:70012d9cef90b4885fbebeb0a6a77b25f9777ba2af2f06efbdbeb843e09e0184`  
		Last Modified: Fri, 11 Dec 2026 01:35:45 GMT  
		Size: 1.1 KB (1080 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6f2c14eb802fc06f85f21f428e30ae09119a5479f2791af0057f8509d4d137c6`  
		Last Modified: Fri, 11 Dec 2026 01:35:43 GMT  
		Size: 86.4 KB (86401 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e369fa57c580c77bbbe37cc231267727f90c57fe0075ae2a2ce3585eff04095f`  
		Last Modified: Fri, 11 Dec 2026 01:35:43 GMT  
		Size: 1.0 KB (1040 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4e9cda684cf81a71a18622d3a527ac7f192861f6bc5237b9d36d65a3ecb8317d`  
		Last Modified: Fri, 11 Dec 2026 01:35:43 GMT  
		Size: 300.4 KB (300365 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:30bc61dba9289d16bb6011e57dc79c3bc5e400700d0f4a54ddba6a553936b8df`  
		Last Modified: Fri, 11 Dec 2026 01:35:43 GMT  
		Size: 1.1 KB (1068 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:79be263e056d9d2c5982933c5c5aeeca3a31c898e5474a6311e8205ba146b808`  
		Last Modified: Fri, 11 Dec 2026 01:36:55 GMT  
		Size: 1000.7 MB (1000728871 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5d1a91721c5d2bbd011227416e43400fedbcc063119b779fe0c6b1891dd2ff50`  
		Last Modified: Fri, 11 Dec 2026 01:35:42 GMT  
		Size: 83.3 KB (83335 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5960eb4c3729eaa76ae2eacabff3afa0927870761afa2d30c7c37938f5955cc2`  
		Last Modified: Fri, 11 Dec 2026 01:35:41 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5e0e618528a4a944dbdb8ebf227985715b8845472c1162d8bd98c8a19efe2dea`  
		Last Modified: Fri, 11 Dec 2026 01:35:42 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4f9841f322c24323b1ab91b87949414add84d4fcff47570eb487c66585f9512e`  
		Last Modified: Fri, 11 Dec 2026 01:35:41 GMT  
		Size: 1.1 KB (1074 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
