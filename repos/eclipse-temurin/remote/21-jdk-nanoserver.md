## `eclipse-temurin:21-jdk-nanoserver`

```console
$ docker pull eclipse-temurin@sha256:f4b0280c3ce916992cc1919de92637983a34e544dbd86e9256375722700b436d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `eclipse-temurin:21-jdk-nanoserver` - windows version 10.0.26100.34034; amd64

```console
$ docker pull eclipse-temurin@sha256:53f91f29e1fad892b50f731bfaa04ade24ba3fed35e019edb8f54a61255c4a97
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **402.9 MB (402924538 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1a894ec44b63931489ac4b589b02cce50a76e8de6fae255f124a492f69f4e63`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 20:17:49 GMT
RUN Apply image 10.0.26100.34034
# Fri, 11 Dec 2026 01:38:21 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:38:22 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Fri, 11 Dec 2026 01:38:22 GMT
ENV JAVA_HOME=C:\openjdk-21
# Fri, 11 Dec 2026 01:38:22 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:38:28 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:38:28 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:38:47 GMT
COPY dir:8d8c3d3e7104bf534f1d71b0f54aee8421122fdb6bdcc0228e5c60177d5ab117 in C:\openjdk-21 
# Fri, 11 Dec 2026 01:38:54 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Fri, 11 Dec 2026 01:38:54 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c3a87e995b04a1c9a14d50d9ca3dad05d570e0f645c39141879cf0b2dd38c868`  
		Last Modified: Thu, 10 Dec 2026 19:05:24 GMT  
		Size: 200.5 MB (200494499 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9baf9ac76184ecca237f8c70544bfd668c80a5416f615fcf2fc9a6eefedba472`  
		Last Modified: Fri, 11 Dec 2026 01:39:00 GMT  
		Size: 1.1 KB (1068 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:31199ec732a2fcd6c5624ce9a61385425418ca9f4c205f81ab388ee3cd245448`  
		Last Modified: Fri, 11 Dec 2026 01:39:00 GMT  
		Size: 1.0 KB (1032 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9ff50e3764ff9226db0dd5d433f46181988c63a50b5aa092f96be5a03e5cb73a`  
		Last Modified: Fri, 11 Dec 2026 01:39:00 GMT  
		Size: 1.0 KB (1010 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:aa7b98b32fb51f026eec0555201afb7db40694156f1855970b6730d89aaee550`  
		Last Modified: Fri, 11 Dec 2026 01:39:00 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:210dc7159b809545411a877370b7d1af4827f85a31c7d304e79b48609c06c2b4`  
		Last Modified: Fri, 11 Dec 2026 01:38:58 GMT  
		Size: 71.0 KB (70955 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2e3cd7283c85d6bd1e2d58f5422110bc7a2a1b56e013e2a6bd34f21574d0e724`  
		Last Modified: Fri, 11 Dec 2026 01:38:58 GMT  
		Size: 1.0 KB (1010 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:faced87cc91bb2b6ff7a5138df24aaf3afe7fa9d3e68daf75395e3f19f3ff3c8`  
		Last Modified: Fri, 11 Dec 2026 01:39:10 GMT  
		Size: 202.2 MB (202249254 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:df27d7bd1b66c5df9070dd9311c36ec11e2a6ffad63448884a3804a8e0fdd758`  
		Last Modified: Fri, 11 Dec 2026 01:38:58 GMT  
		Size: 103.7 KB (103664 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:739f6815e1345c1e15cd4c985627108519d14495ef1d3fe092c7032016418040`  
		Last Modified: Fri, 11 Dec 2026 01:38:58 GMT  
		Size: 1.0 KB (1035 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `eclipse-temurin:21-jdk-nanoserver` - windows version 10.0.20348.6019; amd64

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
