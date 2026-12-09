## `eclipse-temurin:21-jdk-nanoserver-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:c0acc4e2fb361e2f9d928d0fca97c6545d0a759b41e9919fffc1b08bee95d3ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `eclipse-temurin:21-jdk-nanoserver-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull eclipse-temurin@sha256:d575db34e730e0bacc980f44ea33c534490d316513bb8ff06d0e3bd636586a54
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **402.9 MB (402910025 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07a6dc67a46439be7fb0100010fa788041205ecf01ff06e3406bc699d2e441ac`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Sat, 05 Dec 2026 20:30:00 GMT
RUN Apply image 10.0.26100.34029
# Tue, 08 Dec 2026 22:56:39 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 22:56:40 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Tue, 08 Dec 2026 22:56:40 GMT
ENV JAVA_HOME=C:\openjdk-21
# Tue, 08 Dec 2026 22:56:41 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 22:56:47 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 22:56:47 GMT
USER ContainerUser
# Tue, 08 Dec 2026 22:57:04 GMT
COPY dir:8d8c3d3e7104bf534f1d71b0f54aee8421122fdb6bdcc0228e5c60177d5ab117 in C:\openjdk-21 
# Tue, 08 Dec 2026 22:57:10 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Tue, 08 Dec 2026 22:57:10 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:2f4bb0f36745013d9f150cc30c193fc12282f83c776d4dbbc6dbcab73a515e60`  
		Last Modified: Tue, 08 Dec 2026 19:05:45 GMT  
		Size: 200.5 MB (200480225 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5ea608e3c28f1d17b2d27d0b03cd99a6d63e72b1ad28dcaabc0d3139dff5b742`  
		Last Modified: Tue, 08 Dec 2026 22:57:16 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4e7510158cc6be4b65209f3fa2beb63e617a8540b4a705e70ca9b12f0ef7d7f4`  
		Last Modified: Tue, 08 Dec 2026 22:57:16 GMT  
		Size: 1.0 KB (1034 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:458a090339315de5f4c022e203281d5eb8cd9caa5ab53f367528bfdd04f8f35a`  
		Last Modified: Tue, 08 Dec 2026 22:57:16 GMT  
		Size: 1.0 KB (1030 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1fd42b7193bcfda62fc2db17c005d5ba4c0aafec75343dc5ff793f74a377b8c5`  
		Last Modified: Tue, 08 Dec 2026 22:57:16 GMT  
		Size: 1.0 KB (1047 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:62315d60d8e6bac539ce957a1739be8a73df479b9ab0bbf960ff39eb99b4d520`  
		Last Modified: Tue, 08 Dec 2026 22:57:14 GMT  
		Size: 71.2 KB (71242 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2f0dc0124725c1442cab32e3d757b22a320bfb6c143040df492d3a39597bbd0a`  
		Last Modified: Tue, 08 Dec 2026 22:57:14 GMT  
		Size: 1.0 KB (1008 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a8857e38853074dce334fad6fdd3d8cf294b0466543c9fa219384b049dcf2d06`  
		Last Modified: Tue, 08 Dec 2026 22:57:25 GMT  
		Size: 202.2 MB (202249447 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1068fedf98c51dbf8ddcfbcf6554c98259a7896c40f786036785f6df3fc4d08f`  
		Last Modified: Tue, 08 Dec 2026 22:57:15 GMT  
		Size: 102.9 KB (102911 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e1229ef42c6703295de96cf24d7846ebab09c0a6a0d7fe1d9021de17e57fc710`  
		Last Modified: Tue, 08 Dec 2026 22:57:14 GMT  
		Size: 1.0 KB (1037 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
