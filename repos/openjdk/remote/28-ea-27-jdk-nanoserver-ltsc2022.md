## `openjdk:28-ea-27-jdk-nanoserver-ltsc2022`

```console
$ docker pull openjdk@sha256:5a5ed311df5a2f8e5acd11873f3a595223836751dabed779d7b701fd8130b760
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `openjdk:28-ea-27-jdk-nanoserver-ltsc2022` - windows version 10.0.20348.6016; amd64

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
