## `mongo:7-nanoserver-ltsc2022`

```console
$ docker pull mongo@sha256:7741ae68ea77e513d1dc5d405ed9fe549bb69e911e6e6f156944ab334c512956
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6016; amd64

### `mongo:7-nanoserver-ltsc2022` - windows version 10.0.20348.6016; amd64

```console
$ docker pull mongo@sha256:e49f72a5d1400b02e83dc3c18da01414614f59e9cb68590d9337617621efeaf7
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **754.8 MB (754806642 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9495a5b49e32fe27640379e3a78102c6faa5a3e55e40b66110894bd92603dcc0`
-	Default Command: `["mongod","--bind_ip_all"]`
-	`SHELL`: `["cmd","\/S","\/C"]`

```dockerfile
# Mon, 07 Dec 2026 01:29:53 GMT
RUN Apply image 10.0.20348.6016
# Tue, 08 Dec 2026 23:16:31 GMT
SHELL [cmd /S /C]
# Tue, 08 Dec 2026 23:18:50 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 23:18:52 GMT
RUN setx /m PATH "C:\mongodb\bin;%PATH%"
# Tue, 08 Dec 2026 23:18:53 GMT
USER ContainerUser
# Tue, 08 Dec 2026 23:18:54 GMT
COPY multi:540d6dd70b1e7484f1958dc08b337aeb56cf8a92fe38be4c279dd406990d6935 in C:\Windows\System32\ 
# Tue, 08 Dec 2026 23:18:55 GMT
ENV MONGO_VERSION=7.0.50
# Tue, 08 Dec 2026 23:19:27 GMT
COPY dir:a55d7e62c04cfac110c3aa761502913cbbe64761f176197f4cc7303dde360386 in C:\mongodb 
# Tue, 08 Dec 2026 23:19:44 GMT
RUN mongod --version
# Tue, 08 Dec 2026 23:19:45 GMT
VOLUME [C:\data\db C:\data\configdb]
# Tue, 08 Dec 2026 23:19:45 GMT
EXPOSE 27017
# Tue, 08 Dec 2026 23:19:46 GMT
CMD ["mongod" "--bind_ip_all"]
```

-	Layers:
	-	`sha256:c30dc64c2e3bd5f7d413ae35842a94874dfe4ed5ed13e786d272e29666bba899`  
		Last Modified: Tue, 08 Dec 2026 19:05:37 GMT  
		Size: 126.7 MB (126656363 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:257576a76787990d1a3b4e732ad5aded93842159757553e5a54c083ec7782285`  
		Last Modified: Tue, 08 Dec 2026 23:17:48 GMT  
		Size: 1.1 KB (1083 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5e165add6930744a31f42edcea42cfd2dea64e595c4047f627713b1b19dfe4d7`  
		Last Modified: Tue, 08 Dec 2026 23:19:53 GMT  
		Size: 1.1 KB (1069 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:01f7ccc7a6148db718ae0d51ada417fb9891791bd0dfa21b703b48d67c5b3dff`  
		Last Modified: Tue, 08 Dec 2026 23:19:52 GMT  
		Size: 77.4 KB (77413 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8c5408ed6eb6731daa9349e65fab5d6b6b9bba8fd814d5de34ebe3189f6d2ec0`  
		Last Modified: Tue, 08 Dec 2026 23:19:51 GMT  
		Size: 1.1 KB (1066 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b511a180d7a21835e777c6d40845eadc8856b27d635c7f285a537c7daf9b76dc`  
		Last Modified: Tue, 08 Dec 2026 23:19:52 GMT  
		Size: 275.2 KB (275176 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:64783c48fbff94451ddb580ef1a030489bb32ee9fd3fcfd98a9b74dc3faaa4ab`  
		Last Modified: Tue, 08 Dec 2026 23:19:51 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f8a926be5f61ca7033215061b4e8fb5c8064906d90464fedfb4f200407116580`  
		Last Modified: Tue, 08 Dec 2026 23:20:51 GMT  
		Size: 627.7 MB (627700159 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:671f9339367f0e500156dc45d49a07471096b1f25991dd58c6966e10d21633a9`  
		Last Modified: Tue, 08 Dec 2026 23:19:50 GMT  
		Size: 90.1 KB (90092 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b7c3387ccdbea59a5553ef905e56a4de3022720dd573f697b80cba0d8237674c`  
		Last Modified: Tue, 08 Dec 2026 23:19:50 GMT  
		Size: 1.1 KB (1064 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:47079b8ce7aa269ec2ed6903abbcd61babb2d0c60a89d2945b20c03039fd6a1f`  
		Last Modified: Tue, 08 Dec 2026 23:19:50 GMT  
		Size: 1.1 KB (1069 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4c065a9055b5088d6f7f264799c0bebc02925d2c2186da8af931d0fee4901463`  
		Last Modified: Tue, 08 Dec 2026 23:19:50 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
