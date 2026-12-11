## `openjdk:28-ea-27-jdk-nanoserver-ltsc2022`

```console
$ docker pull openjdk@sha256:35130db86b5d0b6e8dc5ff348b41e09412e43b86bac912faec6189ae567a5f49
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `openjdk:28-ea-27-jdk-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull openjdk@sha256:2d421d861d7b4ceaa7f3828a4c3e5d31e02aa2cc300525b6db99308f64cbdb80
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **367.7 MB (367703331 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5164cc1140fc67f0113eecccaac1d49860664c1effe7425b741235bb2f468af8`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 11 Dec 2026 01:32:06 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:35:22 GMT
ENV JAVA_HOME=C:\openjdk-28
# Fri, 11 Dec 2026 01:35:23 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:35:24 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH% 	&& setx /M PATH %JAVA_HOME%\bin;%PATH% 	&& echo Complete.
# Fri, 11 Dec 2026 01:35:25 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:35:25 GMT
ENV JAVA_VERSION=28-ea+27
# Fri, 11 Dec 2026 01:35:34 GMT
COPY dir:d008ef3c2d059c9a5ef63cc6c1c2307ce476eb5a80dc1e29cb2a2f2b13ada626 in C:\openjdk-28 
# Fri, 11 Dec 2026 01:35:41 GMT
RUN echo Verifying install ... 	&& echo   javac --version && javac --version 	&& echo   java --version && java --version 	&& echo Complete.
# Fri, 11 Dec 2026 01:35:41 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:19d474e8e07a14abf46c7d65a8961be5526ae676cfbb43ebf0ac2c3c71b7a3f9`  
		Last Modified: Fri, 11 Dec 2026 00:33:55 GMT  
		Size: 126.7 MB (126655052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8a0783f9ed9d6588771e8d4f57ce22dced2de46c36107323377f857ac98ae5e7`  
		Last Modified: Fri, 11 Dec 2026 01:32:26 GMT  
		Size: 1.1 KB (1070 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4b56bf64a21f29b907911497f6ce3ac5da04ab4eec65fec3ecafac2b26e0fbbc`  
		Last Modified: Fri, 11 Dec 2026 01:35:47 GMT  
		Size: 1.0 KB (1043 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:16c9e1878af4a9c8c7fa537e4bb00dc4dc680c1fc3bde929992b665dd3632711`  
		Last Modified: Fri, 11 Dec 2026 01:35:47 GMT  
		Size: 1.1 KB (1074 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8d63f876d134d439220280f1a2f1f25ef6adaa2d16a01785be9ead4a03a24495`  
		Last Modified: Fri, 11 Dec 2026 01:35:47 GMT  
		Size: 77.2 KB (77158 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f7fd1c190a020293a8685732f2818000d9ff223bd3473b69181eb9e6a10a1a74`  
		Last Modified: Fri, 11 Dec 2026 01:35:45 GMT  
		Size: 1.1 KB (1085 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7b7465478a18556e80337b29a011e176af0229a35da2c9f85f13160edf31ab36`  
		Last Modified: Fri, 11 Dec 2026 01:35:45 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7511fcee0f9d667863de8c857fc1b6fc58ef72fd0d7833035dab402425021bfd`  
		Last Modified: Fri, 11 Dec 2026 01:36:05 GMT  
		Size: 240.9 MB (240856300 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:be99146d92966924a9ccbf4774cfc05f7d1374db04ff2d59dac09276bec21e81`  
		Last Modified: Fri, 11 Dec 2026 01:35:45 GMT  
		Size: 108.4 KB (108417 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:126511538452e15237ee3e8b749dd372047a71254662412bad70e22ddb0bbb8f`  
		Last Modified: Fri, 11 Dec 2026 01:35:45 GMT  
		Size: 1.1 KB (1088 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
