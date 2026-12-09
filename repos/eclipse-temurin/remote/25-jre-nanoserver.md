## `eclipse-temurin:25-jre-nanoserver`

```console
$ docker pull eclipse-temurin@sha256:72eaef8ed440c972edcfd87e6af09b34675e9cdfcae8662235b0d4f7b71fa1f1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34029; amd64
	-	windows version 10.0.20348.6016; amd64

### `eclipse-temurin:25-jre-nanoserver` - windows version 10.0.26100.34029; amd64

```console
$ docker pull eclipse-temurin@sha256:c0214ee5fe96a5310857ee184835044f50cc5a9acf1e02f1889818b624f5f79a
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259429570 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0161fe7d3f4d62db0373b59329a9704219d597255ea38009388e165dccd304a`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Sat, 05 Dec 2026 20:30:00 GMT
RUN Apply image 10.0.26100.34029
# Tue, 08 Dec 2026 22:56:48 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 23:14:23 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Tue, 08 Dec 2026 23:14:23 GMT
ENV JAVA_HOME=C:\openjdk-25
# Tue, 08 Dec 2026 23:14:24 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 23:14:25 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 23:14:26 GMT
USER ContainerUser
# Tue, 08 Dec 2026 23:14:35 GMT
COPY dir:a2dd945b0f9a944170524a68331b1523a88a4eded6b92e0ff90045e775cb8986 in C:\openjdk-25 
# Tue, 08 Dec 2026 23:14:38 GMT
RUN echo Verifying install ...     && echo java --version && java --version     && echo Complete.
```

-	Layers:
	-	`sha256:2f4bb0f36745013d9f150cc30c193fc12282f83c776d4dbbc6dbcab73a515e60`  
		Last Modified: Tue, 08 Dec 2026 19:05:45 GMT  
		Size: 200.5 MB (200480225 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5ecd2534f9dba78cf7665ca167e86a2d790c8988adc5b468625e63c9e1b96b51`  
		Last Modified: Tue, 08 Dec 2026 22:57:12 GMT  
		Size: 1.1 KB (1076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9a422053cda59b844255369941ee8d4b9022466bda8d226780caefa1d35157d7`  
		Last Modified: Tue, 08 Dec 2026 23:14:44 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2828e0ccf57be0b930558fcf2b3487f3558cb91fffe1fe27eed1410511156afd`  
		Last Modified: Tue, 08 Dec 2026 23:14:44 GMT  
		Size: 1.1 KB (1083 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:558db046dee2b0432513e928cbae6095cff0a5d98c066c7aabd0607d53a8499e`  
		Last Modified: Tue, 08 Dec 2026 23:14:43 GMT  
		Size: 1.0 KB (1049 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:36e57555e7460927da9d4b07fcaa40076c7902635b250edf64fe7fec266a07de`  
		Last Modified: Tue, 08 Dec 2026 23:14:42 GMT  
		Size: 72.4 KB (72370 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5055033e630da8cab320ff20bb847cb8eb4d0f871b5b2c28507f0c65246f153b`  
		Last Modified: Tue, 08 Dec 2026 23:14:42 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f947aec0535dae06cac219e616f6e84346263e8fceb2ab79789ca8e13904506f`  
		Last Modified: Tue, 08 Dec 2026 23:14:50 GMT  
		Size: 58.8 MB (58759017 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d093dc554deea9fe76b7cd6b20b9213e75160915c4d2b90e829eb54735859c78`  
		Last Modified: Tue, 08 Dec 2026 23:14:42 GMT  
		Size: 112.7 KB (112659 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `eclipse-temurin:25-jre-nanoserver` - windows version 10.0.20348.6016; amd64

```console
$ docker pull eclipse-temurin@sha256:9546ab2750d790acb21270e8be2ad688518e61dc3cf9c05037f861786c8b9871
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **185.6 MB (185589432 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa08c509188709b63ed158748a0a159fc5536e91ac724fb34706dacbc19b8f54`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Mon, 07 Dec 2026 01:29:53 GMT
RUN Apply image 10.0.20348.6016
# Tue, 08 Dec 2026 22:50:26 GMT
SHELL [cmd /s /c]
# Tue, 08 Dec 2026 23:15:19 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Tue, 08 Dec 2026 23:15:19 GMT
ENV JAVA_HOME=C:\openjdk-25
# Tue, 08 Dec 2026 23:15:20 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 23:15:21 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Tue, 08 Dec 2026 23:15:22 GMT
USER ContainerUser
# Tue, 08 Dec 2026 23:15:32 GMT
COPY dir:a2dd945b0f9a944170524a68331b1523a88a4eded6b92e0ff90045e775cb8986 in C:\openjdk-25 
# Tue, 08 Dec 2026 23:15:34 GMT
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
	-	`sha256:3b27c53904b842a4b2d2354ecf219fdcf8f48fa73fbe1abd08b06eb4461adeb9`  
		Last Modified: Tue, 08 Dec 2026 23:15:40 GMT  
		Size: 1.1 KB (1079 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7502a53fcf57ea7f2bdabddacdb684e4f35e44c93db28f293f063c96f72b7a04`  
		Last Modified: Tue, 08 Dec 2026 23:15:40 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f8c64020f9d341f9c419fcb25bc49df573106261d506970178670637d86d3afa`  
		Last Modified: Tue, 08 Dec 2026 23:15:39 GMT  
		Size: 1.1 KB (1068 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:14e521c698449cee5e4d00eef6bfe85f991ecb68a83e4af776827736fd910778`  
		Last Modified: Tue, 08 Dec 2026 23:15:39 GMT  
		Size: 79.2 KB (79180 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dd1c25deade8236ef6e956ba2d8ccacb07e8df5c0e0617030bd971b2aa21f364`  
		Last Modified: Tue, 08 Dec 2026 23:15:38 GMT  
		Size: 1.1 KB (1069 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:70e1d1757d845a04b9303a015cd711d16c4e3e17071343fa98d469c242b99844`  
		Last Modified: Tue, 08 Dec 2026 23:15:46 GMT  
		Size: 58.8 MB (58758240 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f62bf603a2fb48755b37de26681d762831de77b742df9342e933459cd5592da1`  
		Last Modified: Tue, 08 Dec 2026 23:15:38 GMT  
		Size: 90.3 KB (90350 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
