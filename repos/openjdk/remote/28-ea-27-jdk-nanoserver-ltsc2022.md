## `openjdk:28-ea-27-jdk-nanoserver-ltsc2022`

```console
$ docker pull openjdk@sha256:7b63df56a23ff747ad8a7d64df098f0fabcb6490c44cbf686e646a87b6e33340
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.5873; amd64

### `openjdk:28-ea-27-jdk-nanoserver-ltsc2022` - windows version 10.0.20348.5873; amd64

```console
$ docker pull openjdk@sha256:b8cd1ce7fafaabcc28efc8d470c9ee0b047020d0fb65be30463e29d9af14c5f1
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **367.4 MB (367350280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0f8e9df11dd5b6ad48b7e08106b8a3e741c2f6878c06f36a565bb89b94c6454`
-	Default Command: `["jshell"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Thu, 12 Nov 2026 02:20:28 GMT
RUN Apply image 10.0.20348.5873
# Sat, 05 Dec 2026 00:13:06 GMT
SHELL [cmd /s /c]
# Sat, 05 Dec 2026 00:13:10 GMT
ENV JAVA_HOME=C:\openjdk-28
# Sat, 05 Dec 2026 00:13:12 GMT
USER ContainerAdministrator
# Sat, 05 Dec 2026 00:13:33 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH% 	&& setx /M PATH %JAVA_HOME%\bin;%PATH% 	&& echo Complete.
# Sat, 05 Dec 2026 00:13:35 GMT
USER ContainerUser
# Sat, 05 Dec 2026 00:13:37 GMT
ENV JAVA_VERSION=28-ea+27
# Sat, 05 Dec 2026 00:15:58 GMT
COPY dir:d008ef3c2d059c9a5ef63cc6c1c2307ce476eb5a80dc1e29cb2a2f2b13ada626 in C:\openjdk-28 
# Sat, 05 Dec 2026 00:16:10 GMT
RUN echo Verifying install ... 	&& echo   javac --version && javac --version 	&& echo   java --version && java --version 	&& echo Complete.
# Sat, 05 Dec 2026 00:16:11 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:533f90db12914056d2c2d338afdeb6ce815e38f2a5fdf28be8b9614e39964ffc`  
		Last Modified: Fri, 13 Nov 2026 18:24:32 GMT  
		Size: 126.3 MB (126273899 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:136e0b30462401e5b5fd900775a291befc3689213aa81bd8bc95945ec1c15786`  
		Last Modified: Sat, 05 Dec 2026 00:16:17 GMT  
		Size: 1.1 KB (1065 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c0328715b4d7c286a5921a910d9737d4b8c00456849b9317b824f7e551c35c3b`  
		Last Modified: Sat, 05 Dec 2026 00:16:17 GMT  
		Size: 1.1 KB (1079 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ba8e38e1159c40db79087728672f919b2e73450ceea411228815e0781709a14d`  
		Last Modified: Sat, 05 Dec 2026 00:16:17 GMT  
		Size: 1.0 KB (1040 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ce8fdeda1e1dcef7571d7dfced60af4d7bbd1547de7fa5a1f1fb260fa4b78979`  
		Last Modified: Sat, 05 Dec 2026 00:16:17 GMT  
		Size: 71.3 KB (71274 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c87f6d8e855b2763e814488ae4decf33f7ef15863f5e60fdb8dc27b8b791a3ab`  
		Last Modified: Sat, 05 Dec 2026 00:16:15 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:19110e1a94b950f11ef734f7d76fda49808ac4cb6fdb2cb3051476fd8c1507c3`  
		Last Modified: Sat, 05 Dec 2026 00:16:15 GMT  
		Size: 1.1 KB (1083 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:183708c18674cc81b27b736857d76f28bed33cce06021afd5ef6b532effd3666`  
		Last Modified: Sat, 05 Dec 2026 00:16:32 GMT  
		Size: 240.9 MB (240856448 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f49e9b94b30e8ace887af962bee59ef7ce38a9c080d1d161200721021cff46d0`  
		Last Modified: Sat, 05 Dec 2026 00:16:15 GMT  
		Size: 142.3 KB (142275 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a521a4936f7b96f43870160e29bb7fa5396dbf3cf8ea3346bda7253834e9727e`  
		Last Modified: Sat, 05 Dec 2026 00:16:15 GMT  
		Size: 1.0 KB (1040 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
