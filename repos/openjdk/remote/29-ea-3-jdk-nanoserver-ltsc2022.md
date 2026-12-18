## `openjdk:29-ea-3-jdk-nanoserver-ltsc2022`

```console
$ docker pull openjdk@sha256:b882dd9d8ca7e9f17e11c5c3db2d80d85bd0afe2ab58fd2cad2b1a2c90824cc8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `openjdk:29-ea-3-jdk-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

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
