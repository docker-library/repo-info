## `golang:1-nanoserver-ltsc2022`

```console
$ docker pull golang@sha256:5a9b57ff54b8b0593ff52923f90fa5007fc7312e3599a82c0af5cc35b027fe8c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.5873; amd64

### `golang:1-nanoserver-ltsc2022` - windows version 10.0.20348.5873; amd64

```console
$ docker pull golang@sha256:f3075f821d9b96833941951319df44d59cdd6a1e35ea4304aef612602f534cad
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **199.7 MB (199697848 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:93e1c6b314be498de516c1d62299a296d6bbb8019ab910317235ffd043622852`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["cmd","\/S","\/C"]`

```dockerfile
# Thu, 12 Nov 2026 02:20:28 GMT
RUN Apply image 10.0.20348.5873
# Tue, 08 Dec 2026 18:39:42 GMT
SHELL [cmd /S /C]
# Tue, 08 Dec 2026 18:39:42 GMT
ENV GOPATH=C:\go
# Tue, 08 Dec 2026 18:39:43 GMT
USER ContainerAdministrator
# Tue, 08 Dec 2026 18:39:57 GMT
RUN setx /m PATH "%GOPATH%\bin;C:\Program Files\Go\bin;%PATH%"
# Tue, 08 Dec 2026 18:39:58 GMT
USER ContainerUser
# Tue, 08 Dec 2026 18:39:58 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:44:12 GMT
COPY dir:d9ca626ddea26682b11fc506c6ff56233446969eb1ecfee8f3b15e10f46dfe5f in C:\Program Files\Go 
# Tue, 08 Dec 2026 18:44:17 GMT
RUN go version
# Tue, 08 Dec 2026 18:44:19 GMT
WORKDIR C:\go
```

-	Layers:
	-	`sha256:533f90db12914056d2c2d338afdeb6ce815e38f2a5fdf28be8b9614e39964ffc`  
		Last Modified: Fri, 13 Nov 2026 18:24:32 GMT  
		Size: 126.3 MB (126273899 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:902002f9298a310e04dff5be4751af4187f720284dfa805d3b59add84c51203f`  
		Last Modified: Tue, 08 Dec 2026 18:44:26 GMT  
		Size: 1.1 KB (1078 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2e2b9e5364b6b225ef83f32be9f4d8990bb872b1319b4b1b71b259c0ff4ce5b2`  
		Last Modified: Tue, 08 Dec 2026 18:44:26 GMT  
		Size: 1.0 KB (1042 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0846fe7bbe0fa91e824a97189aef00345a8781dd0f02ab7e17745f651bbfe511`  
		Last Modified: Tue, 08 Dec 2026 18:44:26 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1979bccb5178fb143e00a247f5cbfeddb7b4c8d76803d37adf76e443a5f0506d`  
		Last Modified: Tue, 08 Dec 2026 18:44:26 GMT  
		Size: 71.8 KB (71793 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:33cd66111c87a4bc63c7fe6eef1fbc87ccf37dd83f9588a45548ff8431eee35a`  
		Last Modified: Tue, 08 Dec 2026 18:44:24 GMT  
		Size: 1.0 KB (1048 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:84b3cc756550cadd198fb12f3de15d6027c7dc2402c49a54865ee73af730f328`  
		Last Modified: Tue, 08 Dec 2026 18:44:24 GMT  
		Size: 1.0 KB (1040 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2a828c50d76283c592c58bcfbcb045a83a85d8a8f2ef0f1a5ecdb371fec86082`  
		Last Modified: Tue, 08 Dec 2026 18:44:34 GMT  
		Size: 73.3 MB (73271710 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ebe5f87c6b2b9cb074487f410970d17af437140eb941d77f585bdd92162b9656`  
		Last Modified: Tue, 08 Dec 2026 18:44:24 GMT  
		Size: 73.9 KB (73915 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cbb846166f17813a357fed72542da31d4f28b693d50b623cd82fb6109b1cd9de`  
		Last Modified: Tue, 08 Dec 2026 18:44:24 GMT  
		Size: 1.3 KB (1277 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
