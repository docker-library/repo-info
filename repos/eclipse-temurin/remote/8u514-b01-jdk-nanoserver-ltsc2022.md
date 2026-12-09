## `eclipse-temurin:8u514-b01-jdk-nanoserver-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:45c0bb37e40ac02f90e2a88526bb12d941fc70850d693853625029a627a21198
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `eclipse-temurin:8u514-b01-jdk-nanoserver-ltsc2022` - windows version 10.0.20348.6016; amd64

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
