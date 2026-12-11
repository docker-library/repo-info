## `openjdk:29-ea-1-jdk-nanoserver`

```console
$ docker pull openjdk@sha256:539e2e712b911f6f93cf20d215552ec00a99e5b14ca2e0eb73264d49c01c63cf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `openjdk:29-ea-1-jdk-nanoserver` - windows version 10.0.26100.34034; amd64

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

### `openjdk:29-ea-1-jdk-nanoserver` - windows version 10.0.20348.6019; amd64

```console
$ docker pull openjdk@sha256:70f5bde2025c290f3cbda0b52d1ff762f2c2f1ccc2bd0f11274991e22f1ac788
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **367.8 MB (367778039 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32bfc6217b4e0efdaeeca8b5c7c9dc7be5a79d1c3497f81f4791df801a120e4e`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 11 Dec 2026 01:31:29 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:35:23 GMT
ENV JAVA_HOME=C:\openjdk-29
# Fri, 11 Dec 2026 01:35:23 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:35:25 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH% 	&& setx /M PATH %JAVA_HOME%\bin;%PATH% 	&& echo Complete.
# Fri, 11 Dec 2026 01:35:25 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:35:25 GMT
ENV JAVA_VERSION=29-ea+1
# Fri, 11 Dec 2026 01:35:34 GMT
COPY dir:64743c5cda5966c4a6ce655625827c86a9fef344ba21e8b9576c4123c3593095 in C:\openjdk-29 
# Fri, 11 Dec 2026 01:35:42 GMT
RUN echo Verifying install ... 	&& echo   javac --version && javac --version 	&& echo   java --version && java --version 	&& echo Complete.
# Fri, 11 Dec 2026 01:35:42 GMT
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
	-	`sha256:25b4d5fd5160f8d2bd1049b41614837d2bb9cf0ee2c6729538c5d1a3cd4859c1`  
		Last Modified: Fri, 11 Dec 2026 01:35:48 GMT  
		Size: 1.0 KB (1040 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5d31be0e324172472719d5685e2c4173bcf9e6ebaa67fb835b558e9fabbc3045`  
		Last Modified: Fri, 11 Dec 2026 01:35:47 GMT  
		Size: 1.1 KB (1066 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2b08cfafbb8d3acdb256526c1ac192f8bc1daeb0760abae5d333e6bb5c641b5e`  
		Last Modified: Fri, 11 Dec 2026 01:35:47 GMT  
		Size: 77.4 KB (77362 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b54fe84ee1e138ee38937a10a4d0ad2710c3f8ee6d5725ab126c2ada7cb4c087`  
		Last Modified: Fri, 11 Dec 2026 01:35:46 GMT  
		Size: 1.1 KB (1082 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1cd74b70fd5fbad4c98b56718ad5004749dac147726fd8966a31677f0866833a`  
		Last Modified: Fri, 11 Dec 2026 01:35:46 GMT  
		Size: 1.1 KB (1072 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:72aae0fd9b557c4a69db147ddb12a4c0bebc2db9a479970112238a44e34b6396`  
		Last Modified: Fri, 11 Dec 2026 01:36:01 GMT  
		Size: 240.9 MB (240930608 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e19b9b33ba2e3fb04311050f41c68f27f5cead06e96831ae1e07f369f7caa9b0`  
		Last Modified: Fri, 11 Dec 2026 01:35:46 GMT  
		Size: 108.6 KB (108603 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:22b60e7c53a722f03017c131634404e4a02071e5ee64e20a051cbae9ce9f0c0e`  
		Last Modified: Fri, 11 Dec 2026 01:35:46 GMT  
		Size: 1.1 KB (1073 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
