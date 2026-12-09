## `eclipse-temurin:27-jre-nanoserver`

```console
$ docker pull eclipse-temurin@sha256:76c4aa6adcacd899074aa13439e77bce11b920187fdb50b36841ccd9521ed6ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34029; amd64
	-	windows version 10.0.20348.6016; amd64

### `eclipse-temurin:27-jre-nanoserver` - windows version 10.0.26100.34029; amd64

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

### `eclipse-temurin:27-jre-nanoserver` - windows version 10.0.20348.6016; amd64

```console
$ docker pull eclipse-temurin@sha256:96beed88150eb457311ef955759246792990702e7c83dac85c9dac9d18fd25ae
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **186.2 MB (186159400 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41f7081256cdce0f0eb908b9be194485472bbc76a4cf24c31ddfc9ba4ce62df7`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Mon, 07 Dec 2026 01:29:53 GMT
RUN Apply image 10.0.20348.6016
# Tue, 08 Dec 2026 22:50:38 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 23:15:40 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Tue, 08 Dec 2026 23:15:40 GMT
ENV JAVA_HOME=C:\openjdk-27
# Tue, 08 Dec 2026 23:15:40 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 23:15:42 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 23:15:42 GMT
USER ContainerUser
# Tue, 08 Dec 2026 23:15:46 GMT
COPY dir:32e56c0ed25fea58f5226f134f9afd598e9aed7fba472cb0cc8ef1ee07ad8887 in C:\openjdk-27 
# Tue, 08 Dec 2026 23:15:49 GMT
RUN echo Verifying install ...     && echo java --version && java --version     && echo Complete.
```

-	Layers:
	-	`sha256:c30dc64c2e3bd5f7d413ae35842a94874dfe4ed5ed13e786d272e29666bba899`  
		Last Modified: Tue, 08 Dec 2026 19:05:37 GMT  
		Size: 126.7 MB (126656363 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:794817309fec2fd15adc06b1ee08ec83393e7897c5b7989e6b71ba4a9f1beb19`  
		Last Modified: Tue, 08 Dec 2026 22:50:59 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:35a04c78448214482c0000d98d1953c77f431e541a47989e657bd7ceed08fcdd`  
		Last Modified: Tue, 08 Dec 2026 23:15:55 GMT  
		Size: 1.1 KB (1074 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5b694b7928e72d47963ca9791c8f2f985da23e4ba1f21a55b447922629af9f3a`  
		Last Modified: Tue, 08 Dec 2026 23:15:55 GMT  
		Size: 1.0 KB (1040 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6f22e3b74552ad2323ef2f3c348aa928b457be41fabfabf98504837ecdbf08f9`  
		Last Modified: Tue, 08 Dec 2026 23:15:53 GMT  
		Size: 1.1 KB (1080 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cfefbadf0a64723deea5738d16b1fc23acc528dd6951b3fcc90108e738d6c6fd`  
		Last Modified: Tue, 08 Dec 2026 23:15:53 GMT  
		Size: 77.7 KB (77675 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:18ae3a16437095e334d464309f9b126f53fa276ba6a5fc4eab3be089d7abe3ad`  
		Last Modified: Tue, 08 Dec 2026 23:15:53 GMT  
		Size: 1.1 KB (1081 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3aa71983cb5a731a1779ea8aecc3a9153f73264a8702c7f68e2d0a21872b5776`  
		Last Modified: Tue, 08 Dec 2026 23:16:00 GMT  
		Size: 59.3 MB (59329542 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e780d5df862bbc7c1a8fe1ddc8b4b22ba44576aa8a7a9f4f2238eb798b6c298c`  
		Last Modified: Tue, 08 Dec 2026 23:15:53 GMT  
		Size: 90.5 KB (90468 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
