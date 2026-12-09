## `eclipse-temurin:17-jre-nanoserver-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:6769ea665de3dba961b67992eec7b65ba841cd06c6a3841b2cb182e040e1c686
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `eclipse-temurin:17-jre-nanoserver-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull eclipse-temurin@sha256:f2904a094a2262be78f88db22ea347cca20f23a5eb90ffcaa54ad1fcfb63f46c
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.6 MB (244595860 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f70ad401958b2ae7b318986d1fca0f804af576d0b12961b45cc13ccc920b0ff`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Sat, 05 Dec 2026 20:30:00 GMT
RUN Apply image 10.0.26100.34029
# Tue, 08 Dec 2026 22:56:46 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 22:56:47 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Tue, 08 Dec 2026 22:56:47 GMT
ENV JAVA_HOME=C:\openjdk-17
# Tue, 08 Dec 2026 22:56:47 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 22:56:54 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 22:56:54 GMT
USER ContainerUser
# Tue, 08 Dec 2026 22:57:06 GMT
COPY dir:c1db964b9d9ad1cdad7b409fe6124744d4508a84df92d4def751b6d48c636c0f in C:\openjdk-17 
# Tue, 08 Dec 2026 22:57:11 GMT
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
	-	`sha256:57b35132e7b19126d992ed23731d8c90fc7d0f52d53ba22438ec2966c061217f`  
		Last Modified: Tue, 08 Dec 2026 22:57:16 GMT  
		Size: 1.0 KB (1039 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c5d950f500e6d5fe1f5d888a0676ee6fc096b8e88b7534d095bfda73a7f8031e`  
		Last Modified: Tue, 08 Dec 2026 22:57:16 GMT  
		Size: 1.0 KB (1038 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:76cdb85fee78d56d7dd9000a0c051e633be3bd289f3a931668c5aed0ab98b0e5`  
		Last Modified: Tue, 08 Dec 2026 22:57:15 GMT  
		Size: 1.0 KB (1040 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9fbd9b429a1053b69b197683f3fc823717a9555e1eef527ec8ff44e86ebf3394`  
		Last Modified: Tue, 08 Dec 2026 22:57:15 GMT  
		Size: 71.7 KB (71658 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e9f8a5b63ed9356d80da4640369002ee7d51487a65530b0848de5f1480f17714`  
		Last Modified: Tue, 08 Dec 2026 22:57:15 GMT  
		Size: 1.1 KB (1051 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6a51528b24f818ed71bb7dcb9c7091ba0149d38cf8e133f3deef72113fc996f6`  
		Last Modified: Tue, 08 Dec 2026 22:57:20 GMT  
		Size: 43.9 MB (43935864 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a8c0d2f37fc121aab037b1dc322d3cc0e05abdda9fc3ddc07b08a601df4987d1`  
		Last Modified: Tue, 08 Dec 2026 22:57:15 GMT  
		Size: 102.9 KB (102880 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
