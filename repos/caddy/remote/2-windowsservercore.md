## `caddy:2-windowsservercore`

```console
$ docker pull caddy@sha256:823fc4e2640c127d0f4acd99cfb64d5e1f757c980bd95ed6882f5e767971abe1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `caddy:2-windowsservercore` - windows version 10.0.26100.34034; amd64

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

### `caddy:2-windowsservercore` - windows version 10.0.20348.6019; amd64

```console
$ docker pull caddy@sha256:59519afcb87e0a45045d8b5f2dcdd0e5437a274f2e5c9176e7a3e755680ce7e0
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2280933171 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4e86a1d150573459cb04fd64154e582e47e9a848333e38c7ac5e87dab47f7f9d`
-	Default Command: `["caddy","run","--config","\/etc\/caddy\/Caddyfile","--adapter","caddyfile"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 01:10:12 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 01:10:20 GMT
RUN mkdir /config;     mkdir /data;     mkdir /etc/caddy;     mkdir /usr/share/caddy;     Invoke-WebRequest         -Uri "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/config/Caddyfile"         -OutFile "/etc/caddy/Caddyfile";     Invoke-WebRequest         -Uri "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/welcome/index.html"         -OutFile "/usr/share/caddy/index.html"
# Fri, 11 Dec 2026 01:10:20 GMT
ENV CADDY_VERSION=v2.11.9
# Fri, 11 Dec 2026 01:10:32 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/caddyserver/caddy/releases/download/v2.11.9/caddy_2.11.9_windows_amd64.zip"         -OutFile "/caddy.zip";     if (!(Get-FileHash -Path /caddy.zip -Algorithm SHA512).Hash.ToLower().Equals('98753d5d42650383d00619ac70917a217141f9e92314185bf6c1b8b439cfcfdf8393da0ebb4675c8cb3b23d29a19aabe99dc5aca64fa1bfc3a1ba22509b06871')) { exit 1; };     Expand-Archive -Path "/caddy.zip" -DestinationPath "/" -Force;     Remove-Item "/caddy.zip" -Force
# Fri, 11 Dec 2026 01:10:33 GMT
ENV XDG_CONFIG_HOME=c:/config
# Fri, 11 Dec 2026 01:10:34 GMT
ENV XDG_DATA_HOME=c:/data
# Fri, 11 Dec 2026 01:10:34 GMT
LABEL org.opencontainers.image.version=v2.11.9
# Fri, 11 Dec 2026 01:10:35 GMT
LABEL org.opencontainers.image.title=Caddy
# Fri, 11 Dec 2026 01:10:36 GMT
LABEL org.opencontainers.image.description=a powerful, enterprise-ready, open source web server with automatic HTTPS written in Go
# Fri, 11 Dec 2026 01:10:37 GMT
LABEL org.opencontainers.image.url=https://caddyserver.com
# Fri, 11 Dec 2026 01:10:37 GMT
LABEL org.opencontainers.image.documentation=https://caddyserver.com/docs
# Fri, 11 Dec 2026 01:10:38 GMT
LABEL org.opencontainers.image.vendor=Light Code Labs
# Fri, 11 Dec 2026 01:10:39 GMT
LABEL org.opencontainers.image.licenses=Apache-2.0
# Fri, 11 Dec 2026 01:10:39 GMT
LABEL org.opencontainers.image.source=https://github.com/caddyserver/caddy-docker
# Fri, 11 Dec 2026 01:10:40 GMT
EXPOSE 80
# Fri, 11 Dec 2026 01:10:40 GMT
EXPOSE 443
# Fri, 11 Dec 2026 01:10:41 GMT
EXPOSE 443/udp
# Fri, 11 Dec 2026 01:10:42 GMT
EXPOSE 2019
# Fri, 11 Dec 2026 01:10:50 GMT
RUN caddy version
# Fri, 11 Dec 2026 01:10:50 GMT
CMD ["caddy" "run" "--config" "/etc/caddy/Caddyfile" "--adapter" "caddyfile"]
```

-	Layers:
	-	`sha256:3cc21a1b754848d23f00aa65cb94ec34c9a5dc6028b3aada42039c824738d02f`  
		Last Modified: Tue, 14 Oct 2025 18:58:34 GMT  
		Size: 1.5 GB (1489019076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:781e36545d6f08e33a84789a6f358b9dfa4f7cef6f2a7b71e85cd631a86d24b6`  
		Last Modified: Thu, 10 Dec 2026 19:19:15 GMT  
		Size: 772.3 MB (772343815 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:45d740b523d69ccb4fc0fb6cec5d93cba865fd43b34bfe3758aa0b116525b397`  
		Last Modified: Fri, 11 Dec 2026 01:11:00 GMT  
		Size: 1.3 KB (1324 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:765a65730229f68b1c185f84af98270d8f7327e740b739d3a3b6aa7e4dab0174`  
		Last Modified: Fri, 11 Dec 2026 01:11:00 GMT  
		Size: 362.3 KB (362291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6971ca9b18758810db6c912f5aca45fa4322db3001677e57ad4c8cdd82feeea8`  
		Last Modified: Fri, 11 Dec 2026 01:10:59 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d21e81193f6a10ed658d3df5bc281a2ab12b549bbcfa0a5a715d495c5b8b248c`  
		Last Modified: Fri, 11 Dec 2026 01:11:02 GMT  
		Size: 18.8 MB (18842761 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:89ad1bc13e1c9d1399e6bebf3463f5627c4cfbd307c0e1233c9a1c3dd4d06c7a`  
		Last Modified: Fri, 11 Dec 2026 01:10:59 GMT  
		Size: 1.3 KB (1334 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e89be62483ef12eb0d6397201dc165c464bf7f7946f53ee85bbf7aa78bc48f13`  
		Last Modified: Fri, 11 Dec 2026 01:10:58 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b5704899a2ba5f53fcc675a77895862373d344b436581691412452f4cf5a2e48`  
		Last Modified: Fri, 11 Dec 2026 01:10:58 GMT  
		Size: 1.3 KB (1332 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e5c663456d3ad8a0c169616d987b7410074d727d48f2d86d9b6eb0d3527b5068`  
		Last Modified: Fri, 11 Dec 2026 01:10:58 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3ce8e3f75d285cae466d03f8a4e2d6784fa46bbc5b9485c182321c4c1fe46a75`  
		Last Modified: Fri, 11 Dec 2026 01:10:58 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f4713b302134c2b5ac643a9b23d855666dbff09210356811e6e8c97dbc43e5bd`  
		Last Modified: Fri, 11 Dec 2026 01:10:58 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:58279df6355aa0eebd79a73657095cab3e40238c6aff2a75332f3952a549a3f9`  
		Last Modified: Fri, 11 Dec 2026 01:10:56 GMT  
		Size: 1.3 KB (1322 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a5ad98d8c08d67d6fb879458757fd1cb4693431850f3488ff5a73579df557624`  
		Last Modified: Fri, 11 Dec 2026 01:10:56 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c5d577e70f620768447bc041e541a7890e61253a7326ed6781d172aef2cdae1e`  
		Last Modified: Fri, 11 Dec 2026 01:10:56 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cd2305257eda6d702dde8a4fd619a366a8cb1f85a17690bdcf1c4fcf7663986f`  
		Last Modified: Fri, 11 Dec 2026 01:10:56 GMT  
		Size: 1.3 KB (1320 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e63782417b8cdf78dc63d1a2921d10db37cb9fc13fd1ff2cd038b86df2460430`  
		Last Modified: Fri, 11 Dec 2026 01:10:56 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3f5858369ad16398846e4f924538a7ff5d127658e77fe6e9f695dd08f21b3d18`  
		Last Modified: Fri, 11 Dec 2026 01:10:54 GMT  
		Size: 1.3 KB (1337 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:53541dd57a295407c8475708d7782f40c1a5f27fa9e7d25d812804ee61fc9bb4`  
		Last Modified: Fri, 11 Dec 2026 01:10:54 GMT  
		Size: 1.3 KB (1335 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a0805c9581fe1dbe1531556ce25b32f1ea2436f590b53f966ee62c95f777c3ab`  
		Last Modified: Fri, 11 Dec 2026 01:10:54 GMT  
		Size: 1.3 KB (1318 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:770adec565814b8959c0a3ff07789681da27341bb0def612ff151bba55be4ced`  
		Last Modified: Fri, 11 Dec 2026 01:10:55 GMT  
		Size: 342.9 KB (342889 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d390557c80a27879bb4176444a879ddfdbddc4d0a79cfffe37ad51d72e9574c0`  
		Last Modified: Fri, 11 Dec 2026 01:10:54 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
