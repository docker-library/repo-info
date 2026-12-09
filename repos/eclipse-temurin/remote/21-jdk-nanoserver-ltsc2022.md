## `eclipse-temurin:21-jdk-nanoserver-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:6a3b44e966e9b5bd3596eb27d3ea03dd77c37b2769956909d1e241ace7a053f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `eclipse-temurin:21-jdk-nanoserver-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull eclipse-temurin@sha256:d8b8d02a6616296e151b74af06c5bba76b6e266c15a0cb8c41c6c44295feb6da
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **329.1 MB (329103690 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d737550736063611048b64cc55eaf70dbb8f7cc21372c29a71991a49c0ac33e`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Mon, 07 Dec 2026 01:29:53 GMT
RUN Apply image 10.0.20348.6016
# Tue, 08 Dec 2026 23:14:54 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 23:14:54 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Tue, 08 Dec 2026 23:14:55 GMT
ENV JAVA_HOME=C:\openjdk-21
# Tue, 08 Dec 2026 23:14:55 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 23:14:57 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 23:14:58 GMT
USER ContainerUser
# Tue, 08 Dec 2026 23:15:23 GMT
COPY dir:8d8c3d3e7104bf534f1d71b0f54aee8421122fdb6bdcc0228e5c60177d5ab117 in C:\openjdk-21 
# Tue, 08 Dec 2026 23:15:27 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Tue, 08 Dec 2026 23:15:28 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c30dc64c2e3bd5f7d413ae35842a94874dfe4ed5ed13e786d272e29666bba899`  
		Last Modified: Tue, 08 Dec 2026 19:05:37 GMT  
		Size: 126.7 MB (126656363 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cdb9d4daeaf17dda32020090407e45543f18786ceacdb3e842d52e443d449106`  
		Last Modified: Tue, 08 Dec 2026 23:15:33 GMT  
		Size: 1.1 KB (1079 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9e377ae944152eb0dca3fb4227aed855788c74d566530296bc78601220243307`  
		Last Modified: Tue, 08 Dec 2026 23:15:34 GMT  
		Size: 1.1 KB (1079 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e6fcecdd23442d7674f5e61037443c1b92839cf325232ab523187f60fef83b21`  
		Last Modified: Tue, 08 Dec 2026 23:15:33 GMT  
		Size: 1.1 KB (1079 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d8d34cd6f634cd6e5267556d0a1a40172f6b8edec45d9e31650e1c3e6afe553d`  
		Last Modified: Tue, 08 Dec 2026 23:15:33 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8a00f2207a9807f0eaac1ccf2b0562a3585a14389aa53fe60cabec076a9dc9fe`  
		Last Modified: Tue, 08 Dec 2026 23:15:32 GMT  
		Size: 88.6 KB (88563 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:224dd3c956b1e6dee5fe229fa38f5baa941122f416bb2ad64d2ee87029751724`  
		Last Modified: Tue, 08 Dec 2026 23:15:32 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0aa3453b1d1453c24b6c8521094217094f8a7e6c0613a2b3ad562e67f187c99c`  
		Last Modified: Tue, 08 Dec 2026 23:15:43 GMT  
		Size: 202.2 MB (202248986 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7bf1f82aa8e69a599db82c92374bcf978741765fabcda802918709c3fcc85de5`  
		Last Modified: Tue, 08 Dec 2026 23:15:32 GMT  
		Size: 103.3 KB (103337 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:324e0884f6c326cdb3f920738b9b30ebfb749be1682e5735d98b86b1277fe92d`  
		Last Modified: Tue, 08 Dec 2026 23:15:32 GMT  
		Size: 1.1 KB (1082 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
