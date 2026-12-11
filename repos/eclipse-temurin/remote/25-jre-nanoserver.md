## `eclipse-temurin:25-jre-nanoserver`

```console
$ docker pull eclipse-temurin@sha256:2080a5369fdffe7380c3100d308617905adadc68a76aec6e0159d21194959bf0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `eclipse-temurin:25-jre-nanoserver` - windows version 10.0.26100.34034; amd64

```console
$ docker pull eclipse-temurin@sha256:d788035d1c1af66b6f3caba3ed23f23ea51083d95095dff35cc507ca6cef03a4
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259442071 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c78611c1c23591bdad946153f6d770a93d0f35b330a6c470560552faec96da71`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 20:17:49 GMT
RUN Apply image 10.0.26100.34034
# Fri, 11 Dec 2026 01:38:09 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:38:10 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Fri, 11 Dec 2026 01:38:10 GMT
ENV JAVA_HOME=C:\openjdk-25
# Fri, 11 Dec 2026 01:38:11 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:38:13 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:38:13 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:38:31 GMT
COPY dir:a2dd945b0f9a944170524a68331b1523a88a4eded6b92e0ff90045e775cb8986 in C:\openjdk-25 
# Fri, 11 Dec 2026 01:38:34 GMT
RUN echo Verifying install ...     && echo java --version && java --version     && echo Complete.
```

-	Layers:
	-	`sha256:c3a87e995b04a1c9a14d50d9ca3dad05d570e0f645c39141879cf0b2dd38c868`  
		Last Modified: Thu, 10 Dec 2026 19:05:24 GMT  
		Size: 200.5 MB (200494499 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:437ac60b7aa58d083b462137f074ea28612ed3b919617b29befe93e5af24f920`  
		Last Modified: Fri, 11 Dec 2026 01:38:40 GMT  
		Size: 1.0 KB (1007 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8c240ba760689d862dbfcddf35118c674714d648e17e5eadc89e624c47060bb9`  
		Last Modified: Fri, 11 Dec 2026 01:38:40 GMT  
		Size: 1.0 KB (1031 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9ff88ff40c28437cc14a73920f8fd504821891b846fb1e4c344a57670a6da830`  
		Last Modified: Fri, 11 Dec 2026 01:38:40 GMT  
		Size: 1.0 KB (1013 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c0cd4fd3b2f97c2e673d9231d551f60854998f60685b4ed6508b30b1c79148c6`  
		Last Modified: Fri, 11 Dec 2026 01:38:38 GMT  
		Size: 1.0 KB (1037 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e30499ea59616a3d4fe7bc7fc829ff8239a2860239f341c1db5d43be18251b38`  
		Last Modified: Fri, 11 Dec 2026 01:38:38 GMT  
		Size: 71.9 KB (71918 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:98ddfec3be512ef18dd7b32625a693fa9a383432858d7fc631ec66f0643738be`  
		Last Modified: Fri, 11 Dec 2026 01:38:38 GMT  
		Size: 1.0 KB (1028 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:220f7632827d0ad634d1bd61960a0d8489f5e3014a5360508c2938100df0b5db`  
		Last Modified: Fri, 11 Dec 2026 01:38:45 GMT  
		Size: 58.8 MB (58758201 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cff930ad88e591e77a46745c9c18ffc1fb2ba044a38852827e8cde568669bb89`  
		Last Modified: Fri, 11 Dec 2026 01:38:38 GMT  
		Size: 112.3 KB (112337 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `eclipse-temurin:25-jre-nanoserver` - windows version 10.0.20348.6019; amd64

```console
$ docker pull eclipse-temurin@sha256:59daf2152509769892b37f2c3382e0d3298efa001097ad921d3e0ac031d32174
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **185.6 MB (185586682 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e6b40dc7c89a718f2a93a74c85960bc6cc0821cc284b87d0f5ece0e55e8153b`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 11 Dec 2026 01:31:42 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:32:36 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Fri, 11 Dec 2026 01:32:36 GMT
ENV JAVA_HOME=C:\openjdk-25
# Fri, 11 Dec 2026 01:32:36 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:32:38 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:32:38 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:32:42 GMT
COPY dir:a2dd945b0f9a944170524a68331b1523a88a4eded6b92e0ff90045e775cb8986 in C:\openjdk-25 
# Fri, 11 Dec 2026 01:32:45 GMT
RUN echo Verifying install ...     && echo java --version && java --version     && echo Complete.
```

-	Layers:
	-	`sha256:19d474e8e07a14abf46c7d65a8961be5526ae676cfbb43ebf0ac2c3c71b7a3f9`  
		Last Modified: Fri, 11 Dec 2026 00:33:55 GMT  
		Size: 126.7 MB (126655052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:925d8c074153e425cb813377ff4955ab457f4859c9bbee1aba384e355f14ac9e`  
		Last Modified: Fri, 11 Dec 2026 01:32:03 GMT  
		Size: 1.0 KB (1041 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e2f43fcc58aed052878da841a64072a8e36984c77469f5cf6b0d0c4e50ca2548`  
		Last Modified: Fri, 11 Dec 2026 01:32:51 GMT  
		Size: 1.0 KB (1041 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:96c2c2bfc59b634fd1bc1543a2d71b36ba9b5a6226c7e1da078cc08f3a39fbda`  
		Last Modified: Fri, 11 Dec 2026 01:32:51 GMT  
		Size: 1.0 KB (1043 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6c66c01eada94eb0295d5de8588c599aa30649367a72708a4ab29a213feab5c6`  
		Last Modified: Fri, 11 Dec 2026 01:32:49 GMT  
		Size: 1.0 KB (1040 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2b95e6c1977b584ae0bae9111944792f6b17073494ad5155b5f8148d3415ad7d`  
		Last Modified: Fri, 11 Dec 2026 01:32:50 GMT  
		Size: 77.4 KB (77425 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:be9a1d3054b43187400748d373ee22b11fe9605b6dee02d255cdd10ae2f7dd59`  
		Last Modified: Fri, 11 Dec 2026 01:32:49 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bf675f4017e8c5d17eaea60ec06df3867ab9de1a65fc92d504b7f01fd74c98f5`  
		Last Modified: Fri, 11 Dec 2026 01:32:56 GMT  
		Size: 58.8 MB (58758258 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7818a260ccfb4e2967ceff772a193219da58ddb9a7c0a416fee5a002b0f54f00`  
		Last Modified: Fri, 11 Dec 2026 01:32:50 GMT  
		Size: 90.7 KB (90737 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
