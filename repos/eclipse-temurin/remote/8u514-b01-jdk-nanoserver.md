## `eclipse-temurin:8u514-b01-jdk-nanoserver`

```console
$ docker pull eclipse-temurin@sha256:f62cb31db7e2ae91af4a58924ac92e3763b1a8bc9cefc223e126277effaad965
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34029; amd64
	-	windows version 10.0.20348.6016; amd64

### `eclipse-temurin:8u514-b01-jdk-nanoserver` - windows version 10.0.26100.34029; amd64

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

### `eclipse-temurin:8u514-b01-jdk-nanoserver` - windows version 10.0.20348.6016; amd64

```console
$ docker pull eclipse-temurin@sha256:688770cd996e031a5f6e2282fe71fda8ed21971e1d738fba5047c812260f89ab
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.8 MB (228844731 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a6d9041af84a56656ac7ae839e9c440246731f24ff4cfb14d5cb6960a687dc0`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Mon, 07 Dec 2026 01:29:53 GMT
RUN Apply image 10.0.20348.6016
# Tue, 08 Dec 2026 22:53:20 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 22:53:21 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Tue, 08 Dec 2026 22:53:23 GMT
ENV JAVA_HOME=C:\openjdk-8
# Tue, 08 Dec 2026 22:53:23 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 22:53:34 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 22:53:35 GMT
USER ContainerUser
# Tue, 08 Dec 2026 22:54:16 GMT
COPY dir:6d3980a5bf70eb71b97d122da163340862030eeaf63240d1bc6d3d4a116d5319 in C:\openjdk-8 
# Tue, 08 Dec 2026 22:54:21 GMT
RUN echo Verifying install ...     && echo javac -version && javac -version     && echo java -version && java -version     && echo Complete.
```

-	Layers:
	-	`sha256:c30dc64c2e3bd5f7d413ae35842a94874dfe4ed5ed13e786d272e29666bba899`  
		Last Modified: Tue, 08 Dec 2026 19:05:37 GMT  
		Size: 126.7 MB (126656363 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9806f631d4a30451e9b2fcca45af26a18fce7e1d8fd4a9655600c5044293f33c`  
		Last Modified: Tue, 08 Dec 2026 22:54:27 GMT  
		Size: 1.1 KB (1090 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5c11ca8cd18e0f9e43c4fbcdf2a15d125779f266aef5ea42b839fbfc65d8397f`  
		Last Modified: Tue, 08 Dec 2026 22:54:27 GMT  
		Size: 1.1 KB (1075 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:898294562f1d6c13348cc5b51750c934528a3ddb8b0a26e9fa77a9fa057504f8`  
		Last Modified: Tue, 08 Dec 2026 22:54:27 GMT  
		Size: 1.1 KB (1065 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:105b06c05e8efdc3a68b51b1417f223c80066b8c4823a96f1d58c93a3424703d`  
		Last Modified: Tue, 08 Dec 2026 22:54:25 GMT  
		Size: 1.1 KB (1073 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:188a6551f4e46f0e5bac16fed401b46e976977b1f42b697323d305d1617af878`  
		Last Modified: Tue, 08 Dec 2026 22:54:26 GMT  
		Size: 73.9 KB (73933 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8ca4507a755d86f55ea2e9b5caca3f2026e18a4f21b074849d6be6f3d1fcdbe8`  
		Last Modified: Tue, 08 Dec 2026 22:54:25 GMT  
		Size: 1.1 KB (1070 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:344852c894deb4a8e3a42f8d28ab11a6f12d4f639fb31b5e883336a3d8449ccf`  
		Last Modified: Tue, 08 Dec 2026 22:54:32 GMT  
		Size: 102.0 MB (101980013 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:db104301234c1332f422a6ad4e3dd92a6bbbea90ab12da51893f451c4363ba69`  
		Last Modified: Tue, 08 Dec 2026 22:54:26 GMT  
		Size: 129.0 KB (129049 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
