## `openjdk:28-ea-27-jdk-nanoserver`

```console
$ docker pull openjdk@sha256:9e4ab452e90824036fd90fe530590db3e15bf4f81f826e1fffe89fab358f6e3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `openjdk:28-ea-27-jdk-nanoserver` - windows version 10.0.26100.34034; amd64

```console
$ docker pull openjdk@sha256:163ee1d3480a7ad98576e1536dfea33d7f84f488cd54d57107640e983c277142
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **441.5 MB (441541780 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07b5b68953f8d66459dfd61a9431689b35cba66a15c324050560ff7dee662674`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 20:17:49 GMT
RUN Apply image 10.0.26100.34034
# Fri, 11 Dec 2026 01:38:09 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:39:13 GMT
ENV JAVA_HOME=C:\openjdk-28
# Fri, 11 Dec 2026 01:39:14 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:39:15 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH% 	&& setx /M PATH %JAVA_HOME%\bin;%PATH% 	&& echo Complete.
# Fri, 11 Dec 2026 01:39:16 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:39:16 GMT
ENV JAVA_VERSION=28-ea+27
# Fri, 11 Dec 2026 01:39:29 GMT
COPY dir:d008ef3c2d059c9a5ef63cc6c1c2307ce476eb5a80dc1e29cb2a2f2b13ada626 in C:\openjdk-28 
# Fri, 11 Dec 2026 01:39:34 GMT
RUN echo Verifying install ... 	&& echo   javac --version && javac --version 	&& echo   java --version && java --version 	&& echo Complete.
# Fri, 11 Dec 2026 01:39:35 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c3a87e995b04a1c9a14d50d9ca3dad05d570e0f645c39141879cf0b2dd38c868`  
		Last Modified: Thu, 10 Dec 2026 19:05:24 GMT  
		Size: 200.5 MB (200494499 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:437ac60b7aa58d083b462137f074ea28612ed3b919617b29befe93e5af24f920`  
		Last Modified: Fri, 11 Dec 2026 01:38:40 GMT  
		Size: 1.0 KB (1007 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:63f6f7359d04eba68b0f17dbf1fd86600f3b956cba6b08411b4605f43facbff3`  
		Last Modified: Fri, 11 Dec 2026 01:39:40 GMT  
		Size: 1.0 KB (1039 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c645c96f11098d79242b8ea6ff3cbbafa5170c6cf64411ef49076eb81e5a5432`  
		Last Modified: Fri, 11 Dec 2026 01:39:40 GMT  
		Size: 1.0 KB (1043 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dd0c10fa4a891bc8d962b2f4b172ae182f9d34dab890fe3c62df9988a0790272`  
		Last Modified: Fri, 11 Dec 2026 01:39:40 GMT  
		Size: 72.5 KB (72464 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:801b20e51eb825c22f7e645b05e333b320655c1aff7eda977e8b8eb573bff96c`  
		Last Modified: Fri, 11 Dec 2026 01:39:39 GMT  
		Size: 1.0 KB (1010 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:91e84e83c1f92d5bf02f46caf4a8250b984e70eea8914f42e06dfb722df80120`  
		Last Modified: Fri, 11 Dec 2026 01:39:39 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fa7a4aedbb7a1ce44eeb1488313025472e10142eaa0d0220ddb013cb7c18cf74`  
		Last Modified: Fri, 11 Dec 2026 01:39:57 GMT  
		Size: 240.9 MB (240856328 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5af31e983881f9c48304624dddbb0f358672953e8e213765610a443515999bbd`  
		Last Modified: Fri, 11 Dec 2026 01:39:39 GMT  
		Size: 112.4 KB (112370 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:553bfad05ca3ece4a55d9afb712f3fb863e61596527dff2ae78f8bc2139ea8c3`  
		Last Modified: Fri, 11 Dec 2026 01:39:39 GMT  
		Size: 1.0 KB (1009 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `openjdk:28-ea-27-jdk-nanoserver` - windows version 10.0.20348.6019; amd64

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
