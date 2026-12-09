## `openjdk:29-ea-1-jdk-nanoserver-ltsc2025`

```console
$ docker pull openjdk@sha256:89b2abd378a3ad6740bcb35a30685ed7113b59f03b6552ce44ae7e9315707319
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `openjdk:29-ea-1-jdk-nanoserver-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull openjdk@sha256:7be6612b5e9f5d3b3fb61d142d5ac4037dc37dffdd6ef3ebec2a161ea4c51eb8
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **441.6 MB (441602375 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67223deae509dc0ac0448f6d1bc69b3e3ef33c3f6eebd44cd4cb0720f5f96bec`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Sat, 05 Dec 2026 20:30:00 GMT
RUN Apply image 10.0.26100.34029
# Tue, 08 Dec 2026 22:56:35 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 23:15:51 GMT
ENV JAVA_HOME=C:\openjdk-29
# Tue, 08 Dec 2026 23:15:51 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 23:15:52 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH% 	&& setx /M PATH %JAVA_HOME%\bin;%PATH% 	&& echo Complete.
# Tue, 08 Dec 2026 23:15:53 GMT
USER ContainerUser
# Tue, 08 Dec 2026 23:15:53 GMT
ENV JAVA_VERSION=29-ea+1
# Tue, 08 Dec 2026 23:16:11 GMT
COPY dir:64743c5cda5966c4a6ce655625827c86a9fef344ba21e8b9576c4123c3593095 in C:\openjdk-29 
# Tue, 08 Dec 2026 23:16:17 GMT
RUN echo Verifying install ... 	&& echo   javac --version && javac --version 	&& echo   java --version && java --version 	&& echo Complete.
# Tue, 08 Dec 2026 23:16:17 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:2f4bb0f36745013d9f150cc30c193fc12282f83c776d4dbbc6dbcab73a515e60`  
		Last Modified: Tue, 08 Dec 2026 19:05:45 GMT  
		Size: 200.5 MB (200480225 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:699bc2de76c8942729ef247bfbe3d109a0723b9da33e5080385a831047e67cd9`  
		Last Modified: Tue, 08 Dec 2026 22:57:21 GMT  
		Size: 1.0 KB (1035 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b45db9d870b9a64025e36ee5fb069429afbe2a9582889de90a8d1057c10d8e46`  
		Last Modified: Tue, 08 Dec 2026 23:16:23 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:103bf7d592f088a569ae516262d93b5a0e243a069790e8ecca17f5acb87d9f4e`  
		Last Modified: Tue, 08 Dec 2026 23:16:23 GMT  
		Size: 1.0 KB (1039 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2e29e5ca2de62ccd6df042094a637bbf2d38edec3bfbaad0fcd3ceefa401d8de`  
		Last Modified: Tue, 08 Dec 2026 23:16:23 GMT  
		Size: 72.0 KB (71979 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b5c5872caaa210bb0cca26f88c4e5abb0d100e7095018a8edfdffed0c38f7d8e`  
		Last Modified: Tue, 08 Dec 2026 23:16:21 GMT  
		Size: 1.1 KB (1062 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c679c6f8f14c7a8f3cd94525b950a1758abf65693c62b41a274aec51a8b8fc8d`  
		Last Modified: Tue, 08 Dec 2026 23:16:21 GMT  
		Size: 1.0 KB (1034 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fe7f3b110d845fc1a4b94ec4d32f0abc1d322143e2b613c71ba47f98abe34cc2`  
		Last Modified: Tue, 08 Dec 2026 23:16:38 GMT  
		Size: 240.9 MB (240930661 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:696a4c6322f47818cd19b092f44e8be663d2d41e56a14e3e43734c469a558eea`  
		Last Modified: Tue, 08 Dec 2026 23:16:21 GMT  
		Size: 113.2 KB (113237 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:21e1c7071e0cb4fb32eee3e68dbf6632a6fb05dc292d565aeb33d3473b7d7fd0`  
		Last Modified: Tue, 08 Dec 2026 23:16:21 GMT  
		Size: 1.1 KB (1059 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
