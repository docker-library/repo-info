## `openjdk:28-ea-27-jdk-nanoserver`

```console
$ docker pull openjdk@sha256:83b9c3a4d291cf332d366f0d9a481ec618e4b51253f8e31d03d76ce7e6a6eecc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34029; amd64
	-	windows version 10.0.20348.6016; amd64

### `openjdk:28-ea-27-jdk-nanoserver` - windows version 10.0.26100.34029; amd64

```console
$ docker pull openjdk@sha256:ff6587a07a718423aae53f4c284199260af1ca42a9efe4b65883b6e89e24ce06
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **441.5 MB (441527285 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f01cfbec31330266c0d4cb5b65269028a0cb5f32e3bec6c2cdf2fde610486e3f`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Sat, 05 Dec 2026 20:30:00 GMT
RUN Apply image 10.0.26100.34029
# Tue, 08 Dec 2026 22:56:54 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 23:15:42 GMT
ENV JAVA_HOME=C:\openjdk-28
# Tue, 08 Dec 2026 23:15:43 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 23:15:44 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH% 	&& setx /M PATH %JAVA_HOME%\bin;%PATH% 	&& echo Complete.
# Tue, 08 Dec 2026 23:15:44 GMT
USER ContainerUser
# Tue, 08 Dec 2026 23:15:45 GMT
ENV JAVA_VERSION=28-ea+27
# Tue, 08 Dec 2026 23:16:09 GMT
COPY dir:d008ef3c2d059c9a5ef63cc6c1c2307ce476eb5a80dc1e29cb2a2f2b13ada626 in C:\openjdk-28 
# Tue, 08 Dec 2026 23:16:14 GMT
RUN echo Verifying install ... 	&& echo   javac --version && javac --version 	&& echo   java --version && java --version 	&& echo Complete.
# Tue, 08 Dec 2026 23:16:15 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:2f4bb0f36745013d9f150cc30c193fc12282f83c776d4dbbc6dbcab73a515e60`  
		Last Modified: Tue, 08 Dec 2026 19:05:45 GMT  
		Size: 200.5 MB (200480225 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:312dc6bd86d36bf198b96a12d9458b7a1a39dfe14aa3b2155b9554d4c26b5865`  
		Last Modified: Tue, 08 Dec 2026 22:57:30 GMT  
		Size: 1.0 KB (1032 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:efd2dd110ead991d2e91c1c05a6d2b13064c5a0b9c0f0d8bc0e2df27d8ee11c4`  
		Last Modified: Tue, 08 Dec 2026 23:16:22 GMT  
		Size: 1.0 KB (1012 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dbdc22f71204394f09ddf091848bd263ece9a3a535d0613ae45a8f9c4c49b180`  
		Last Modified: Tue, 08 Dec 2026 23:16:22 GMT  
		Size: 1.0 KB (1010 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ae9340f751b3c3da2d99a5c0c8fab5ed2b6896498e23af3be5caaac56c228089`  
		Last Modified: Tue, 08 Dec 2026 23:16:22 GMT  
		Size: 72.0 KB (72011 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c5ff734959d15263e5043efb85637a03ffd0c387b14a6b7769507ebc62b336c7`  
		Last Modified: Tue, 08 Dec 2026 23:16:21 GMT  
		Size: 1.0 KB (1010 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9214de85fa251197c35f73b4ac3780dbb146a203fee5022fc653c71018e947ee`  
		Last Modified: Tue, 08 Dec 2026 23:16:21 GMT  
		Size: 1.0 KB (1033 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7b542874737fd44271a938449a07837b00fc9a67c1ba9c4e27ebf04e65d6752f`  
		Last Modified: Tue, 08 Dec 2026 23:16:36 GMT  
		Size: 240.9 MB (240856133 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0973b96631574bfdd4bbac23996a0523a51d96c9c2c14f6b630cf30928605ade`  
		Last Modified: Tue, 08 Dec 2026 23:16:21 GMT  
		Size: 112.8 KB (112782 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1ecca71bfdf28799256cb462e8da97f04f931410b152bf179e808623050c08fc`  
		Last Modified: Tue, 08 Dec 2026 23:16:21 GMT  
		Size: 1.0 KB (1037 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `openjdk:28-ea-27-jdk-nanoserver` - windows version 10.0.20348.6016; amd64

```console
$ docker pull openjdk@sha256:d2cc51dc39f0034c6ef032e2635b370b903509694935b11ad5d2dae1c7f94f69
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **367.7 MB (367706896 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ff27ba2b1535e01e4ae34330ad755ccccc31837121a7452df3e047c42d6cd67`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Mon, 07 Dec 2026 01:29:53 GMT
RUN Apply image 10.0.20348.6016
# Tue, 08 Dec 2026 23:14:54 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 23:19:11 GMT
ENV JAVA_HOME=C:\openjdk-28
# Tue, 08 Dec 2026 23:19:12 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 23:19:13 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH% 	&& setx /M PATH %JAVA_HOME%\bin;%PATH% 	&& echo Complete.
# Tue, 08 Dec 2026 23:19:14 GMT
USER ContainerUser
# Tue, 08 Dec 2026 23:19:14 GMT
ENV JAVA_VERSION=28-ea+27
# Tue, 08 Dec 2026 23:19:37 GMT
COPY dir:d008ef3c2d059c9a5ef63cc6c1c2307ce476eb5a80dc1e29cb2a2f2b13ada626 in C:\openjdk-28 
# Tue, 08 Dec 2026 23:19:42 GMT
RUN echo Verifying install ... 	&& echo   javac --version && javac --version 	&& echo   java --version && java --version 	&& echo Complete.
# Tue, 08 Dec 2026 23:19:42 GMT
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
	-	`sha256:33c736b55e7ec1c7d65005209cdebf4b0551725be965279a4fff9bf73e756958`  
		Last Modified: Tue, 08 Dec 2026 23:19:48 GMT  
		Size: 1.1 KB (1070 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ba713611f97b1b12c635e920eae6883e59a2f087dcaa37f8de1ed21cd698c8dd`  
		Last Modified: Tue, 08 Dec 2026 23:19:48 GMT  
		Size: 1.1 KB (1070 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3d12980dd339474593ed5c3692a431141291a00f93b66bf678f3901f6b24c623`  
		Last Modified: Tue, 08 Dec 2026 23:19:48 GMT  
		Size: 77.9 KB (77921 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:115b24f6a1c85422016be70bfa271a9ba86cb348d364f8a12dcdcdcf32790f9a`  
		Last Modified: Tue, 08 Dec 2026 23:19:46 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0763f2a4242cd1ec6062e3bd3826badb4a18a72bab47f918d72d50fe46738633`  
		Last Modified: Tue, 08 Dec 2026 23:19:46 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5bf79582e148481dba99cc0f79f4a937123a005673a72ff675fb730d1d312286`  
		Last Modified: Tue, 08 Dec 2026 23:20:02 GMT  
		Size: 240.9 MB (240856381 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:827d89f4ad83fc3884034cd1e1a07ec71d20532422c3db96f951370c177b312b`  
		Last Modified: Tue, 08 Dec 2026 23:19:47 GMT  
		Size: 109.8 KB (109818 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cb0d9278141f506b9b80b0f3ec9f0aae5ce33813f9f60917d5c129c2b4fd3e3e`  
		Last Modified: Tue, 08 Dec 2026 23:19:46 GMT  
		Size: 1.1 KB (1073 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
