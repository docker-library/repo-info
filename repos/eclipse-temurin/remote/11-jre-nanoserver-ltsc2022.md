## `eclipse-temurin:11-jre-nanoserver-ltsc2022`

```console
$ docker pull eclipse-temurin@sha256:e85194e18083d468de172392ce6fd43a5d1e3e2686776e2693f3549ce8682e46
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `eclipse-temurin:11-jre-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull eclipse-temurin@sha256:6939e092302d62e27c7ef25a8a8889cd421966c2faeb811c265fe41de910295c
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **170.6 MB (170570269 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8b64994002c20952960ed5a5adfda680166b175f189be1fd881c13d9b799a806`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 11 Dec 2026 01:31:38 GMT
SHELL [cmd /s /c]
# Fri, 11 Dec 2026 01:31:38 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Fri, 11 Dec 2026 01:31:39 GMT
ENV JAVA_HOME=C:\openjdk-11
# Fri, 11 Dec 2026 01:31:39 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:31:42 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Fri, 11 Dec 2026 01:31:42 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:31:45 GMT
COPY dir:dc2eee05edce7996ea06c71c885c9c89788f33ff00796b939be3aae815c5118a in C:\openjdk-11 
# Fri, 11 Dec 2026 01:31:48 GMT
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
	-	`sha256:0d6f5406e22d4f2205ddefc45a93dc09ea8f4a2bb2f48b1e9b981b619411bf59`  
		Last Modified: Fri, 11 Dec 2026 01:31:54 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c8ff9c5e6b49daff2203755b5f6f2dce584cdee5d9bf97b5c80ff6514f572ce5`  
		Last Modified: Fri, 11 Dec 2026 01:31:54 GMT  
		Size: 1.0 KB (1043 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b7b4e5fc361ba25420af84eef9748a423140a43cd721335c2c0268c800da6539`  
		Last Modified: Fri, 11 Dec 2026 01:31:52 GMT  
		Size: 1.1 KB (1068 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:031eaf647638376f55d738d859d0c5da1198250edf55b1471fc5f070a5ef00f0`  
		Last Modified: Fri, 11 Dec 2026 01:31:52 GMT  
		Size: 71.9 KB (71887 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1346ef9f6e4b92bfd71b8aca7df00976c70912e06bd85857eb63b5b9c4c91601`  
		Last Modified: Fri, 11 Dec 2026 01:31:52 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9cd02584811a5af364c35924b62d08276fb076b42e7fbd0e77ffd35f9517a193`  
		Last Modified: Fri, 11 Dec 2026 01:31:57 GMT  
		Size: 43.7 MB (43748108 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bca844dc0aae7a88e257e42f9dcba8c146c96bfeea33aa85348893f2729f7bb8`  
		Last Modified: Fri, 11 Dec 2026 01:31:52 GMT  
		Size: 89.9 KB (89886 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
