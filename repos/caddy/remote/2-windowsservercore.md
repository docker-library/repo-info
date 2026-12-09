## `caddy:2-windowsservercore`

```console
$ docker pull caddy@sha256:ada96c2b784c75e9f4e31c693195611402d2997a4cf22342896ddf29c05e9792
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34029; amd64
	-	windows version 10.0.20348.6016; amd64

### `caddy:2-windowsservercore` - windows version 10.0.26100.34029; amd64

```console
$ docker pull caddy@sha256:56b4f51ca8537cd0280b55b800e808ecc6a462ed0bbea894389728c1db83b379
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 GB (2437163038 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:73bddba8786b1ddcaf0be961df52923ce6758526efb07f50fc2b215bf90807e2`
-	Default Command: `["caddy","run","--config","\/etc\/caddy\/Caddyfile","--adapter","caddyfile"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Sat, 05 Dec 2026 21:01:55 GMT
RUN Install update 10.0.26100.34029
# Tue, 08 Dec 2026 22:11:45 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:11:57 GMT
RUN mkdir /config;     mkdir /data;     mkdir /etc/caddy;     mkdir /usr/share/caddy;     Invoke-WebRequest         -Uri "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/config/Caddyfile"         -OutFile "/etc/caddy/Caddyfile";     Invoke-WebRequest         -Uri "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/welcome/index.html"         -OutFile "/usr/share/caddy/index.html"
# Tue, 08 Dec 2026 22:11:59 GMT
ENV CADDY_VERSION=v2.11.9
# Tue, 08 Dec 2026 22:12:07 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/caddyserver/caddy/releases/download/v2.11.9/caddy_2.11.9_windows_amd64.zip"         -OutFile "/caddy.zip";     if (!(Get-FileHash -Path /caddy.zip -Algorithm SHA512).Hash.ToLower().Equals('98753d5d42650383d00619ac70917a217141f9e92314185bf6c1b8b439cfcfdf8393da0ebb4675c8cb3b23d29a19aabe99dc5aca64fa1bfc3a1ba22509b06871')) { exit 1; };     Expand-Archive -Path "/caddy.zip" -DestinationPath "/" -Force;     Remove-Item "/caddy.zip" -Force
# Tue, 08 Dec 2026 22:12:08 GMT
ENV XDG_CONFIG_HOME=c:/config
# Tue, 08 Dec 2026 22:12:08 GMT
ENV XDG_DATA_HOME=c:/data
# Tue, 08 Dec 2026 22:12:09 GMT
LABEL org.opencontainers.image.version=v2.11.9
# Tue, 08 Dec 2026 22:12:10 GMT
LABEL org.opencontainers.image.title=Caddy
# Tue, 08 Dec 2026 22:12:10 GMT
LABEL org.opencontainers.image.description=a powerful, enterprise-ready, open source web server with automatic HTTPS written in Go
# Tue, 08 Dec 2026 22:12:11 GMT
LABEL org.opencontainers.image.url=https://caddyserver.com
# Tue, 08 Dec 2026 22:12:12 GMT
LABEL org.opencontainers.image.documentation=https://caddyserver.com/docs
# Tue, 08 Dec 2026 22:12:13 GMT
LABEL org.opencontainers.image.vendor=Light Code Labs
# Tue, 08 Dec 2026 22:12:13 GMT
LABEL org.opencontainers.image.licenses=Apache-2.0
# Tue, 08 Dec 2026 22:12:14 GMT
LABEL org.opencontainers.image.source=https://github.com/caddyserver/caddy-docker
# Tue, 08 Dec 2026 22:12:15 GMT
EXPOSE 80
# Tue, 08 Dec 2026 22:12:17 GMT
EXPOSE 443
# Tue, 08 Dec 2026 22:12:18 GMT
EXPOSE 443/udp
# Tue, 08 Dec 2026 22:12:18 GMT
EXPOSE 2019
# Tue, 08 Dec 2026 22:12:23 GMT
RUN caddy version
# Tue, 08 Dec 2026 22:12:24 GMT
CMD ["caddy" "run" "--config" "/etc/caddy/Caddyfile" "--adapter" "caddyfile"]
```

-	Layers:
	-	`sha256:0938cf51b672b81c9804d1d5f0c57031c931f41b279270e84820c63642d6a3bd`  
		Last Modified: Tue, 10 Feb 2026 18:56:17 GMT  
		Size: 1.5 GB (1523059351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e16d773b740479fd6c8a2c9f30ce11d52ad7f5584944894ef1df8e0a8d978c71`  
		Last Modified: Tue, 08 Dec 2026 18:59:56 GMT  
		Size: 894.5 MB (894497090 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9a6d173cd20b7c97555929c37b893fd1e140eb10695cd481c10b844b3794f4be`  
		Last Modified: Tue, 08 Dec 2026 22:12:34 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:258bf6ce3707ec5f6a4e3d09e925d371924a2bfb9f4444d2f1c4d55d8b6bf271`  
		Last Modified: Tue, 08 Dec 2026 22:12:34 GMT  
		Size: 371.8 KB (371823 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9669d96fec46308d9853f777df97c8333b4f97ecfbec21834cfd0d85d9b3f475`  
		Last Modified: Tue, 08 Dec 2026 22:12:33 GMT  
		Size: 1.3 KB (1257 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a4462d91be43c2968ecb2f235e68ea8bc9f611fabf2200038bafd670794363e2`  
		Last Modified: Tue, 08 Dec 2026 22:12:36 GMT  
		Size: 18.9 MB (18861015 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:05766305243e718693d4d35822bf2e8303c973ef98b11bbc10228a82a3cbaf85`  
		Last Modified: Tue, 08 Dec 2026 22:12:33 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5f424a2861656c144020be5c2529ed2dc1ce3a5ed56ba9d3a49471c90998593b`  
		Last Modified: Tue, 08 Dec 2026 22:12:32 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cfe2dbb38073a1563d116d1730e6ec19eaeb5a5af6910b1191bd45df5f251197`  
		Last Modified: Tue, 08 Dec 2026 22:12:32 GMT  
		Size: 1.3 KB (1299 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9afb34cc5313ad0dada3cf2389a6ede6600273bb41fd63c98fffdd725b978e89`  
		Last Modified: Tue, 08 Dec 2026 22:12:32 GMT  
		Size: 1.3 KB (1285 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:07147229af0b0ec8bfc01ba73862db00c82f780fc065899df1eadb4a9c5ef809`  
		Last Modified: Tue, 08 Dec 2026 22:12:32 GMT  
		Size: 1.3 KB (1305 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6a26f6d79e28d67f5f83089fac4790398d01d076a0412261bf5f801cbee816f9`  
		Last Modified: Tue, 08 Dec 2026 22:12:32 GMT  
		Size: 1.3 KB (1257 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b5b1f5161285a901bd70babe81fb147060e39ca540fa4efdbab9308b8f116d3d`  
		Last Modified: Tue, 08 Dec 2026 22:12:30 GMT  
		Size: 1.3 KB (1298 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e0d7b1cb59058ffbef6863b5839e28e1d8539bb119d129ded7b30e8e8254af52`  
		Last Modified: Tue, 08 Dec 2026 22:12:30 GMT  
		Size: 1.3 KB (1257 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:073599160eb39cb3869264a10afa4d92fb28e168b646399644b591df3479da72`  
		Last Modified: Tue, 08 Dec 2026 22:12:30 GMT  
		Size: 1.3 KB (1289 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:92e9bf6e2cb26e6bb391c23ad47eb5bc9a3c46362f6bd799461f7300d5f1a597`  
		Last Modified: Tue, 08 Dec 2026 22:12:30 GMT  
		Size: 1.3 KB (1286 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d418871041b5cdf3359e685c91f3c413789054652d0417751c89bb85f6f1b271`  
		Last Modified: Tue, 08 Dec 2026 22:12:30 GMT  
		Size: 1.3 KB (1332 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:49615f2b31be8cb18063c7115acaff8cea347b381d1a43955daa5c119d158bd2`  
		Last Modified: Tue, 08 Dec 2026 22:12:29 GMT  
		Size: 1.3 KB (1257 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2ab001ae4b2e338d547de319fad0ea999243948e39f97e362579300b2d104488`  
		Last Modified: Tue, 08 Dec 2026 22:12:29 GMT  
		Size: 1.3 KB (1286 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:195e4cdb5295a343085ea5e43bdfa3502e49330e1db573eb43244fc36eb4cf2c`  
		Last Modified: Tue, 08 Dec 2026 22:12:29 GMT  
		Size: 1.3 KB (1256 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2ed4b4c2a54e8c6217ea4a3a123b9824e9b52627838d741d4e8277c8e019bc1f`  
		Last Modified: Tue, 08 Dec 2026 22:12:29 GMT  
		Size: 351.9 KB (351888 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dd67eeeaeb84e6a3a406830eabed4e9f0a3179c707945561f950ef755ccc151c`  
		Last Modified: Tue, 08 Dec 2026 22:12:29 GMT  
		Size: 1.3 KB (1332 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `caddy:2-windowsservercore` - windows version 10.0.20348.6016; amd64

```console
$ docker pull caddy@sha256:e8f15b2318c0e58604e049b5bc510e584168d0c4779ab84df239b72ca73d16b9
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2280848210 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0575d01e147af4806e6beaa2e41f353075594da374dd2695135b8945f461ad07`
-	Default Command: `["caddy","run","--config","\/etc\/caddy\/Caddyfile","--adapter","caddyfile"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Tue, 08 Dec 2026 22:10:39 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:29:16 GMT
RUN mkdir /config;     mkdir /data;     mkdir /etc/caddy;     mkdir /usr/share/caddy;     Invoke-WebRequest         -Uri "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/config/Caddyfile"         -OutFile "/etc/caddy/Caddyfile";     Invoke-WebRequest         -Uri "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/welcome/index.html"         -OutFile "/usr/share/caddy/index.html"
# Tue, 08 Dec 2026 22:29:17 GMT
ENV CADDY_VERSION=v2.11.9
# Tue, 08 Dec 2026 22:29:26 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/caddyserver/caddy/releases/download/v2.11.9/caddy_2.11.9_windows_amd64.zip"         -OutFile "/caddy.zip";     if (!(Get-FileHash -Path /caddy.zip -Algorithm SHA512).Hash.ToLower().Equals('98753d5d42650383d00619ac70917a217141f9e92314185bf6c1b8b439cfcfdf8393da0ebb4675c8cb3b23d29a19aabe99dc5aca64fa1bfc3a1ba22509b06871')) { exit 1; };     Expand-Archive -Path "/caddy.zip" -DestinationPath "/" -Force;     Remove-Item "/caddy.zip" -Force
# Tue, 08 Dec 2026 22:29:27 GMT
ENV XDG_CONFIG_HOME=c:/config
# Tue, 08 Dec 2026 22:29:27 GMT
ENV XDG_DATA_HOME=c:/data
# Tue, 08 Dec 2026 22:29:28 GMT
LABEL org.opencontainers.image.version=v2.11.9
# Tue, 08 Dec 2026 22:29:28 GMT
LABEL org.opencontainers.image.title=Caddy
# Tue, 08 Dec 2026 22:29:29 GMT
LABEL org.opencontainers.image.description=a powerful, enterprise-ready, open source web server with automatic HTTPS written in Go
# Tue, 08 Dec 2026 22:29:29 GMT
LABEL org.opencontainers.image.url=https://caddyserver.com
# Tue, 08 Dec 2026 22:29:30 GMT
LABEL org.opencontainers.image.documentation=https://caddyserver.com/docs
# Tue, 08 Dec 2026 22:29:31 GMT
LABEL org.opencontainers.image.vendor=Light Code Labs
# Tue, 08 Dec 2026 22:29:32 GMT
LABEL org.opencontainers.image.licenses=Apache-2.0
# Tue, 08 Dec 2026 22:29:33 GMT
LABEL org.opencontainers.image.source=https://github.com/caddyserver/caddy-docker
# Tue, 08 Dec 2026 22:29:34 GMT
EXPOSE 80
# Tue, 08 Dec 2026 22:29:35 GMT
EXPOSE 443
# Tue, 08 Dec 2026 22:29:35 GMT
EXPOSE 443/udp
# Tue, 08 Dec 2026 22:29:36 GMT
EXPOSE 2019
# Tue, 08 Dec 2026 22:29:41 GMT
RUN caddy version
# Tue, 08 Dec 2026 22:29:41 GMT
CMD ["caddy" "run" "--config" "/etc/caddy/Caddyfile" "--adapter" "caddyfile"]
```

-	Layers:
	-	`sha256:3cc21a1b754848d23f00aa65cb94ec34c9a5dc6028b3aada42039c824738d02f`  
		Last Modified: Tue, 14 Oct 2025 18:58:34 GMT  
		Size: 1.5 GB (1489019076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:59e1b28cb235d4a139933672e8845aaf1a3eb04e08fee3883654c068e747aff4`  
		Last Modified: Tue, 08 Dec 2026 18:20:08 GMT  
		Size: 772.3 MB (772258968 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f284ca22099d03fd49df0e7a8a956508f5196331a52bbc879e0752f8840a3dfc`  
		Last Modified: Tue, 08 Dec 2026 22:13:10 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0f11ce1f9aff0cea738d8e87280c0b2109dfa0a93d63bbbe115e79ae3bb6fe6f`  
		Last Modified: Tue, 08 Dec 2026 22:29:51 GMT  
		Size: 362.5 KB (362500 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b648d15ee059f934e955e264286252e1b00947254c171569b03bfb705edf9125`  
		Last Modified: Tue, 08 Dec 2026 22:29:51 GMT  
		Size: 1.3 KB (1339 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9ed609c74ef990e45fb56416a57dfdc03817428201d5327b6b4aa8fa96510fa0`  
		Last Modified: Tue, 08 Dec 2026 22:29:53 GMT  
		Size: 18.8 MB (18842486 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:51bf5151f8578fecdb52850466f58ad9acf16bce4564a1f258e24fef982c93a5`  
		Last Modified: Tue, 08 Dec 2026 22:29:51 GMT  
		Size: 1.3 KB (1323 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:90e3b2d088996636cdf5dbc63c9ad69deec51eb5b63cb4d443f9d8314e4e6a8b`  
		Last Modified: Tue, 08 Dec 2026 22:29:49 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:641c6a19e36370ad434191a2694618cfe3da74a1e2401f7b176c17af21a2639d`  
		Last Modified: Tue, 08 Dec 2026 22:29:49 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:919ab782666160c7dc641e71121a7ba8d2782894e2ded9986fd07711253e096e`  
		Last Modified: Tue, 08 Dec 2026 22:29:49 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:eb4f8e5c9bcdc3de6738ddc40dd1f02a300074c5485c9db950c76b748d451987`  
		Last Modified: Tue, 08 Dec 2026 22:29:49 GMT  
		Size: 1.3 KB (1317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3510edc1c59fb7deaae5d036890ab7d773409d20c851a370371eb0d747276b78`  
		Last Modified: Tue, 08 Dec 2026 22:29:49 GMT  
		Size: 1.3 KB (1322 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8c5dd4aba0a3b8efb1cf6b14d5883f7a423c2f6cce73dc67a4c056dd05da6499`  
		Last Modified: Tue, 08 Dec 2026 22:29:47 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2f96fcdea49ffb51c29f7339d267803bc0ddf64a0a904c9269a4c45a071f6f0b`  
		Last Modified: Tue, 08 Dec 2026 22:29:47 GMT  
		Size: 1.3 KB (1326 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fbbb4a628338424b2e2fab3da37b86925e81f348155f85826b714ee490f5e7a0`  
		Last Modified: Tue, 08 Dec 2026 22:29:47 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d19a569a889d1076425231d37fdee27ebd64fff3f468230174c7511e83d77322`  
		Last Modified: Tue, 08 Dec 2026 22:29:47 GMT  
		Size: 1.3 KB (1323 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9fe44d31265194411576302d0c1bcf20ccbd89ddba7b37d178d6a2e922d84137`  
		Last Modified: Tue, 08 Dec 2026 22:29:47 GMT  
		Size: 1.3 KB (1298 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:40852b95293437d58f51946e2b3f1938c46764608d7a2a97a616432da47a0a14`  
		Last Modified: Tue, 08 Dec 2026 22:29:46 GMT  
		Size: 1.3 KB (1323 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5a3fcbe4fa9ca2a9a75c5c716a0d4595e89a6c147d5aa98bf5950e1ddd15cbdf`  
		Last Modified: Tue, 08 Dec 2026 22:29:46 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:46c3b9b7ab841cd50128574d7f41fec00fd503ccea15b6c7b618f6c5e05da196`  
		Last Modified: Tue, 08 Dec 2026 22:29:46 GMT  
		Size: 1.3 KB (1317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1395004c320896553893fb1e92e1c12d2e2bfb822c11940c4f29af4f2ec29fb3`  
		Last Modified: Tue, 08 Dec 2026 22:29:46 GMT  
		Size: 342.9 KB (342881 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d2f0f2f6d924871d158b2f2326590d87ed5a3fd41a402343bb88cc398ebb5474`  
		Last Modified: Tue, 08 Dec 2026 22:29:46 GMT  
		Size: 1.3 KB (1339 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
