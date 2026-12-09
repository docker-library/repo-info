## `eclipse-temurin:21-jdk-nanoserver`

```console
$ docker pull eclipse-temurin@sha256:4edd56acee08248717a8fc08fd4e2b47525706832aeb8285b68f6c2988fe3584
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34029; amd64
	-	windows version 10.0.20348.6016; amd64

### `eclipse-temurin:21-jdk-nanoserver` - windows version 10.0.26100.34029; amd64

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

### `eclipse-temurin:21-jdk-nanoserver` - windows version 10.0.20348.6016; amd64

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
