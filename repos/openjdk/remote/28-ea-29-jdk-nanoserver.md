## `openjdk:28-ea-29-jdk-nanoserver`

```console
$ docker pull openjdk@sha256:9b53bb7084a00dc9aade4d62e82f83d60c84170cb11726a72aaef82357e15a85
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `openjdk:28-ea-29-jdk-nanoserver` - windows version 10.0.26100.34034; amd64

```console
$ docker pull openjdk@sha256:90ec3e82a749292ea51ef3eccfdc809ae0c3eebabb1aaaf4549d4c3502ce5b75
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **441.6 MB (441566455 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4023a75e7eac530bd9ca7c6fe9042cb49958107fceb4c0e13617a4049e612a5`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 20:17:49 GMT
RUN Apply image 10.0.26100.34034
# Fri, 18 Dec 2026 22:55:30 GMT
SHELL [cmd /s /c]
# Fri, 18 Dec 2026 22:55:31 GMT
ENV JAVA_HOME=C:\openjdk-28
# Fri, 18 Dec 2026 22:55:31 GMT
USER ContainerAdministrator
# Fri, 18 Dec 2026 22:55:43 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH% 	&& setx /M PATH %JAVA_HOME%\bin;%PATH% 	&& echo Complete.
# Fri, 18 Dec 2026 22:55:43 GMT
USER ContainerUser
# Fri, 18 Dec 2026 22:55:44 GMT
ENV JAVA_VERSION=28-ea+29
# Fri, 18 Dec 2026 22:56:39 GMT
COPY dir:e2d5b3e775dd738cf4655998ec3e8dd9d1872a7dc3f6a188c8feca20ecb89986 in C:\openjdk-28 
# Fri, 18 Dec 2026 22:56:49 GMT
RUN echo Verifying install ... 	&& echo   javac --version && javac --version 	&& echo   java --version && java --version 	&& echo Complete.
# Fri, 18 Dec 2026 22:56:50 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c3a87e995b04a1c9a14d50d9ca3dad05d570e0f645c39141879cf0b2dd38c868`  
		Last Modified: Thu, 10 Dec 2026 19:05:24 GMT  
		Size: 200.5 MB (200494499 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9ed05bdb7e9d3d58d7df4db5a824e4ab0fc71e33f75e0edd08a0638c722423f7`  
		Last Modified: Fri, 18 Dec 2026 22:56:57 GMT  
		Size: 1.1 KB (1067 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:58a46e5a76565afc623ccd2b18a1d6f92ccf8cc93e3f4db80669eee6ca966f10`  
		Last Modified: Fri, 18 Dec 2026 22:56:57 GMT  
		Size: 1.1 KB (1063 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fae7ffaf70ba3658dbbc055ded0556a191ae516896b17ccc283a2ccf7ac8429c`  
		Last Modified: Fri, 18 Dec 2026 22:56:57 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e58dfa38a4fddb75e53df69a437cfad6bbcd9acd689b83e12ac3c5f8e73c4abf`  
		Last Modified: Fri, 18 Dec 2026 22:56:57 GMT  
		Size: 70.4 KB (70446 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a1acbd9d7bf2dcd6f47c7e435001243a30948fb0a51738491c1889be50d33092`  
		Last Modified: Fri, 18 Dec 2026 22:56:55 GMT  
		Size: 1.0 KB (1042 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d9c52515b4b23ed290d9adadc5c5460cdd79fbc79c8b20bdc2a4c0224a4c434c`  
		Last Modified: Fri, 18 Dec 2026 22:56:55 GMT  
		Size: 1.0 KB (1047 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:59fbb65a52d11645942dfbfe6763228f792ccfbd4f5a11118e0f1a5b9462e71e`  
		Last Modified: Fri, 18 Dec 2026 22:57:12 GMT  
		Size: 240.9 MB (240882982 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:33c173b69887f8dc17eb967bd2a60cc2cba136313711ea1ef1639a0be01e0c18`  
		Last Modified: Fri, 18 Dec 2026 22:56:55 GMT  
		Size: 112.3 KB (112265 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:795847b63fa2e37b267ee07dcfb786d8f8c334fd5d2496cf10133f2f97c06ee1`  
		Last Modified: Fri, 18 Dec 2026 22:56:55 GMT  
		Size: 1.0 KB (1033 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `openjdk:28-ea-29-jdk-nanoserver` - windows version 10.0.20348.6019; amd64

```console
$ docker pull openjdk@sha256:53f4df3242beb336b5705750dbbbd07b3de2b768de4ac7a9be5be2eac698ce30
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **367.7 MB (367712402 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:26c0dbc5f4acfdf65a9303428b0bb37f6910d1deae5943e30c05889e96cd7713`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 18 Dec 2026 22:55:32 GMT
SHELL [cmd /s /c]
# Fri, 18 Dec 2026 22:55:32 GMT
ENV JAVA_HOME=C:\openjdk-28
# Fri, 18 Dec 2026 22:55:33 GMT
USER ContainerAdministrator
# Fri, 18 Dec 2026 22:55:43 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH% 	&& setx /M PATH %JAVA_HOME%\bin;%PATH% 	&& echo Complete.
# Fri, 18 Dec 2026 22:55:43 GMT
USER ContainerUser
# Fri, 18 Dec 2026 22:55:44 GMT
ENV JAVA_VERSION=28-ea+29
# Fri, 18 Dec 2026 22:57:19 GMT
COPY dir:e2d5b3e775dd738cf4655998ec3e8dd9d1872a7dc3f6a188c8feca20ecb89986 in C:\openjdk-28 
# Fri, 18 Dec 2026 22:57:24 GMT
RUN echo Verifying install ... 	&& echo   javac --version && javac --version 	&& echo   java --version && java --version 	&& echo Complete.
# Fri, 18 Dec 2026 22:57:25 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:19d474e8e07a14abf46c7d65a8961be5526ae676cfbb43ebf0ac2c3c71b7a3f9`  
		Last Modified: Fri, 11 Dec 2026 00:33:55 GMT  
		Size: 126.7 MB (126655052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:826bc9675ee1402b68e45bc6a066e457c38a8476bf9deea3bf0f0822844f33dc`  
		Last Modified: Fri, 18 Dec 2026 22:57:31 GMT  
		Size: 1.1 KB (1079 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6884d62affd845cf81dcf69b95ca2b70fc11f0beb24025f5b1c0c4671835c2a6`  
		Last Modified: Fri, 18 Dec 2026 22:57:31 GMT  
		Size: 1.1 KB (1088 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:16a344a798f775d912bbdfa1d01acfda3e445a5bd9257ba27f0b590e45b86b43`  
		Last Modified: Fri, 18 Dec 2026 22:57:31 GMT  
		Size: 1.1 KB (1067 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:42daaffc2b109c1c87afd0931aea7348f2f293f3d04b8eac43e883c46dc83632`  
		Last Modified: Fri, 18 Dec 2026 22:57:31 GMT  
		Size: 71.2 KB (71219 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d1d51fa9e4a73241dd391319b260e62f0908b592151e09c09eb2b9d92e01d725`  
		Last Modified: Fri, 18 Dec 2026 22:57:29 GMT  
		Size: 1.1 KB (1073 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:27a98fbc0d5ce07fc826408a061b0b2f2420e6dbf631435cd05a1116a59c9442`  
		Last Modified: Fri, 18 Dec 2026 22:57:29 GMT  
		Size: 1.1 KB (1070 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:773c167c24d3b2dbfa0aa883e46ee7f4d1d73fe8d5bca534b61c96becdc2d497`  
		Last Modified: Fri, 18 Dec 2026 22:57:45 GMT  
		Size: 240.9 MB (240882497 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cf9a390f4dc088f03ac552f03b9fbeff20d8311b220129655578b86e3eddedcb`  
		Last Modified: Fri, 18 Dec 2026 22:57:29 GMT  
		Size: 97.2 KB (97189 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:18ab8fb9f1cad490c2a2d5a8a48b30ab8f666eeb1ef2362c1eafdc66bfefd197`  
		Last Modified: Fri, 18 Dec 2026 22:57:29 GMT  
		Size: 1.1 KB (1068 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
