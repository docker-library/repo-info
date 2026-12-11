## `eclipse-temurin:27-jre-nanoserver-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:71fe4cfde6c98c92a44a322be821fd8aafb9a5b992a071b6708965d77e66bd8c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `eclipse-temurin:27-jre-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull eclipse-temurin@sha256:de03b282c6de0f4db8f8905e56cdb82c90f234e0cd891caa030e0c0fa05668ae
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **186.2 MB (186158006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:31ccd4c3320a20f9ccd95b429571626d255b16d0e87ffc76c885ecb1ac9dae21`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 11 Dec 2026 01:31:38 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:33:06 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Fri, 11 Dec 2026 01:33:06 GMT
ENV JAVA_HOME=C:\openjdk-27
# Fri, 11 Dec 2026 01:33:06 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:33:08 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:33:08 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:33:12 GMT
COPY dir:32e56c0ed25fea58f5226f134f9afd598e9aed7fba472cb0cc8ef1ee07ad8887 in C:\openjdk-27 
# Fri, 11 Dec 2026 01:33:15 GMT
RUN echo Verifying install ...     && echo java --version && java --version     && echo Complete.
```

-	Layers:
	-	`sha256:19d474e8e07a14abf46c7d65a8961be5526ae676cfbb43ebf0ac2c3c71b7a3f9`  
		Last Modified: Fri, 11 Dec 2026 00:33:55 GMT  
		Size: 126.7 MB (126655052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cdb7a762207136c7d90ce3cfbacf2106dfe78d984ba7e9af79a7c4eac9a77aa3`  
		Last Modified: Fri, 11 Dec 2026 01:31:54 GMT  
		Size: 1.1 KB (1071 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dcd4a0dbf74ca4f735e542ceb0255b38db6b61cd2238a8955d409b3b4695716e`  
		Last Modified: Fri, 11 Dec 2026 01:33:21 GMT  
		Size: 1.1 KB (1067 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d8ffb33cf8975fbabd124762faa9f104c689a92e05560239951fa6b7256df941`  
		Last Modified: Fri, 11 Dec 2026 01:33:21 GMT  
		Size: 1.1 KB (1067 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4e14a590641cd1c17b771a3e4a7f020c3e7aefd19add8c62634a7a6e150318c5`  
		Last Modified: Fri, 11 Dec 2026 01:33:19 GMT  
		Size: 1.1 KB (1072 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7d7d9e6ac83dbf74cec56fdf5880ae600515da493517ffca5fea7ac2e079aeb9`  
		Last Modified: Fri, 11 Dec 2026 01:33:19 GMT  
		Size: 77.6 KB (77618 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1eede6adbcb921a41c7370d9691163e52f8a77eb9b4e544f08ee05a1473f017a`  
		Last Modified: Fri, 11 Dec 2026 01:33:19 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8e30b54526599fd396a29fc2f127b09ead89dffebba41c8cf8edd97b22985ea9`  
		Last Modified: Fri, 11 Dec 2026 01:33:27 GMT  
		Size: 59.3 MB (59329526 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:471fa41569cfa465ea21009221e47605fa2c76cd1cbfecc8c62d45aa0286b9cf`  
		Last Modified: Fri, 11 Dec 2026 01:33:19 GMT  
		Size: 90.5 KB (90488 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
