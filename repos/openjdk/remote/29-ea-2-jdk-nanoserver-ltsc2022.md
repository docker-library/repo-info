## `openjdk:29-ea-2-jdk-nanoserver-ltsc2022`

```console
$ docker pull openjdk@sha256:faa42431708856810cfa6f0fd409a0fcf3e0845241dfbf2a26c20d1e0ae50e1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `openjdk:29-ea-2-jdk-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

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
