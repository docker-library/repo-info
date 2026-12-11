## `eclipse-temurin:17-jdk-nanoserver-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:930d97e3c1ab25d1ad4c1668c0acd65ad689b577bcfc67ff51c101313891443c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `eclipse-temurin:17-jdk-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull eclipse-temurin@sha256:6eda4222f5e472374914e34c293c51b4932495c38ce6e66099f279f70397118a
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **314.8 MB (314822387 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d1e53b87bfa0054fe4240d365e87a9a5ead68122ddee573215f13629053371e`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 11 Dec 2026 01:32:06 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:32:06 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Fri, 11 Dec 2026 01:32:06 GMT
ENV JAVA_HOME=C:\openjdk-17
# Fri, 11 Dec 2026 01:32:07 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:32:09 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:32:09 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:32:15 GMT
COPY dir:ce4f5a82791b09892736751511ac6b2ba1bbd40df1da7006682a8c44df702997 in C:\openjdk-17 
# Fri, 11 Dec 2026 01:32:20 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Fri, 11 Dec 2026 01:32:20 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:19d474e8e07a14abf46c7d65a8961be5526ae676cfbb43ebf0ac2c3c71b7a3f9`  
		Last Modified: Fri, 11 Dec 2026 00:33:55 GMT  
		Size: 126.7 MB (126655052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8a0783f9ed9d6588771e8d4f57ce22dced2de46c36107323377f857ac98ae5e7`  
		Last Modified: Fri, 11 Dec 2026 01:32:26 GMT  
		Size: 1.1 KB (1070 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d0ce98be87020f14452dcee91839513f346a12538dd6e602e2cf1ac814289146`  
		Last Modified: Fri, 11 Dec 2026 01:32:26 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5be9e8758f348f1dc3ece845572c0ccc5785b0d0f2c54f956121eab3d30805d8`  
		Last Modified: Fri, 11 Dec 2026 01:32:26 GMT  
		Size: 1.1 KB (1070 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2943d327b5e967badd5f9b61a830a281dccb6f5aa717fb510a1b1a71c8b65915`  
		Last Modified: Fri, 11 Dec 2026 01:32:26 GMT  
		Size: 1.1 KB (1067 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fc9e9615a686d85c137c9067fa4df0c18029ff553be1be8313fb1349a5379c4c`  
		Last Modified: Fri, 11 Dec 2026 01:32:24 GMT  
		Size: 75.4 KB (75395 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1d5cf22ab472666bb37448b1c967b3d90c6aec7faedfab598baa3e83303e4691`  
		Last Modified: Fri, 11 Dec 2026 01:32:24 GMT  
		Size: 1.1 KB (1066 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:80e2aa21a31dbf90a13e3ca360269d35de57e37e3d86cb7c31f9f44f217601d8`  
		Last Modified: Fri, 11 Dec 2026 01:32:36 GMT  
		Size: 188.0 MB (187978156 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d1427e6ab6da370c8f16e87e49a50c5f3abd79757617b06469ec7500f2f7995d`  
		Last Modified: Fri, 11 Dec 2026 01:32:25 GMT  
		Size: 107.4 KB (107372 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:96ff9c28883d2288418939b1e6cc1dfc463f3b7821824d170177b7362b13cd65`  
		Last Modified: Fri, 11 Dec 2026 01:32:24 GMT  
		Size: 1.1 KB (1062 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
