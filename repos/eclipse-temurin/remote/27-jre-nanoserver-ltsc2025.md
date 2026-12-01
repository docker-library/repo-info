## `eclipse-temurin:27-jre-nanoserver-ltsc2025`

```console
$ docker pull eclipse-temurin@sha256:7729e85cf470157d5bce95b615749dab6a6c3dd2f8a58b3493852e515279a8dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.33828; amd64

### `eclipse-temurin:27-jre-nanoserver-ltsc2025` - windows version 10.0.26100.33828; amd64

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
