## `caddy:2-windowsservercore-ltsc2025`

```console
$ docker pull caddy@sha256:7e0115998c01e49d4b041a9b9bf934c01b557cb0debc7d05dc964de8c317a824
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.26100.34034; amd64

### `caddy:2-windowsservercore-ltsc2025` - windows version 10.0.26100.34034; amd64

```console
$ docker pull caddy@sha256:52a4cde70d1cad8987bcd091ab23e639a63d4e2d9b66f417dec997e9763979a8
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 GB (2437470700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db7aaa6a5bf872fdcbab3fd86eeada6a895d6f4e4af3cbcca3f00e3c96c3a23d`
-	Default Command: `["caddy","run","--config","\/etc\/caddy\/Caddyfile","--adapter","caddyfile"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 00:35:07 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:46:42 GMT
RUN mkdir /config;     mkdir /data;     mkdir /etc/caddy;     mkdir /usr/share/caddy;     Invoke-WebRequest         -Uri "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/config/Caddyfile"         -OutFile "/etc/caddy/Caddyfile";     Invoke-WebRequest         -Uri "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/welcome/index.html"         -OutFile "/usr/share/caddy/index.html"
# Fri, 11 Dec 2026 00:46:43 GMT
ENV CADDY_VERSION=v2.11.9
# Fri, 11 Dec 2026 00:46:51 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/caddyserver/caddy/releases/download/v2.11.9/caddy_2.11.9_windows_amd64.zip"         -OutFile "/caddy.zip";     if (!(Get-FileHash -Path /caddy.zip -Algorithm SHA512).Hash.ToLower().Equals('98753d5d42650383d00619ac70917a217141f9e92314185bf6c1b8b439cfcfdf8393da0ebb4675c8cb3b23d29a19aabe99dc5aca64fa1bfc3a1ba22509b06871')) { exit 1; };     Expand-Archive -Path "/caddy.zip" -DestinationPath "/" -Force;     Remove-Item "/caddy.zip" -Force
# Fri, 11 Dec 2026 00:46:52 GMT
ENV XDG_CONFIG_HOME=c:/config
# Fri, 11 Dec 2026 00:46:53 GMT
ENV XDG_DATA_HOME=c:/data
# Fri, 11 Dec 2026 00:46:54 GMT
LABEL org.opencontainers.image.version=v2.11.9
# Fri, 11 Dec 2026 00:46:55 GMT
LABEL org.opencontainers.image.title=Caddy
# Fri, 11 Dec 2026 00:46:56 GMT
LABEL org.opencontainers.image.description=a powerful, enterprise-ready, open source web server with automatic HTTPS written in Go
# Fri, 11 Dec 2026 00:46:56 GMT
LABEL org.opencontainers.image.url=https://caddyserver.com
# Fri, 11 Dec 2026 00:46:58 GMT
LABEL org.opencontainers.image.documentation=https://caddyserver.com/docs
# Fri, 11 Dec 2026 00:46:59 GMT
LABEL org.opencontainers.image.vendor=Light Code Labs
# Fri, 11 Dec 2026 00:47:00 GMT
LABEL org.opencontainers.image.licenses=Apache-2.0
# Fri, 11 Dec 2026 00:47:01 GMT
LABEL org.opencontainers.image.source=https://github.com/caddyserver/caddy-docker
# Fri, 11 Dec 2026 00:47:01 GMT
EXPOSE 80
# Fri, 11 Dec 2026 00:47:02 GMT
EXPOSE 443
# Fri, 11 Dec 2026 00:47:03 GMT
EXPOSE 443/udp
# Fri, 11 Dec 2026 00:47:03 GMT
EXPOSE 2019
# Fri, 11 Dec 2026 00:47:09 GMT
RUN caddy version
# Fri, 11 Dec 2026 00:47:09 GMT
CMD ["caddy" "run" "--config" "/etc/caddy/Caddyfile" "--adapter" "caddyfile"]
```

-	Layers:
	-	`sha256:0938cf51b672b81c9804d1d5f0c57031c931f41b279270e84820c63642d6a3bd`  
		Last Modified: Tue, 10 Feb 2026 18:56:17 GMT  
		Size: 1.5 GB (1523059351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:afaa0cf733bbf0f56db97f47c2740231c9f99d7656a0032313ea07650747bc3d`  
		Last Modified: Thu, 10 Dec 2026 19:04:04 GMT  
		Size: 894.8 MB (894809857 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1a7faddcced5aa6e4921f779be01ab31c6e2c2e5ec2c09ebe7de5bde79e6b71a`  
		Last Modified: Fri, 11 Dec 2026 00:36:39 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:09d8e406cc3b375f8379c5670559b82b31ea71a26ec44e1bcc0d277341f36388`  
		Last Modified: Fri, 11 Dec 2026 00:47:19 GMT  
		Size: 370.5 KB (370536 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:954d222aecf6b0dcf1ab97c645e703e3e5d03a9d3c04ca8f5054eb86b8abed97`  
		Last Modified: Fri, 11 Dec 2026 00:47:18 GMT  
		Size: 1.3 KB (1262 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8c0e7caefa86c7cd7f1cf918b2bea32c68e65afc367ab6c39f6553408fa4dfe3`  
		Last Modified: Fri, 11 Dec 2026 00:47:21 GMT  
		Size: 18.9 MB (18858101 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fac258eb7978775db9726dee3993ecf2b8cff7b4134668ebf5c98b4c13d92851`  
		Last Modified: Fri, 11 Dec 2026 00:47:18 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2d8f97bd2c3067c33ba3ccfbe095d932494a419ad341b101fdd8bc814a51abea`  
		Last Modified: Fri, 11 Dec 2026 00:47:17 GMT  
		Size: 1.3 KB (1262 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:50f81b718decc83a95ba8c218bd4d374ff065001819a48f508ab8b174784b2ee`  
		Last Modified: Fri, 11 Dec 2026 00:47:17 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b42fde7e35fd6c460a2a100798d0f814b6a1e735d799b6c1ffabf48c37207085`  
		Last Modified: Fri, 11 Dec 2026 00:47:17 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9e361b47bd6d805af697c26b48ab3637db7626ec07f3e95df0e7647a8ace2a14`  
		Last Modified: Fri, 11 Dec 2026 00:47:17 GMT  
		Size: 1.3 KB (1263 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:52d89390705ca3d1c597025c6fbf01ded0d512198b52ce4670134a2696f598cf`  
		Last Modified: Fri, 11 Dec 2026 00:47:17 GMT  
		Size: 1.3 KB (1263 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d24066f61da80dd0500aeb61578bc317da5a6f188b37665a584b16bbe27ee058`  
		Last Modified: Fri, 11 Dec 2026 00:47:15 GMT  
		Size: 1.3 KB (1261 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:428a1e2a968e3b75df8460c01609f6155eb56991c4e42903eaadeb5c7efe67ad`  
		Last Modified: Fri, 11 Dec 2026 00:47:15 GMT  
		Size: 1.3 KB (1331 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:538f30f87089068d2b84e7aff94336ad3c08a7d15b18be7cc21668753a99e1cc`  
		Last Modified: Fri, 11 Dec 2026 00:47:15 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c7e83d5b956a66656803bbc348bff8b2c8bc5d8045afb77214acde37b9411f18`  
		Last Modified: Fri, 11 Dec 2026 00:47:15 GMT  
		Size: 1.3 KB (1261 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:eab17e6055f80d3fcbc25932443deba1342523359722c9edfadec3a957591bbc`  
		Last Modified: Fri, 11 Dec 2026 00:47:15 GMT  
		Size: 1.3 KB (1259 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e747a3590344a493006b5490a973e87e08bb9d6fe8c21e55f43248894b319869`  
		Last Modified: Fri, 11 Dec 2026 00:47:13 GMT  
		Size: 1.3 KB (1306 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:132f3d2c8a809c2c8403c275fa10ecc18b537500449253dcae761436e8d200a5`  
		Last Modified: Fri, 11 Dec 2026 00:47:13 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:28ea46925609c2142946d9274ef9c515ba8fb92914cea3c71e77c4ec6a996a54`  
		Last Modified: Fri, 11 Dec 2026 00:47:13 GMT  
		Size: 1.3 KB (1289 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f641f14ea94cf28eea33ab44e690b65fe6237e4655c0296ae043a31e75c3c94b`  
		Last Modified: Fri, 11 Dec 2026 00:47:13 GMT  
		Size: 351.1 KB (351050 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6c3d2d073beae1e33df0defe04b1f8cf9ac7396b0f771aeeadd0efe020801a67`  
		Last Modified: Fri, 11 Dec 2026 00:47:13 GMT  
		Size: 1.3 KB (1289 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
