## `eclipse-temurin:17-jre-nanoserver`

```console
$ docker pull eclipse-temurin@sha256:41372f94d9a1a8f2cd549d35f0030d4ba721a115023d6b308fbdc00a8b3e8c23
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34029; amd64
	-	windows version 10.0.20348.6016; amd64

### `eclipse-temurin:17-jre-nanoserver` - windows version 10.0.26100.34029; amd64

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

### `eclipse-temurin:17-jre-nanoserver` - windows version 10.0.20348.6016; amd64

```console
$ docker pull eclipse-temurin@sha256:81281b732beb2dedd12efddc0a6f6f9fb13630d96db0aea03c6db366cdffbfe9
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **170.8 MB (170765228 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fa3425c595cb002c998766676b5565e72fa19fc0dcd812e18aecaec733aa1c2e`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Mon, 07 Dec 2026 01:29:53 GMT
RUN Apply image 10.0.20348.6016
# Tue, 08 Dec 2026 22:50:26 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 23:14:39 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Tue, 08 Dec 2026 23:14:39 GMT
ENV JAVA_HOME=C:\openjdk-17
# Tue, 08 Dec 2026 23:14:40 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 23:14:42 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 23:14:43 GMT
USER ContainerUser
# Tue, 08 Dec 2026 23:14:50 GMT
COPY dir:c1db964b9d9ad1cdad7b409fe6124744d4508a84df92d4def751b6d48c636c0f in C:\openjdk-17 
# Tue, 08 Dec 2026 23:14:52 GMT
RUN echo Verifying install ...     && echo java --version && java --version     && echo Complete.
```

-	Layers:
	-	`sha256:c30dc64c2e3bd5f7d413ae35842a94874dfe4ed5ed13e786d272e29666bba899`  
		Last Modified: Tue, 08 Dec 2026 19:05:37 GMT  
		Size: 126.7 MB (126656363 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:41a3dcb29d8b49289a69b27a5cb5ee0fcc7963e7415df1f450a9f18f79b6a670`  
		Last Modified: Tue, 08 Dec 2026 22:50:46 GMT  
		Size: 1.0 KB (1038 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5c579c0fe47eed794a130fe7a1b243b578bf0eb8cd6c407de159e80e6f8f51c2`  
		Last Modified: Tue, 08 Dec 2026 23:14:58 GMT  
		Size: 1.1 KB (1070 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:52b9c967532812cde7a01441b9132943702ec54d7857fa7193d7fca6cb63364d`  
		Last Modified: Tue, 08 Dec 2026 23:14:58 GMT  
		Size: 1.1 KB (1069 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:112c69ba1d7a11c3ed05b94cd3603dc01fff340fd30f415512c6648fff6a2ee0`  
		Last Modified: Tue, 08 Dec 2026 23:14:56 GMT  
		Size: 1.1 KB (1066 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dcb174136b217e16378ad864bc1b15dac61460d7463c4ed269e85046016f4737`  
		Last Modified: Tue, 08 Dec 2026 23:14:56 GMT  
		Size: 76.5 KB (76453 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e2a721115c00d9d2bde10d1ca7bed98466a34544429d5af53e33ecaaa2958dd7`  
		Last Modified: Tue, 08 Dec 2026 23:14:56 GMT  
		Size: 1.0 KB (1040 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:19ebea23121054bb33c8cd722e0a018d147452f94d046016d1dcc1d291f4d6e1`  
		Last Modified: Tue, 08 Dec 2026 23:15:01 GMT  
		Size: 43.9 MB (43935901 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:de3b27b42eac022638a5425a9fd70e41e25e24aedb610ba000ac9adcbd4f5353`  
		Last Modified: Tue, 08 Dec 2026 23:14:56 GMT  
		Size: 91.2 KB (91228 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
