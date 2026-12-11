## `eclipse-temurin:25-jdk-nanoserver-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:aa130ffd94f2fcb5528c6503aa2c94448043c05b2818ddb54eaee6a9028cd263
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `eclipse-temurin:25-jdk-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull eclipse-temurin@sha256:9c3a8d75003601b82e29de4eb0097d5a65dd6939ad872e2eea8d32b59a6cac78
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **265.0 MB (265030186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf2fdf256f50da48b5c0b6d3642b8cfadb3bd2d35726a6c6a5dfab61d6cc063e`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 11 Dec 2026 01:31:23 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:32:30 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Fri, 11 Dec 2026 01:32:30 GMT
ENV JAVA_HOME=C:\openjdk-25
# Fri, 11 Dec 2026 01:32:30 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:32:32 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:32:32 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:32:37 GMT
COPY dir:49028415edc5a0751f2cddd13f228d889916ebf69085ab65d7b60cd3dfcd8476 in C:\openjdk-25 
# Fri, 11 Dec 2026 01:32:42 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Fri, 11 Dec 2026 01:32:42 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:19d474e8e07a14abf46c7d65a8961be5526ae676cfbb43ebf0ac2c3c71b7a3f9`  
		Last Modified: Fri, 11 Dec 2026 00:33:55 GMT  
		Size: 126.7 MB (126655052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:113e2ac16564d01c52571558dad8b8dde10f68e80b823539e73b458f745b4930`  
		Last Modified: Fri, 11 Dec 2026 01:31:54 GMT  
		Size: 1.1 KB (1071 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:542300ca4ade3cb584a8b6d3afc0333121e1e3adc6ccc7150b827805d4f90f09`  
		Last Modified: Fri, 11 Dec 2026 01:32:48 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e1716a8dc6a4c8e193ce09818b22f61ee5605fddcd8c155367dae33dc9b49461`  
		Last Modified: Fri, 11 Dec 2026 01:32:48 GMT  
		Size: 1.1 KB (1073 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:53d057e7d7070f48f56535da6415f00dbb00828aced49b735edc5adadaca1cfe`  
		Last Modified: Fri, 11 Dec 2026 01:32:48 GMT  
		Size: 1.0 KB (1042 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:902855ebfe5fcec34bf5a7534b1901c37c6dc19cc15d3bfde361d25f8604be14`  
		Last Modified: Fri, 11 Dec 2026 01:32:47 GMT  
		Size: 77.6 KB (77634 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9c2d61c3f520ca49423ec01f7ff6c75faf9e94eff507f50d2bcf078deaa1654c`  
		Last Modified: Fri, 11 Dec 2026 01:32:46 GMT  
		Size: 1.0 KB (1043 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:83d5ba233ef08dbfd077fa5f90b9939d61c1c1eef55629101af8b3215f22b6be`  
		Last Modified: Fri, 11 Dec 2026 01:32:57 GMT  
		Size: 138.2 MB (138182539 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e58b50bdc1ec454500c011a9eda76df6af1dcee04ecebf62221b76b73a39aafa`  
		Last Modified: Fri, 11 Dec 2026 01:32:46 GMT  
		Size: 108.7 KB (108650 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a1985646b0a12f77501c401d7b788120c44c0300945c10810d53405223177488`  
		Last Modified: Fri, 11 Dec 2026 01:32:46 GMT  
		Size: 1.0 KB (1038 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
