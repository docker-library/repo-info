## `nats:2-nanoserver-ltsc2022`

```console
$ docker pull nats@sha256:14b2426ecae7fd4afbf2de996941d458d404eb7f666b152e64c8571e7b86d0fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `nats:2-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull nats@sha256:9be8d06cf4072dad5e147b78c9c65cf588ea8e55d3a45ea2c475761f437ee23f
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.3 MB (134274306 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0cbb7b259784c735e05dda369f7b3147cde3ba58a4b5f19aa9cbd4a4234db9d`
-	Entrypoint: `["C:\\nats-server.exe"]`
-	Default Command: `["--config","nats-server.conf"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 11 Dec 2026 01:30:24 GMT
RUN cmd /S /C #(nop)  ENV NATS_DOCKERIZED=1
# Fri, 11 Dec 2026 01:30:28 GMT
RUN cmd /S /C #(nop) COPY file:c5ba8ddabfa6bdb884d582c2eb77790c07981a344bb31247325541a7a60e20d4 in C:\nats-server.exe 
# Fri, 11 Dec 2026 01:30:30 GMT
RUN cmd /S /C #(nop) COPY file:955816fff9b6400a43d9954c1d8f3dc8ab654bfbdf5936157955e3e678752b7b in C:\nats-server.conf 
# Fri, 11 Dec 2026 01:30:31 GMT
RUN cmd /S /C #(nop)  EXPOSE 4222 6222 8222
# Fri, 11 Dec 2026 01:30:32 GMT
RUN cmd /S /C #(nop)  ENTRYPOINT ["C:\\nats-server.exe"]
# Fri, 11 Dec 2026 01:30:33 GMT
RUN cmd /S /C #(nop)  CMD ["--config" "nats-server.conf"]
```

-	Layers:
	-	`sha256:19d474e8e07a14abf46c7d65a8961be5526ae676cfbb43ebf0ac2c3c71b7a3f9`  
		Last Modified: Fri, 11 Dec 2026 00:33:55 GMT  
		Size: 126.7 MB (126655052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dc5a308b808bc8c3e49bcce416a7924decc7a7fd72aaf21a1891ed2015dcf9a5`  
		Last Modified: Fri, 11 Dec 2026 01:30:38 GMT  
		Size: 1.1 KB (1094 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:124e91c9ff20c58adb1c8e862fe6e3d901976afbf11d44c2d0907da4aaedbca5`  
		Last Modified: Fri, 11 Dec 2026 01:30:39 GMT  
		Size: 7.6 MB (7613326 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c9a648939869ae6f2e91f75f2c0f603605aa0cd2b0cbb24603a55e3de6da3939`  
		Last Modified: Fri, 11 Dec 2026 01:30:37 GMT  
		Size: 1.6 KB (1650 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0708b9e0db853a3695bff3e3d935e804e30130daaae1e49bf75fb74debcdc79d`  
		Last Modified: Fri, 11 Dec 2026 01:30:37 GMT  
		Size: 1.1 KB (1064 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e7c4465b0ea410b181ecf9203f24a61a5a5ea269dd47384ed90f4725663bc8e3`  
		Last Modified: Fri, 11 Dec 2026 01:30:37 GMT  
		Size: 1.1 KB (1073 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f8dbb34a2173a8d3a0e7e36f9906517428d5872c4ebb16aecb4f875184383cb7`  
		Last Modified: Fri, 11 Dec 2026 01:30:37 GMT  
		Size: 1.0 KB (1047 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
