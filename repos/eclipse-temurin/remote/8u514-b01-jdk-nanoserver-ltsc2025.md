## `eclipse-temurin:8u514-b01-jdk-nanoserver-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:bc1c5ba3cfa067e81fa8ea17e31a94383ba1163dd4747671da85bc8eb3f92ab7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `eclipse-temurin:8u514-b01-jdk-nanoserver-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull eclipse-temurin@sha256:20674533908c44bb934520778f073b724d2c38b08ded3fcdc0aa1a6926b0eb0e
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **302.7 MB (302652283 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ffc6ef6a14f183a42260653dded88f78f286042ec4e59f0e27d79e34caec321`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Sat, 05 Dec 2026 20:30:00 GMT
RUN Apply image 10.0.26100.34029
# Tue, 08 Dec 2026 22:56:35 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 23:14:24 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Tue, 08 Dec 2026 23:14:24 GMT
ENV JAVA_HOME=C:\openjdk-8
# Tue, 08 Dec 2026 23:14:25 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 23:14:26 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 23:14:26 GMT
USER ContainerUser
# Tue, 08 Dec 2026 23:14:51 GMT
COPY dir:6d3980a5bf70eb71b97d122da163340862030eeaf63240d1bc6d3d4a116d5319 in C:\openjdk-8 
# Tue, 08 Dec 2026 23:14:54 GMT
RUN echo Verifying install ...     && echo javac -version && javac -version     && echo java -version && java -version     && echo Complete.
```

-	Layers:
	-	`sha256:2f4bb0f36745013d9f150cc30c193fc12282f83c776d4dbbc6dbcab73a515e60`  
		Last Modified: Tue, 08 Dec 2026 19:05:45 GMT  
		Size: 200.5 MB (200480225 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:699bc2de76c8942729ef247bfbe3d109a0723b9da33e5080385a831047e67cd9`  
		Last Modified: Tue, 08 Dec 2026 22:57:21 GMT  
		Size: 1.0 KB (1035 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c5e30c717a5415a361c67928ce11af90a54a36417d9bfb46f4046b30338869dd`  
		Last Modified: Tue, 08 Dec 2026 23:15:00 GMT  
		Size: 1.0 KB (1032 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2fa3a800b71adaa6d2f32d5306352410b06cd56284743bcf88054861b569c3f9`  
		Last Modified: Tue, 08 Dec 2026 23:15:00 GMT  
		Size: 1.0 KB (1039 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a10f687858f47760f8db934074144f3ecfa4153565a1739066907872f2b92dc4`  
		Last Modified: Tue, 08 Dec 2026 23:14:58 GMT  
		Size: 1.0 KB (1042 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1393697ae21f3e58b09fc82b3560e5f01e17aa7a74e7a9e2e4613f50d096a838`  
		Last Modified: Tue, 08 Dec 2026 23:14:58 GMT  
		Size: 72.0 KB (72024 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:47b73c9963e85468b848dded2f37bb55a4648c82539047d868e7d2efaa1ae800`  
		Last Modified: Tue, 08 Dec 2026 23:14:58 GMT  
		Size: 1.0 KB (1033 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:deb470017a593b482d3abaa93ed277ca0709c2cb84c5899c27b2adae151dc51f`  
		Last Modified: Tue, 08 Dec 2026 23:15:05 GMT  
		Size: 102.0 MB (101980878 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9133452b40b69334253f9e912c2fe7aea0f11f5f545ab8e6be0c1deb11bc6d24`  
		Last Modified: Tue, 08 Dec 2026 23:14:58 GMT  
		Size: 114.0 KB (113975 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
