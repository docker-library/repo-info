## `openjdk:29-ea-1-jdk-nanoserver-ltsc2022`

```console
$ docker pull openjdk@sha256:505b011b2a356a0d9396602ccf226907d5888f2ca4ba388f8d39b831982fc091
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `openjdk:29-ea-1-jdk-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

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
