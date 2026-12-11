## `eclipse-temurin:17-jre-nanoserver`

```console
$ docker pull eclipse-temurin@sha256:4e3a07065a51a684b26958de8260a605c41eced2b6732494da46990ff8ba6fc8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `eclipse-temurin:17-jre-nanoserver` - windows version 10.0.26100.34034; amd64

```console
$ docker pull eclipse-temurin@sha256:318cb566bd6eb85fc1e071e2139d1b139a4703f9e9d5bb98c73a6cb87385698c
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.6 MB (244592190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e61e8ccce8327de8fbb37a2df282d347ef7ae5cdafe2514f12c73aa0f39cd9d`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 20:17:49 GMT
RUN Apply image 10.0.26100.34034
# Fri, 11 Dec 2026 01:38:28 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:38:29 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Fri, 11 Dec 2026 01:38:30 GMT
ENV JAVA_HOME=C:\openjdk-17
# Fri, 11 Dec 2026 01:38:30 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:38:40 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:38:40 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:39:04 GMT
COPY dir:c1db964b9d9ad1cdad7b409fe6124744d4508a84df92d4def751b6d48c636c0f in C:\openjdk-17 
# Fri, 11 Dec 2026 01:39:08 GMT
RUN echo Verifying install ...     && echo java --version && java --version     && echo Complete.
```

-	Layers:
	-	`sha256:c3a87e995b04a1c9a14d50d9ca3dad05d570e0f645c39141879cf0b2dd38c868`  
		Last Modified: Thu, 10 Dec 2026 19:05:24 GMT  
		Size: 200.5 MB (200494499 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:46e117dfa5533ad7eb2b8255ea100827826162adc070e70fcd69d6c1bf412ed5`  
		Last Modified: Fri, 11 Dec 2026 01:39:13 GMT  
		Size: 1.1 KB (1080 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d18325fecf43068efe02d672dc5df5f0e5c80bbede549d144494de7f8e923c73`  
		Last Modified: Fri, 11 Dec 2026 01:39:13 GMT  
		Size: 1.1 KB (1088 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:73191761c34fddf15dbd2de87b94a7b1df2ce29d488a437c6eabc446217a4956`  
		Last Modified: Fri, 11 Dec 2026 01:39:13 GMT  
		Size: 1.0 KB (1007 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c249fecc894f77124ad4e2ffa3af40114c773825fd3fa75ec629d322bbe2a333`  
		Last Modified: Fri, 11 Dec 2026 01:39:12 GMT  
		Size: 1.0 KB (1013 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cbf045ce76d13632cb8f627d56febdbee8dba2d3c9feba679e01e7f631342def`  
		Last Modified: Fri, 11 Dec 2026 01:39:12 GMT  
		Size: 72.0 KB (71964 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:708487bb77281cf249003311399e4c83a57594e4299dcc830ababd198834ab3e`  
		Last Modified: Fri, 11 Dec 2026 01:39:12 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4d3b7d8802c4de31c0f746c73181d1b45d36c1851b3f0a3b4bfa83d79f123812`  
		Last Modified: Fri, 11 Dec 2026 01:39:16 GMT  
		Size: 43.9 MB (43935828 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c0f5112253532d3769843d9a3c8eee3c96af48392754abbe5127495aee8a4035`  
		Last Modified: Fri, 11 Dec 2026 01:39:12 GMT  
		Size: 84.7 KB (84700 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `eclipse-temurin:17-jre-nanoserver` - windows version 10.0.20348.6019; amd64

```console
$ docker pull eclipse-temurin@sha256:aa47a828b24b016505e9087b14fb4bac0bf379d4e43c2106517def3784020dd1
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **170.8 MB (170782540 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c5b9a954027905b52f3f99198a5d8d5a970c919c66c189c2f9ea15d75fc4fba`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 11 Dec 2026 01:31:44 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:31:44 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Fri, 11 Dec 2026 01:31:45 GMT
ENV JAVA_HOME=C:\openjdk-17
# Fri, 11 Dec 2026 01:31:46 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:31:49 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:31:50 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:32:03 GMT
COPY dir:c1db964b9d9ad1cdad7b409fe6124744d4508a84df92d4def751b6d48c636c0f in C:\openjdk-17 
# Fri, 11 Dec 2026 01:32:07 GMT
RUN echo Verifying install ...     && echo java --version && java --version     && echo Complete.
```

-	Layers:
	-	`sha256:19d474e8e07a14abf46c7d65a8961be5526ae676cfbb43ebf0ac2c3c71b7a3f9`  
		Last Modified: Fri, 11 Dec 2026 00:33:55 GMT  
		Size: 126.7 MB (126655052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:763043ef21092acb53075d1bd2a0cce3abefb22cd3a2a3cee9e87a69ad5acaca`  
		Last Modified: Fri, 11 Dec 2026 01:32:13 GMT  
		Size: 1.1 KB (1073 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:152802122d5fb6d8d50890b93ef914f045948413ba5e1273f89258232b328884`  
		Last Modified: Fri, 11 Dec 2026 01:32:13 GMT  
		Size: 1.0 KB (1041 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:eb416625b36f14c95989edc0db3e38f8bdd202d73a8cfc6028ee7f37261db7bc`  
		Last Modified: Fri, 11 Dec 2026 01:32:13 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:03c79178559ace79777ab339e63fdb132cd07cad16509e9c8cacbbce158443af`  
		Last Modified: Fri, 11 Dec 2026 01:32:11 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:387b31abddfb638975d47b0ebfe590893e53fb158bfc7c5519f751ccc0ca2c58`  
		Last Modified: Fri, 11 Dec 2026 01:32:11 GMT  
		Size: 79.0 KB (79026 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:47b0523913cd5c4cf4f82f0536685a96eca5f4cb7c12d89b472edaba301f4556`  
		Last Modified: Fri, 11 Dec 2026 01:32:11 GMT  
		Size: 1.1 KB (1065 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7356a069d8a945494b9e46bb200d737fde5cbfa3ef1f891c43242b862ce5f4a1`  
		Last Modified: Fri, 11 Dec 2026 01:32:16 GMT  
		Size: 43.9 MB (43935961 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:34ac0dbca369cc41b6060328bb58fa04a88c8f9437fbb8021e694e6103ea3fc9`  
		Last Modified: Fri, 11 Dec 2026 01:32:11 GMT  
		Size: 107.2 KB (107201 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
