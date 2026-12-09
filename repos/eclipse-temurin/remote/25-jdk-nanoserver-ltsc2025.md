## `eclipse-temurin:25-jdk-nanoserver-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:50075b9a6d28ff3f1413765b206528cbe0bbb0e7c247c34e98201521036f951a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34029; amd64

### `eclipse-temurin:25-jdk-nanoserver-ltsc2025` - windows version 10.0.26100.34029; amd64

```console
$ docker pull eclipse-temurin@sha256:551cd27230b6fcb475c31f1fb0e3052639e6921a1ed9ebb70205b0747b47f9db
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **338.8 MB (338843902 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:27c21b8f6ad08df51ed5d97436c9e1697a98577bff771792f1fab4da608821af`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Sat, 05 Dec 2026 20:30:00 GMT
RUN Apply image 10.0.26100.34029
# Tue, 08 Dec 2026 22:56:54 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 22:56:55 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Tue, 08 Dec 2026 22:56:56 GMT
ENV JAVA_HOME=C:\openjdk-25
# Tue, 08 Dec 2026 22:56:56 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 22:57:02 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 22:57:03 GMT
USER ContainerUser
# Tue, 08 Dec 2026 22:57:19 GMT
COPY dir:49028415edc5a0751f2cddd13f228d889916ebf69085ab65d7b60cd3dfcd8476 in C:\openjdk-25 
# Tue, 08 Dec 2026 22:57:24 GMT
RUN echo Verifying install ...     && echo javac --version && javac --version     && echo java --version && java --version     && echo Complete.
# Tue, 08 Dec 2026 22:57:25 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:2f4bb0f36745013d9f150cc30c193fc12282f83c776d4dbbc6dbcab73a515e60`  
		Last Modified: Tue, 08 Dec 2026 19:05:45 GMT  
		Size: 200.5 MB (200480225 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:312dc6bd86d36bf198b96a12d9458b7a1a39dfe14aa3b2155b9554d4c26b5865`  
		Last Modified: Tue, 08 Dec 2026 22:57:30 GMT  
		Size: 1.0 KB (1032 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4e6c0f9f9730f80d440f392faa544600b4c5fdc043a553649b92bf38d02cac53`  
		Last Modified: Tue, 08 Dec 2026 22:57:30 GMT  
		Size: 1.0 KB (1036 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:72b63e0600acb0dd679330daa6ac6d75e2d04677c39b4421b954c0ef0ac1e052`  
		Last Modified: Tue, 08 Dec 2026 22:57:30 GMT  
		Size: 1.0 KB (1041 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:771026b3d8c7f0cc72df5c1a0e457b79719e89c7a5851c5d48d03c543355735e`  
		Last Modified: Tue, 08 Dec 2026 22:57:30 GMT  
		Size: 1.0 KB (1042 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:48bd54b795fb59fe77427422fc50f36199b3108a29a8da377bb4c248304cf4dc`  
		Last Modified: Tue, 08 Dec 2026 22:57:29 GMT  
		Size: 72.3 KB (72319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:acfa28ad026db86d9b6fb9f5d512c52be6cb09c1079f557d9c4783e8b1d84b84`  
		Last Modified: Tue, 08 Dec 2026 22:57:29 GMT  
		Size: 1.0 KB (1013 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:884a948659ea00f8ed28af05adf36c2d3a8c4ff0ef78b1efaa8be8d9b37caa74`  
		Last Modified: Tue, 08 Dec 2026 22:57:39 GMT  
		Size: 138.2 MB (138182261 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e6f5696b1c355f5e5b08aa979ac4f8d0e71870dbe75ab375ba1d9dfc4af5712f`  
		Last Modified: Tue, 08 Dec 2026 22:57:29 GMT  
		Size: 102.9 KB (102887 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cb9963d74d57161e1c164ed10b5cd40e829d64717aeccecebcd11025718943d5`  
		Last Modified: Tue, 08 Dec 2026 22:57:29 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
