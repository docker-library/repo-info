## `eclipse-temurin:27-jre-nanoserver`

```console
$ docker pull eclipse-temurin@sha256:5e30f5e2cfd09d8cc8c8bddcc994eee7c66bf2b478021d62333b355a6aafab1e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.33828; amd64
	-	windows version 10.0.20348.5873; amd64

### `eclipse-temurin:27-jre-nanoserver` - windows version 10.0.26100.33828; amd64

```console
$ docker pull eclipse-temurin@sha256:5276aa970be36144b1ed511723ca2c8efef325a5bb849d468de6d518c7226bbb
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.8 MB (259757380 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3bdf300c1c06079419113c77adb21736dbc0872949929a1dc5b8a8d4b9b0054`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Wed, 11 Nov 2026 22:43:48 GMT
RUN Apply image 10.0.26100.33828
# Mon, 30 Nov 2026 20:11:50 GMT
SHELL [cmd /s /c]
# Mon, 30 Nov 2026 20:11:51 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Mon, 30 Nov 2026 20:11:51 GMT
ENV JAVA_HOME=C:\openjdk-27
# Mon, 30 Nov 2026 20:11:52 GMT
USER ContainerAdministrator
# Mon, 30 Nov 2026 20:11:57 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Mon, 30 Nov 2026 20:11:58 GMT
USER ContainerUser
# Mon, 30 Nov 2026 20:12:13 GMT
COPY dir:32e56c0ed25fea58f5226f134f9afd598e9aed7fba472cb0cc8ef1ee07ad8887 in C:\openjdk-27 
# Mon, 30 Nov 2026 20:12:18 GMT
RUN echo Verifying install ...     && echo java --version && java --version     && echo Complete.
```

-	Layers:
	-	`sha256:6ba6a8d6630dc641648821a651879fd111e21b736d72f09f1eabafe7a0e18a9a`  
		Last Modified: Fri, 13 Nov 2026 21:31:52 GMT  
		Size: 200.2 MB (200239817 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b0d6039ff6efba6bc1e0ac011d429f381a90978d74f8f6f7fc1c1ed4aa906b94`  
		Last Modified: Mon, 30 Nov 2026 20:12:24 GMT  
		Size: 1.0 KB (1029 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:53aacc9672016b827947095c311eda06c55d4fd638b726270c08185b85429dd5`  
		Last Modified: Mon, 30 Nov 2026 20:12:24 GMT  
		Size: 1.0 KB (1009 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3c2c2552b3f1c13c5b7ed719c442f60dd653cee4ac2cb8f248d5d12b7960c208`  
		Last Modified: Mon, 30 Nov 2026 20:12:24 GMT  
		Size: 1.0 KB (1032 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:88aead5b3be1cf5b422bbb1b9afa01872db65306679ea20f9a85b4770261bfd2`  
		Last Modified: Mon, 30 Nov 2026 20:12:22 GMT  
		Size: 1.0 KB (1040 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ed5db97c264bdcfc05f71445229f7b86528847f6e7b1f36748b2ad83e10af1d8`  
		Last Modified: Mon, 30 Nov 2026 20:12:22 GMT  
		Size: 70.4 KB (70442 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:70085e02d5cfd385a46c58b228ca1b01784cd20d241ec2677ea648d51b604751`  
		Last Modified: Mon, 30 Nov 2026 20:12:22 GMT  
		Size: 1.0 KB (1035 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f799392c1f9ded8ca6e1794da48032f837cea8a2963619c74c28ab64bda1b3bc`  
		Last Modified: Mon, 30 Nov 2026 20:12:30 GMT  
		Size: 59.3 MB (59329514 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:26070713473e94600f5c184c5327c8edb309575ed752f40ce5c0ab94a0dcf0da`  
		Last Modified: Mon, 30 Nov 2026 20:12:22 GMT  
		Size: 112.5 KB (112462 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `eclipse-temurin:27-jre-nanoserver` - windows version 10.0.20348.5873; amd64

```console
$ docker pull eclipse-temurin@sha256:5e0fca2170ebf8bd739d76d30d3481693e0b12b55c980c8fd64d877f48d1255e
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **185.8 MB (185786356 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1183fe9712d294db341620caefc28af15f2aebbc0789561af3837df482017b0d`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/s","\/c"]`

```dockerfile
# Thu, 12 Nov 2026 02:20:28 GMT
RUN Apply image 10.0.20348.5873
# Mon, 30 Nov 2026 20:12:02 GMT
SHELL [cmd /s /c]
# Mon, 30 Nov 2026 20:12:03 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Mon, 30 Nov 2026 20:12:03 GMT
ENV JAVA_HOME=C:\openjdk-27
# Mon, 30 Nov 2026 20:12:05 GMT
USER ContainerAdministrator
# Mon, 30 Nov 2026 20:12:12 GMT
RUN echo Updating PATH: %JAVA_HOME%\bin;%PATH%     && setx /M PATH %JAVA_HOME%\bin;%PATH%     && echo Complete.
# Mon, 30 Nov 2026 20:12:13 GMT
USER ContainerUser
# Mon, 30 Nov 2026 20:12:40 GMT
COPY dir:32e56c0ed25fea58f5226f134f9afd598e9aed7fba472cb0cc8ef1ee07ad8887 in C:\openjdk-27 
# Mon, 30 Nov 2026 20:12:46 GMT
RUN echo Verifying install ...     && echo java --version && java --version     && echo Complete.
```

-	Layers:
	-	`sha256:533f90db12914056d2c2d338afdeb6ce815e38f2a5fdf28be8b9614e39964ffc`  
		Last Modified: Fri, 13 Nov 2026 18:24:32 GMT  
		Size: 126.3 MB (126273899 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:486161e6127fe70d6fda713bd335135dc60ede212a59e14f7c7f50030b44203a`  
		Last Modified: Mon, 30 Nov 2026 20:12:52 GMT  
		Size: 1.1 KB (1063 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b6f4f2de66639ee711486749566bfb8a97d1c98b771176fc13320f97e7943775`  
		Last Modified: Mon, 30 Nov 2026 20:12:52 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:47e075c74357973d612424693300787fec7ef6652d968833073b595aee2bca69`  
		Last Modified: Mon, 30 Nov 2026 20:12:52 GMT  
		Size: 1.0 KB (1029 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fe0a9eaa299345997655f12f34fdfa33372deaf630033129ee3c9c744fafdce1`  
		Last Modified: Mon, 30 Nov 2026 20:12:50 GMT  
		Size: 1.0 KB (1042 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1fe99cbacc55c79b7e8d8c0e2ffd2f2d698f8fc4aeb44e41589694f8952e7a50`  
		Last Modified: Mon, 30 Nov 2026 20:12:50 GMT  
		Size: 85.0 KB (84966 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bdc7a97a3631d8a4d44921e566859c428bac97fe011c0698d1958392c05f4b72`  
		Last Modified: Mon, 30 Nov 2026 20:12:50 GMT  
		Size: 1.0 KB (1041 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fb3d20aa29845ee8887e86c3f35d0d3f91d8350df3cf0b48196dfb69d580c83c`  
		Last Modified: Mon, 30 Nov 2026 20:12:57 GMT  
		Size: 59.3 MB (59329158 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:096485fa6f5abc988b866e13dc20cdb090e8b56a7c9f225e8f92ba4398930f18`  
		Last Modified: Mon, 30 Nov 2026 20:12:50 GMT  
		Size: 93.1 KB (93114 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
