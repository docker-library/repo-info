## `openjdk:29-ea-1-jdk-nanoserver-ltsc2025`

```console
$ docker pull openjdk@sha256:6767f7dad77f521b2feec5c7106b5f11928dcaa403b581cbcf1649869530a1b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `openjdk:29-ea-1-jdk-nanoserver-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull openjdk@sha256:ed5615386662dc16ab3894404e7fcfcbfa17efbcb4077acb01b7f5a0a4491757
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **441.6 MB (441615985 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:acd818615f43d64682ebfb8bd1adbf3e8aa9a90ba2d3d92098b390dad1fd5ef4`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 20:17:49 GMT
RUN Apply image 10.0.26100.34034
# Fri, 11 Dec 2026 01:36:31 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:39:26 GMT
ENV JAVA_HOME=C:\openjdk-29
# Fri, 11 Dec 2026 01:39:26 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:39:27 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH% 	&& setx /M PATH %JAVA_HOME%\bin;%PATH% 	&& echo Complete.
# Fri, 11 Dec 2026 01:39:28 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:39:28 GMT
ENV JAVA_VERSION=29-ea+1
# Fri, 11 Dec 2026 01:39:42 GMT
COPY dir:64743c5cda5966c4a6ce655625827c86a9fef344ba21e8b9576c4123c3593095 in C:\openjdk-29 
# Fri, 11 Dec 2026 01:39:47 GMT
RUN echo Verifying install ... 	&& echo   javac --version && javac --version 	&& echo   java --version && java --version 	&& echo Complete.
# Fri, 11 Dec 2026 01:39:47 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c3a87e995b04a1c9a14d50d9ca3dad05d570e0f645c39141879cf0b2dd38c868`  
		Last Modified: Thu, 10 Dec 2026 19:05:24 GMT  
		Size: 200.5 MB (200494499 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7196a53b847debf0c075e0cf02cbc68d3403719597a6564cc442e6259a900215`  
		Last Modified: Fri, 11 Dec 2026 01:37:05 GMT  
		Size: 1.0 KB (1040 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:062b49071a11ce619cd24ea6788f0315f5a7347f77e4eb1f363250942d21b59f`  
		Last Modified: Fri, 11 Dec 2026 01:39:53 GMT  
		Size: 1.0 KB (1012 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2096addf2c3ce13e3e824e445de84c9d55d99ff1e820bc228fe02bfc8ad7faa1`  
		Last Modified: Fri, 11 Dec 2026 01:39:53 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f924070a988489db7e319631710d1ec6247c94054ce18bf6149ee24555a79bd7`  
		Last Modified: Fri, 11 Dec 2026 01:39:53 GMT  
		Size: 72.0 KB (71958 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c70b561a836fcaacd457f6df5655386092d7cc51582fef77b1d1e76351b634ab`  
		Last Modified: Fri, 11 Dec 2026 01:39:51 GMT  
		Size: 1.0 KB (1038 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:523a630d69caaa095308e80764ec3bfe507fa06053331326cfd14e5e4c8cd308`  
		Last Modified: Fri, 11 Dec 2026 01:39:51 GMT  
		Size: 1.0 KB (1042 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:579b7c5643e13081a50872aa8f3e805abc2311206d125aa2a460842fb324d597`  
		Last Modified: Fri, 11 Dec 2026 01:40:07 GMT  
		Size: 240.9 MB (240930699 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:35a4cb5c92fdf514a87670280040c0a9e42fa9f318f201ddf93d8b7013494e3e`  
		Last Modified: Fri, 11 Dec 2026 01:39:51 GMT  
		Size: 112.7 KB (112651 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e038f28ef53eac4acea18b703f7a7f3fd7cb4829970ada3bd006fd8703439b84`  
		Last Modified: Fri, 11 Dec 2026 01:39:51 GMT  
		Size: 1.0 KB (1035 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
