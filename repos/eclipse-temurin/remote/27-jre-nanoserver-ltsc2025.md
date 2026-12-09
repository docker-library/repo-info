## `eclipse-temurin:27-jre-nanoserver-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:34fc4cffc1912f0acbba6ad1889fbc97a1c1ecf7dc6ed1e1606b077f1e691bb4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `eclipse-temurin:27-jre-nanoserver-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull eclipse-temurin@sha256:911a6c0a240a9761144abe262a7b1d0053e9e35e2223d84bd9ca3cf321949597
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **260.0 MB (260000095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:656ebb44001fa789b75a7d5b7515d20d16b226d5866bc9bd8142e9cf37869539`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Sat, 05 Dec 2026 20:30:00 GMT
RUN Apply image 10.0.26100.34029
# Tue, 08 Dec 2026 22:56:46 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 23:14:32 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Tue, 08 Dec 2026 23:14:32 GMT
ENV JAVA_HOME=C:\openjdk-27
# Tue, 08 Dec 2026 23:14:32 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 23:14:34 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 23:14:34 GMT
USER ContainerUser
# Tue, 08 Dec 2026 23:14:44 GMT
COPY dir:32e56c0ed25fea58f5226f134f9afd598e9aed7fba472cb0cc8ef1ee07ad8887 in C:\openjdk-27 
# Tue, 08 Dec 2026 23:14:47 GMT
RUN echo Verifying install ...     && echo java --version && java --version     && echo Complete.
```

-	Layers:
	-	`sha256:2f4bb0f36745013d9f150cc30c193fc12282f83c776d4dbbc6dbcab73a515e60`  
		Last Modified: Tue, 08 Dec 2026 19:05:45 GMT  
		Size: 200.5 MB (200480225 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9591a187af82bd92454a58a8ebe578b60011c34005f882dcd62c81a1e0363302`  
		Last Modified: Tue, 08 Dec 2026 22:57:16 GMT  
		Size: 1.1 KB (1065 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5cd538a2649db43c01f8059661d050d5844c7d0e6ed65fe8d3187c00d8a6cf22`  
		Last Modified: Tue, 08 Dec 2026 23:14:53 GMT  
		Size: 1.0 KB (1035 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ac784aa2ef034455566c31a1bb8280baeee9df3635c8b4cfef2908812be7f950`  
		Last Modified: Tue, 08 Dec 2026 23:14:53 GMT  
		Size: 1.0 KB (1048 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0ab4a55ea54b6b11b2e63d24c5dd1b0959a5846879bf92d6889d332b48c668e2`  
		Last Modified: Tue, 08 Dec 2026 23:14:51 GMT  
		Size: 1.0 KB (1009 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f5ec7a2e9c361baf00477dc85630c0502b4c2fb94ed2e45297c88ef80bbd8748`  
		Last Modified: Tue, 08 Dec 2026 23:14:51 GMT  
		Size: 72.0 KB (71962 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6294d3750b3efd0273f3822258aa0c83c1fb8a7d1567e13d2cd98f3f7ea8fa74`  
		Last Modified: Tue, 08 Dec 2026 23:14:51 GMT  
		Size: 1.0 KB (1038 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9b925dc54951d10471c295bfb90f09470c4b11a52cde135a9ebad69d9c305651`  
		Last Modified: Tue, 08 Dec 2026 23:14:58 GMT  
		Size: 59.3 MB (59328739 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3915aeb0544d33490a48058c2187e91c2e65942c62eb39caa43037cb52503ae7`  
		Last Modified: Tue, 08 Dec 2026 23:14:51 GMT  
		Size: 114.0 KB (113974 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
