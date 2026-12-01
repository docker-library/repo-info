## `eclipse-temurin:27-jdk-nanoserver-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:08062e7493d2de4d0be318bfabe0bf001005b7dfc40886588482c71c0172505a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.5873; amd64

### `eclipse-temurin:27-jdk-nanoserver-ltsc2022` - windows version 10.0.20348.5873; amd64

```console
$ docker pull eclipse-temurin@sha256:8d9e9f31b0a5a77d6afdafd8882da676a75bed6dab536075e9d82f4e50bb5219
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **266.2 MB (266215566 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc6040787fe0b5b99aa2240fa4ffdfcea69737312d1158f75d42ddf9bc371a32`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Thu, 12 Nov 2026 02:20:28 GMT
RUN Apply image 10.0.20348.5873
# Mon, 30 Nov 2026 20:11:54 GMT
SHELL [cmd /s /c]
# Mon, 30 Nov 2026 20:14:11 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Mon, 30 Nov 2026 20:14:11 GMT
ENV JAVA_HOME=C:\openjdk-27
# Mon, 30 Nov 2026 20:14:12 GMT
USER ContainerAdministrator
# Mon, 30 Nov 2026 20:14:13 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Mon, 30 Nov 2026 20:14:14 GMT
USER ContainerUser
# Mon, 30 Nov 2026 20:14:44 GMT
COPY dir:ecb32b2ebe47c43ddc1d30eb99277ed5b2ecc40f33f418ad6260a072976c4945 in C:\openjdk-27 
# Mon, 30 Nov 2026 20:14:48 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Mon, 30 Nov 2026 20:14:50 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:533f90db12914056d2c2d338afdeb6ce815e38f2a5fdf28be8b9614e39964ffc`  
		Last Modified: Fri, 13 Nov 2026 18:24:32 GMT  
		Size: 126.3 MB (126273899 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f6bde722c83ecba70dbabe4b56dd6032707edc0653649e7212199365510261c1`  
		Last Modified: Mon, 30 Nov 2026 20:13:04 GMT  
		Size: 1.1 KB (1082 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:eed335253ffb3e5bbfd907ab097d2807f00c2f637ce878729a90dc91f9b6882b`  
		Last Modified: Mon, 30 Nov 2026 20:14:55 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:973a51ccf1b1224845210c4a3a1664a300abb8981c307d0d7300d280a5ab9468`  
		Last Modified: Mon, 30 Nov 2026 20:14:55 GMT  
		Size: 1.0 KB (1039 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:39f61dd7b86418782a4c60278c000827defb1141e6beccdc16ae96024a87e1a9`  
		Last Modified: Mon, 30 Nov 2026 20:14:55 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7cd0fba988252ce2a1e9106c4bd3abf5890e09da995a5c223cd22e2709cf3309`  
		Last Modified: Mon, 30 Nov 2026 20:14:54 GMT  
		Size: 76.7 KB (76744 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6f5706432b81f1476e3485ab76edce8c4d1ec7ab5faafd8faccc349c378f5629`  
		Last Modified: Mon, 30 Nov 2026 20:14:54 GMT  
		Size: 1.1 KB (1066 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f8513c6d2baf2c00ecaf8025c6d26fc1a99fd0049167bfa081dac7a8fc6a49b4`  
		Last Modified: Mon, 30 Nov 2026 20:15:05 GMT  
		Size: 139.8 MB (139750014 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5b38462e5cab03054ec1b22b5251cf571f8a5875f802be416f879251a87ac335`  
		Last Modified: Mon, 30 Nov 2026 20:14:54 GMT  
		Size: 108.6 KB (108553 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d4131270aba2e50eb56eb414f757ec62705b19ee34763a480dee6241d1ec049c`  
		Last Modified: Mon, 30 Nov 2026 20:14:54 GMT  
		Size: 1.1 KB (1081 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
