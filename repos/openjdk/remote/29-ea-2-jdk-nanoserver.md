## `openjdk:29-ea-2-jdk-nanoserver`

```console
$ docker pull openjdk@sha256:bc2ae8e740db73262aaa1390c35399e036f89aadd8a2cb5c5a8273314a147725
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `openjdk:29-ea-2-jdk-nanoserver` - windows version 10.0.26100.34034; amd64

```console
$ docker pull openjdk@sha256:885c8ca6a753714e97b9ea5edd7dc3f1253c8d8dcb8256974893c3d9fef572a1
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **441.6 MB (441558080 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c4c0c22d0b9ca8c40c92d5d1d3c568c63ebe904a77d716aed5aa377e19f0b76f`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 20:17:49 GMT
RUN Apply image 10.0.26100.34034
# Sat, 12 Dec 2026 00:15:49 GMT
SHELL [cmd /s /c]
# Sat, 12 Dec 2026 00:15:50 GMT
ENV JAVA_HOME=C:\openjdk-29
# Sat, 12 Dec 2026 00:15:50 GMT
USER ContainerAdministrator
# Sat, 12 Dec 2026 00:15:59 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH% 	&& setx /M PATH %JAVA_HOME%\bin;%PATH% 	&& echo Complete.
# Sat, 12 Dec 2026 00:16:00 GMT
USER ContainerUser
# Sat, 12 Dec 2026 00:16:00 GMT
ENV JAVA_VERSION=29-ea+2
# Sat, 12 Dec 2026 00:17:14 GMT
COPY dir:99096fbfe07a6702153b5ed9bc1acbe09e12aca7e7ef33c18004b0c584726ce1 in C:\openjdk-29 
# Sat, 12 Dec 2026 00:17:23 GMT
RUN echo Verifying install ... 	&& echo   javac --version && javac --version 	&& echo   java --version && java --version 	&& echo Complete.
# Sat, 12 Dec 2026 00:17:23 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c3a87e995b04a1c9a14d50d9ca3dad05d570e0f645c39141879cf0b2dd38c868`  
		Last Modified: Thu, 10 Dec 2026 19:05:24 GMT  
		Size: 200.5 MB (200494499 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0c6ef0665fdc12e0d1a0b41f7773c25378f965c30e19a6c2cf06d5784a0cfb12`  
		Last Modified: Sat, 12 Dec 2026 00:17:29 GMT  
		Size: 1.0 KB (1038 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0c965e1e213c26413cd08868bfb989894b927c0c38ef9fda399b4026bbadb6a6`  
		Last Modified: Sat, 12 Dec 2026 00:17:29 GMT  
		Size: 1.1 KB (1087 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e262b5092d38b33929cf958f37bba25ae28b2b4f790c7d7adfc2f310e03da1c5`  
		Last Modified: Sat, 12 Dec 2026 00:17:29 GMT  
		Size: 1.0 KB (1012 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:63d1ae35fb58f1be7e67069252d9886aac44f5dbcec88df3986b1e59f925dcb1`  
		Last Modified: Sat, 12 Dec 2026 00:17:29 GMT  
		Size: 70.1 KB (70122 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fd2fbfc28d0dc84f357a0c13d214b011047d6a6a35c5c7ae6a3bb50bd2e9c7cd`  
		Last Modified: Sat, 12 Dec 2026 00:17:27 GMT  
		Size: 1.0 KB (1010 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5c7619a22ff5aad3ff4bc6c519f1bfa172bdf3cd846009cb183777e2a12c9611`  
		Last Modified: Sat, 12 Dec 2026 00:17:27 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4743dd42cf8f26048bf950618aeb65e2804746f835a55eb5c1afb4feab583c99`  
		Last Modified: Sat, 12 Dec 2026 00:17:44 GMT  
		Size: 240.9 MB (240884636 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a6be40b733070cc8ee2a112791c08056194dbe9c65e29ea296f739b346a3da1d`  
		Last Modified: Sat, 12 Dec 2026 00:17:27 GMT  
		Size: 102.6 KB (102562 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:54ca4f0c2067bd85405ad14eba13ef6f837f75472ddcf9e72f61aca4339471c8`  
		Last Modified: Sat, 12 Dec 2026 00:17:27 GMT  
		Size: 1.1 KB (1070 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `openjdk:29-ea-2-jdk-nanoserver` - windows version 10.0.20348.6019; amd64

```console
$ docker pull openjdk@sha256:fbc90149accdd3b49b54664dfb443574be3b7874ebbc91cc4cdecaae74d212dc
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **367.7 MB (367726458 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ca0c603341454f839c51c268fc3a619fd51421b242d0eeb9b25d21615b90bfb`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Sat, 12 Dec 2026 00:16:04 GMT
SHELL [cmd /s /c]
# Sat, 12 Dec 2026 00:16:05 GMT
ENV JAVA_HOME=C:\openjdk-29
# Sat, 12 Dec 2026 00:16:05 GMT
USER ContainerAdministrator
# Sat, 12 Dec 2026 00:16:18 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH% 	&& setx /M PATH %JAVA_HOME%\bin;%PATH% 	&& echo Complete.
# Sat, 12 Dec 2026 00:16:19 GMT
USER ContainerUser
# Sat, 12 Dec 2026 00:16:19 GMT
ENV JAVA_VERSION=29-ea+2
# Sat, 12 Dec 2026 00:17:35 GMT
COPY dir:99096fbfe07a6702153b5ed9bc1acbe09e12aca7e7ef33c18004b0c584726ce1 in C:\openjdk-29 
# Sat, 12 Dec 2026 00:17:41 GMT
RUN echo Verifying install ... 	&& echo   javac --version && javac --version 	&& echo   java --version && java --version 	&& echo Complete.
# Sat, 12 Dec 2026 00:17:41 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:19d474e8e07a14abf46c7d65a8961be5526ae676cfbb43ebf0ac2c3c71b7a3f9`  
		Last Modified: Fri, 11 Dec 2026 00:33:55 GMT  
		Size: 126.7 MB (126655052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f6d2e2ed4baaa4b16e3247fdf28642715afb62c0ee2365cfd322f676d69a56d7`  
		Last Modified: Sat, 12 Dec 2026 00:17:46 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:23ccce04ed1e65752988685edf905e11ca4fcf2c1e592110aa3ed9c998f47b94`  
		Last Modified: Sat, 12 Dec 2026 00:17:47 GMT  
		Size: 1.0 KB (1042 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:36479dc2f0dabbe1d34c0e3f84d24d3ef9a07f3bcf13d7f41490840bfb54199f`  
		Last Modified: Sat, 12 Dec 2026 00:17:46 GMT  
		Size: 1.1 KB (1069 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bbe753234939537234196127376f32068162847d2edce925a395ed0bd303d7e0`  
		Last Modified: Sat, 12 Dec 2026 00:17:46 GMT  
		Size: 83.3 KB (83262 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8dad870553cde928d00b7e5bc683a3824da5cb78c47f4afc45809cfc4bf0f29f`  
		Last Modified: Sat, 12 Dec 2026 00:17:45 GMT  
		Size: 1.1 KB (1067 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dea7db2f1e1de79ff6cf283cc54244c00c9ad604e8d92a080e950548835d60b5`  
		Last Modified: Sat, 12 Dec 2026 00:17:45 GMT  
		Size: 1.1 KB (1082 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ac6ca20ed65b8dfcaab5ca88940f37da56661505fccd7e20284f265c121befde`  
		Last Modified: Sat, 12 Dec 2026 00:18:00 GMT  
		Size: 240.9 MB (240884679 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6726235948d364422da1a5f9088a162023ee2a332af5787bef0a5b842e812163`  
		Last Modified: Sat, 12 Dec 2026 00:17:45 GMT  
		Size: 97.0 KB (97046 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:76d64fa380932089ddf3a7692732e8ceb58948cb37e804c676d6815773af457e`  
		Last Modified: Sat, 12 Dec 2026 00:17:45 GMT  
		Size: 1.1 KB (1082 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
