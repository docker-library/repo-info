## `eclipse-temurin:11-jdk-nanoserver`

```console
$ docker pull eclipse-temurin@sha256:b7c38faa92f4033eb20c35ec6fb10510d717e0b585c5d33514d98235d668dd0b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `eclipse-temurin:11-jdk-nanoserver` - windows version 10.0.26100.34034; amd64

```console
$ docker pull eclipse-temurin@sha256:3e5ff12311c1aee290071e7f029e0f2650b1e0fd862369fbb0364daecfdec891
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **395.5 MB (395530028 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86c749bbeba39d59606ba4d609613c946802957510ef7e022273fd244277738d`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 20:17:49 GMT
RUN Apply image 10.0.26100.34034
# Fri, 11 Dec 2026 01:36:44 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:36:45 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Fri, 11 Dec 2026 01:36:45 GMT
ENV JAVA_HOME=C:\openjdk-11
# Fri, 11 Dec 2026 01:36:46 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:36:52 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:36:52 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:37:04 GMT
COPY dir:0f344c0ddaa3ee6a52b6f0f30e9f3998555d54202a43bc9e392f1f6c87f0262e in C:\openjdk-11 
# Fri, 11 Dec 2026 01:37:10 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Fri, 11 Dec 2026 01:37:10 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c3a87e995b04a1c9a14d50d9ca3dad05d570e0f645c39141879cf0b2dd38c868`  
		Last Modified: Thu, 10 Dec 2026 19:05:24 GMT  
		Size: 200.5 MB (200494499 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2f70e8e44b6a5579a6717c31b75162584f2124842932c2289146bce63f8906e9`  
		Last Modified: Fri, 11 Dec 2026 01:37:16 GMT  
		Size: 1.0 KB (1033 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9307132f5e786b9c0d40f2101a9b197c5696024d50e7707d8bbbbe967afd57fe`  
		Last Modified: Fri, 11 Dec 2026 01:37:16 GMT  
		Size: 1.0 KB (1010 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3b88ab438ae71053733532b3b4dca1fee72ccdfe38078ec49fbbf92abbea25b4`  
		Last Modified: Fri, 11 Dec 2026 01:37:16 GMT  
		Size: 1.0 KB (1042 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:149506fa15463c661a9fb09e90e148c5a02f21f19c9e66ec82d03a1aa4ab9a44`  
		Last Modified: Fri, 11 Dec 2026 01:37:16 GMT  
		Size: 1.0 KB (1047 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:26f6634097d12ed5a911cfc9ed1c8f2be3510ac8519a1b30886614ac31aec9f1`  
		Last Modified: Fri, 11 Dec 2026 01:37:15 GMT  
		Size: 70.0 KB (69974 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5d4caf8eea50a3c8e2f42b37880f9dc0192a934791ce8e732714311a39c3ea2c`  
		Last Modified: Fri, 11 Dec 2026 01:37:15 GMT  
		Size: 1.0 KB (1047 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c0fae7e40f11bae9cc69225c22d230f0d779b7a781635a79523cf20d2c2148f7`  
		Last Modified: Fri, 11 Dec 2026 01:37:25 GMT  
		Size: 194.9 MB (194856512 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f0d204d24240b8460e5180c53e2b7b62e849fde9d1627b1ecaa523419d2110a0`  
		Last Modified: Fri, 11 Dec 2026 01:37:15 GMT  
		Size: 102.8 KB (102828 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:31a143f45630c3fb784a5beb1afd0beab973edf97f3068b4dc3653d61690fe39`  
		Last Modified: Fri, 11 Dec 2026 01:37:15 GMT  
		Size: 1.0 KB (1036 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `eclipse-temurin:11-jdk-nanoserver` - windows version 10.0.20348.6019; amd64

```console
$ docker pull eclipse-temurin@sha256:0cddb8d67e34b5b3a9383c3f3847eb89eb61fae8239f4e287c25eda97b3b209e
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **321.7 MB (321703646 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:96ff53e98f73c6c4a45d95b7d54d7b43130e05c1c6c24a948915aa5fccc05e79`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 11 Dec 2026 01:31:42 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:31:43 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Fri, 11 Dec 2026 01:31:43 GMT
ENV JAVA_HOME=C:\openjdk-11
# Fri, 11 Dec 2026 01:31:43 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:31:45 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:31:45 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:31:52 GMT
COPY dir:0f344c0ddaa3ee6a52b6f0f30e9f3998555d54202a43bc9e392f1f6c87f0262e in C:\openjdk-11 
# Fri, 11 Dec 2026 01:31:57 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Fri, 11 Dec 2026 01:31:57 GMT
CMD ["jshell"]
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
	-	`sha256:189683def4f0bd03c3c307e36f1732e5623e9f14afffd98561861198e36e817d`  
		Last Modified: Fri, 11 Dec 2026 01:32:03 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ba0c8626fc05060b4bc8e3cffe51a9e16b809bd8e13cb971e735376b2fbd4aed`  
		Last Modified: Fri, 11 Dec 2026 01:32:03 GMT  
		Size: 1.1 KB (1083 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d5ea7563ce551d5a5b4cb3e85a3706e154f92aa2161fc19337d44fce99402e93`  
		Last Modified: Fri, 11 Dec 2026 01:32:03 GMT  
		Size: 1.1 KB (1071 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4d313ac2306e81d908a272a84852e9b6be67137d8a24aa6b3a9efe438177b1bc`  
		Last Modified: Fri, 11 Dec 2026 01:32:01 GMT  
		Size: 77.3 KB (77265 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:42d4e6ad0097fffed8f0e3a1169e57994de8135509a7842ee1c1723ed980aef4`  
		Last Modified: Fri, 11 Dec 2026 01:32:01 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:042e778a89c17040d3b870d66514b4127a4faf60ebcc94d84971ee9704f4675b`  
		Last Modified: Fri, 11 Dec 2026 01:32:12 GMT  
		Size: 194.9 MB (194856628 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fe2352a51c76d603bd7776066e33f6410d267a9fa466ada32b122c258b9f4fa2`  
		Last Modified: Fri, 11 Dec 2026 01:32:01 GMT  
		Size: 108.3 KB (108307 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8631f5a28bd32e9519c45dc948a68818c3f59afb982bb66bbb0ab06156b54fbe`  
		Last Modified: Fri, 11 Dec 2026 01:32:01 GMT  
		Size: 1.1 KB (1076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
