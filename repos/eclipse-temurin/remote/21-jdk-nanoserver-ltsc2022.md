## `eclipse-temurin:21-jdk-nanoserver-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:9f223af9d68f206a4f3f867d1846ce5ce112940db253376048ff73f8e00fab71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `eclipse-temurin:21-jdk-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull eclipse-temurin@sha256:e58f9fad4dcff8df7ce2f2f7ca9a58ac5fb0e3e893e42f83338cdec76208fa0c
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **329.1 MB (329095236 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b07f230ee5f478c287960cd36a9c1f5a28dcf4ab21a0cc4abdd16d6649aa389f`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 11 Dec 2026 01:31:29 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:32:16 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Fri, 11 Dec 2026 01:32:16 GMT
ENV JAVA_HOME=C:\openjdk-21
# Fri, 11 Dec 2026 01:32:16 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:32:18 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:32:19 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:32:26 GMT
COPY dir:8d8c3d3e7104bf534f1d71b0f54aee8421122fdb6bdcc0228e5c60177d5ab117 in C:\openjdk-21 
# Fri, 11 Dec 2026 01:32:31 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Fri, 11 Dec 2026 01:32:31 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:19d474e8e07a14abf46c7d65a8961be5526ae676cfbb43ebf0ac2c3c71b7a3f9`  
		Last Modified: Fri, 11 Dec 2026 00:33:55 GMT  
		Size: 126.7 MB (126655052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a36b52fe5f9c9d0b4e755cdbb5a5db567c792a4fd321e93c14ef60107745e1ed`  
		Last Modified: Fri, 11 Dec 2026 01:31:43 GMT  
		Size: 1.1 KB (1081 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5b44fc20700b756c684d0549cc767a93be99514a0c63c991907e5d970cb1f728`  
		Last Modified: Fri, 11 Dec 2026 01:32:37 GMT  
		Size: 1.0 KB (1039 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cdae703913ce7443095db25d4e525844172b5eb5f249137a1e70db84417f59b7`  
		Last Modified: Fri, 11 Dec 2026 01:32:37 GMT  
		Size: 1.1 KB (1074 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:45909c23166a252aeb83f733b578b0bf13bf0e117e03e5afca508760a6d1f679`  
		Last Modified: Fri, 11 Dec 2026 01:32:37 GMT  
		Size: 1.1 KB (1086 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5c6f18b9a79ed70dfb3e60c5b184310c8545e0a006dc9c430662f7f128ce4a82`  
		Last Modified: Fri, 11 Dec 2026 01:32:35 GMT  
		Size: 76.5 KB (76512 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0b4fddd6dc769ab7b4a907edbec6976d1cc606073bd04772a0ed182834283b80`  
		Last Modified: Fri, 11 Dec 2026 01:32:35 GMT  
		Size: 1.1 KB (1079 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d03bf92b3a73b7394c4a9a80d69971f2e2ca5d9760784309b9e7d0c999ff59bc`  
		Last Modified: Fri, 11 Dec 2026 01:32:46 GMT  
		Size: 202.2 MB (202249066 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3a70bf5f4ae8e39c16d26c3c92d099ee96b917db33be597881148903bce7cd72`  
		Last Modified: Fri, 11 Dec 2026 01:32:35 GMT  
		Size: 108.2 KB (108201 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:eb866abf1cee00d42dc588d2a0572044eed0c94e8d45af25c1e10e42509fb754`  
		Last Modified: Fri, 11 Dec 2026 01:32:35 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
