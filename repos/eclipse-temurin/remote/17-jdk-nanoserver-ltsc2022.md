## `eclipse-temurin:17-jdk-nanoserver-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:a7d0b356d4f916d97289d6618d5122fe6fcf3c8c8bde41d6ed8945d00981180a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `eclipse-temurin:17-jdk-nanoserver-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull eclipse-temurin@sha256:0a42734999f7fb4973ce7f0f4c4ac43133cc20af4ae6b626ffdb2b8b755095fd
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **314.8 MB (314823595 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc4d54ae801133320649805a8986f010b5c1cd957921e3e2ef20b0207565243a`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Mon, 07 Dec 2026 01:29:53 GMT
RUN Apply image 10.0.20348.6016
# Tue, 08 Dec 2026 22:50:41 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 23:14:45 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Tue, 08 Dec 2026 23:14:45 GMT
ENV JAVA_HOME=C:\openjdk-17
# Tue, 08 Dec 2026 23:14:45 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 23:14:47 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 23:14:47 GMT
USER ContainerUser
# Tue, 08 Dec 2026 23:14:54 GMT
COPY dir:ce4f5a82791b09892736751511ac6b2ba1bbd40df1da7006682a8c44df702997 in C:\openjdk-17 
# Tue, 08 Dec 2026 23:14:58 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Tue, 08 Dec 2026 23:14:59 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c30dc64c2e3bd5f7d413ae35842a94874dfe4ed5ed13e786d272e29666bba899`  
		Last Modified: Tue, 08 Dec 2026 19:05:37 GMT  
		Size: 126.7 MB (126656363 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:32ae17b027822ad556f678f08ec90921fe6fecd0d5c1326193cc5e2b45ee170e`  
		Last Modified: Tue, 08 Dec 2026 22:51:03 GMT  
		Size: 1.1 KB (1069 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ab6366f317dcb5ae5562dd877a1cb1d3f77adcb0d7bbc104c0404dbfb4a1b97e`  
		Last Modified: Tue, 08 Dec 2026 23:15:05 GMT  
		Size: 1.1 KB (1066 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0cb01e8d04280e50146ad8e4841613ca20147c48f3b17d79894e5c83e6aaf52a`  
		Last Modified: Tue, 08 Dec 2026 23:15:05 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a14e5fba8f5f6fc5ed0f72e363540d2decacc657cbbd88dab54029e505eae34a`  
		Last Modified: Tue, 08 Dec 2026 23:15:04 GMT  
		Size: 1.1 KB (1067 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:25b3d60e39ee1e3d5a033ec67fd2b8c22d4614546467636370d8c76e41e19764`  
		Last Modified: Tue, 08 Dec 2026 23:15:03 GMT  
		Size: 76.4 KB (76351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9c083cda8691e6c5e7b38d676ae74449c039674653d96e2a6080f9c9ec5c90be`  
		Last Modified: Tue, 08 Dec 2026 23:15:03 GMT  
		Size: 1.1 KB (1078 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0fc4c08e105cb708dae03051c109911ed910156a7b2e1ff2980d666fc8359fd0`  
		Last Modified: Tue, 08 Dec 2026 23:15:13 GMT  
		Size: 188.0 MB (187977993 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b148ad522eb62def4fdef3e34d9699d770fd0b75b770350de18354b9059a4e58`  
		Last Modified: Tue, 08 Dec 2026 23:15:03 GMT  
		Size: 106.5 KB (106525 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b263316347efecdda2a34a4c2443748525fa19d0b21faa5ef45085ed784f7e9b`  
		Last Modified: Tue, 08 Dec 2026 23:15:03 GMT  
		Size: 1.0 KB (1037 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
