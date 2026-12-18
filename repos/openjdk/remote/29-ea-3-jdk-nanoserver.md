## `openjdk:29-ea-3-jdk-nanoserver`

```console
$ docker pull openjdk@sha256:1057dbaf6191bfda26770f3bf51b1fcc4b2f06a5dfa01c0722298d1f6b3f0e96
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `openjdk:29-ea-3-jdk-nanoserver` - windows version 10.0.26100.34034; amd64

```console
$ docker pull openjdk@sha256:af147dd74a17a72867ca8bed2742b5b2a6d4284e066c4a89465b89533b6f5dd3
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **441.6 MB (441641483 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eefaacc26441065311b34c29b2c2dc5f687ffd35e672bbff096626e6121253c4`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 20:17:49 GMT
RUN Apply image 10.0.26100.34034
# Fri, 18 Dec 2026 22:55:31 GMT
SHELL [cmd /s /c]
# Fri, 18 Dec 2026 22:55:32 GMT
ENV JAVA_HOME=C:\openjdk-29
# Fri, 18 Dec 2026 22:55:33 GMT
USER ContainerAdministrator
# Fri, 18 Dec 2026 22:55:44 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH% 	&& setx /M PATH %JAVA_HOME%\bin;%PATH% 	&& echo Complete.
# Fri, 18 Dec 2026 22:55:45 GMT
USER ContainerUser
# Fri, 18 Dec 2026 22:55:46 GMT
ENV JAVA_VERSION=29-ea+3
# Fri, 18 Dec 2026 22:57:14 GMT
COPY dir:34b06f1bc4559c9978d118039da55cd6c321309f9c0da5f3669c0d6b3bbdf2ab in C:\openjdk-29 
# Fri, 18 Dec 2026 22:57:25 GMT
RUN echo Verifying install ... 	&& echo   javac --version && javac --version 	&& echo   java --version && java --version 	&& echo Complete.
# Fri, 18 Dec 2026 22:57:26 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c3a87e995b04a1c9a14d50d9ca3dad05d570e0f645c39141879cf0b2dd38c868`  
		Last Modified: Thu, 10 Dec 2026 19:05:24 GMT  
		Size: 200.5 MB (200494499 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4bf38534520da1aa1dff3e9bc134ea44789eaebf37a48c06dec2268ca80a7a0b`  
		Last Modified: Fri, 18 Dec 2026 22:57:31 GMT  
		Size: 1.0 KB (1043 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8c6d8bc98014ca9f170d7edf61e4ae949bf3e704941265a24a2ced2edc7d855a`  
		Last Modified: Fri, 18 Dec 2026 22:57:31 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5542bc3f1860e3fd9bc2ef644500c7991992c3ac7928a4932dcaf888cbd1cb16`  
		Last Modified: Fri, 18 Dec 2026 22:57:31 GMT  
		Size: 1.0 KB (1035 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e4eab675e17f675736d538acac90d2af2245f44bf1771e8d842142c133e6bd83`  
		Last Modified: Fri, 18 Dec 2026 22:57:31 GMT  
		Size: 71.1 KB (71085 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:624a44e975068a29ee72786808b06ca134b2335ddf8ce7c5996241936fe1dba4`  
		Last Modified: Fri, 18 Dec 2026 22:57:30 GMT  
		Size: 1.0 KB (1006 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:518825bad4309e8fdd2ae0a6999d2108e7d6bc8bc56b3c4fda9fcede5abde876`  
		Last Modified: Fri, 18 Dec 2026 22:57:30 GMT  
		Size: 1.0 KB (1041 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e8142832cdfe439c0146882f23ea1741fe0b389c0e248c82b163de6e53fd727c`  
		Last Modified: Fri, 18 Dec 2026 22:57:45 GMT  
		Size: 240.9 MB (240941947 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4d57624e0cd10b709ed9e7b729a3a595d1cb021db00ff1ce96ae1bef6cdcba6d`  
		Last Modified: Fri, 18 Dec 2026 22:57:30 GMT  
		Size: 127.8 KB (127778 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:38db1006b0b4b59ecb773afced696f12da9ed8524eb114c2f11472706edd596d`  
		Last Modified: Fri, 18 Dec 2026 22:57:30 GMT  
		Size: 1.0 KB (1005 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `openjdk:29-ea-3-jdk-nanoserver` - windows version 10.0.20348.6019; amd64

```console
$ docker pull openjdk@sha256:460246419f5ce5e848343081f7177da3be65be5b17004e898096cbb65257c159
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **367.8 MB (367811499 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65a41bcc6e73e323b28d34ba87244e88a0acd3a738752e42e2bde310c26e6581`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 18 Dec 2026 22:55:36 GMT
SHELL [cmd /s /c]
# Fri, 18 Dec 2026 22:55:36 GMT
ENV JAVA_HOME=C:\openjdk-29
# Fri, 18 Dec 2026 22:55:37 GMT
USER ContainerAdministrator
# Fri, 18 Dec 2026 22:55:44 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH% 	&& setx /M PATH %JAVA_HOME%\bin;%PATH% 	&& echo Complete.
# Fri, 18 Dec 2026 22:55:45 GMT
USER ContainerUser
# Fri, 18 Dec 2026 22:55:46 GMT
ENV JAVA_VERSION=29-ea+3
# Fri, 18 Dec 2026 22:57:28 GMT
COPY dir:34b06f1bc4559c9978d118039da55cd6c321309f9c0da5f3669c0d6b3bbdf2ab in C:\openjdk-29 
# Fri, 18 Dec 2026 22:57:35 GMT
RUN echo Verifying install ... 	&& echo   javac --version && javac --version 	&& echo   java --version && java --version 	&& echo Complete.
# Fri, 18 Dec 2026 22:57:35 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:19d474e8e07a14abf46c7d65a8961be5526ae676cfbb43ebf0ac2c3c71b7a3f9`  
		Last Modified: Fri, 11 Dec 2026 00:33:55 GMT  
		Size: 126.7 MB (126655052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:eee7528a872d9e79863fa375f26fbd2110bf71b76cb033257e9a6dc684476b6c`  
		Last Modified: Fri, 18 Dec 2026 22:57:43 GMT  
		Size: 1.1 KB (1083 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a139434c5dfe1ed98aad7d69ad1f552e71eba6cc3b826fe3dcc5cf79323338a9`  
		Last Modified: Fri, 18 Dec 2026 22:57:43 GMT  
		Size: 1.1 KB (1071 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:98158c0f7d417016bf5d6a7a410662706f993ea1d26f79a536105a409ab3209d`  
		Last Modified: Fri, 18 Dec 2026 22:57:43 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ed6deda0b299714362f105fbdd90a172dc07530bf241145d6f0ec3cc98fcc579`  
		Last Modified: Fri, 18 Dec 2026 22:57:43 GMT  
		Size: 71.1 KB (71130 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3c5c0348ccd9bd6a53ee3cd455ed10db4a07d8e56542fa888b3edbab54b67854`  
		Last Modified: Fri, 18 Dec 2026 22:57:42 GMT  
		Size: 1.1 KB (1076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7778c71b76c3aeb98367dfe8a97b4858b2e5101c3d2030ce1f3bb1e933b17b78`  
		Last Modified: Fri, 18 Dec 2026 22:57:42 GMT  
		Size: 1.0 KB (1039 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:faf390d15f0bbddd4a20485fa7d2ca925658c44a67ee958cd3d956cd61a54d82`  
		Last Modified: Fri, 18 Dec 2026 22:57:58 GMT  
		Size: 240.9 MB (240941823 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ffdc6b61587511c308b932363cdbab18357d93f8388fce2703a0944c43dabd71`  
		Last Modified: Fri, 18 Dec 2026 22:57:42 GMT  
		Size: 137.1 KB (137065 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f6bbd77a3c2a25cd6ba0631c6657eaf63a865df293e6bb1fd05ced2551ed6a4b`  
		Last Modified: Fri, 18 Dec 2026 22:57:42 GMT  
		Size: 1.1 KB (1083 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
