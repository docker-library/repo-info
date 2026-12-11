## `eclipse-temurin:25-jdk-nanoserver-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:ec863d9da0fe9ad25d4328c8aa5b77e24d27c39bdfcffbfbc04596bc67672a0f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `eclipse-temurin:25-jdk-nanoserver-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull eclipse-temurin@sha256:5952402bfe87292549d2ef1d414c38cbc2d60fb7ed59f02fda600ae8eb18dfd7
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **338.9 MB (338868727 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea40cecacc566d4336880c6e9f9bd8484b92fd316bf951ce744e65df0b389a72`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 20:17:49 GMT
RUN Apply image 10.0.26100.34034
# Fri, 11 Dec 2026 01:38:07 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:38:08 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Fri, 11 Dec 2026 01:38:08 GMT
ENV JAVA_HOME=C:\openjdk-25
# Fri, 11 Dec 2026 01:38:09 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:38:11 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:38:12 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:38:23 GMT
COPY dir:49028415edc5a0751f2cddd13f228d889916ebf69085ab65d7b60cd3dfcd8476 in C:\openjdk-25 
# Fri, 11 Dec 2026 01:38:29 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Fri, 11 Dec 2026 01:38:30 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c3a87e995b04a1c9a14d50d9ca3dad05d570e0f645c39141879cf0b2dd38c868`  
		Last Modified: Thu, 10 Dec 2026 19:05:24 GMT  
		Size: 200.5 MB (200494499 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e3d4120fa92e484c2793d924685f426affef7e5cfa030aaa4ff1d1ca5047ffb3`  
		Last Modified: Fri, 11 Dec 2026 01:38:36 GMT  
		Size: 1.0 KB (1037 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5f68453d8fad97042dd9b512b3ba4b18d9f0ddd0838b503689a5b7343437e276`  
		Last Modified: Fri, 11 Dec 2026 01:38:36 GMT  
		Size: 1.0 KB (1034 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:17a867437f2a815de9bcefbc8a3c93c0490c75a9a3d072fd8b3c17cd9b01690f`  
		Last Modified: Fri, 11 Dec 2026 01:38:36 GMT  
		Size: 1.0 KB (1032 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:17b2fdb3ebfafe7576fdf8d6109bd20c52da6d798d5fac11b80d8d261ec449c3`  
		Last Modified: Fri, 11 Dec 2026 01:38:35 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:352bd22be41c8fd5027d80314ec1918174d860388d3cb5ca5374fba1c0df9e3d`  
		Last Modified: Fri, 11 Dec 2026 01:38:34 GMT  
		Size: 72.3 KB (72292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c0c60b419bdaefd23ef8d42fd5d74b6d54caff3ff1936ab0f1049699ee19acff`  
		Last Modified: Fri, 11 Dec 2026 01:38:34 GMT  
		Size: 1.1 KB (1070 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e1fc763691f0853ff1a4b088eb0221cd85eaf35c3c19a69a0c6b61b4908301ad`  
		Last Modified: Fri, 11 Dec 2026 01:38:45 GMT  
		Size: 138.2 MB (138183120 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:240f68e65748204d8a3dc4f4ffc3943d57eb62a4c98b4c239cd90f06baf7ba0c`  
		Last Modified: Fri, 11 Dec 2026 01:38:34 GMT  
		Size: 112.6 KB (112564 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:29341ab44a4adf98aa6ff3d6d58d75952156b39161bf07d84111326d5d363582`  
		Last Modified: Fri, 11 Dec 2026 01:38:34 GMT  
		Size: 1.0 KB (1033 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
