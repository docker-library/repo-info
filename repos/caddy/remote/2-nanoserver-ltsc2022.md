## `caddy:2-nanoserver-ltsc2022`

```console
$ docker pull caddy@sha256:40c0e611acc08995d6a6d04a352b9d35333d177d9d260688d9bbc6dcfe7b0a69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `caddy:2-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull caddy@sha256:14f79226bc638e494bd12f64bd382822b31ee45068147244f2b553ce27cd1b7a
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **145.8 MB (145788010 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5d94ea406aaace17e25ccac7c83ece093478a0e209871aece0ad178367b35b7`
-	Default Command: `["caddy","run","--config","\/etc\/caddy\/Caddyfile","--adapter","caddyfile"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 11 Dec 2026 02:07:45 GMT
RUN cmd /S /C mkdir c:\config && mkdir c:\data && mkdir c:\etc\caddy && mkdir c:\usr\share\caddy
# Fri, 11 Dec 2026 02:07:47 GMT
RUN cmd /S /C #(nop) COPY file:f6fd9f7c8bd53ad2dea712d2b3468beaa8adaf6a9b8689f2f467c74c0f14078e in c:\caddy.exe 
# Fri, 11 Dec 2026 02:07:50 GMT
RUN cmd /S /C curl -fsSL -o c:\etc\caddy\Caddyfile https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/config/Caddyfile
# Fri, 11 Dec 2026 02:07:54 GMT
RUN cmd /S /C curl -fsSL -o c:\usr\share\caddy\index.html https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/welcome/index.html
# Fri, 11 Dec 2026 02:07:54 GMT
RUN cmd /S /C #(nop)  ENV XDG_CONFIG_HOME=c:/config
# Fri, 11 Dec 2026 02:07:55 GMT
RUN cmd /S /C #(nop)  ENV XDG_DATA_HOME=c:/data
# Fri, 11 Dec 2026 02:07:56 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.version=v2.11.9
# Fri, 11 Dec 2026 02:07:56 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.title=Caddy
# Fri, 11 Dec 2026 02:07:57 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.description=a powerful, enterprise-ready, open source web server with automatic HTTPS written in Go
# Fri, 11 Dec 2026 02:07:58 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.url=https://caddyserver.com
# Fri, 11 Dec 2026 02:07:59 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.documentation=https://caddyserver.com/docs
# Fri, 11 Dec 2026 02:07:59 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.vendor=Light Code Labs
# Fri, 11 Dec 2026 02:08:00 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.licenses=Apache-2.0
# Fri, 11 Dec 2026 02:08:01 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.source=https://github.com/caddyserver/caddy-docker
# Fri, 11 Dec 2026 02:08:02 GMT
RUN cmd /S /C #(nop)  EXPOSE 80
# Fri, 11 Dec 2026 02:08:02 GMT
RUN cmd /S /C #(nop)  EXPOSE 443
# Fri, 11 Dec 2026 02:08:03 GMT
RUN cmd /S /C #(nop)  EXPOSE 443/udp
# Fri, 11 Dec 2026 02:08:03 GMT
RUN cmd /S /C #(nop)  EXPOSE 2019
# Fri, 11 Dec 2026 02:08:07 GMT
RUN caddy version
# Fri, 11 Dec 2026 02:08:08 GMT
RUN cmd /S /C #(nop)  CMD ["caddy" "run" "--config" "/etc/caddy/Caddyfile" "--adapter" "caddyfile"]
```

-	Layers:
	-	`sha256:19d474e8e07a14abf46c7d65a8961be5526ae676cfbb43ebf0ac2c3c71b7a3f9`  
		Last Modified: Fri, 11 Dec 2026 00:33:55 GMT  
		Size: 126.7 MB (126655052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f409ff2233e562968e1358c0c32824ee8efcad09f82194a7ef8d9fd424c2dc19`  
		Last Modified: Fri, 11 Dec 2026 02:08:18 GMT  
		Size: 76.9 KB (76863 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:27dc6b5c88436f734a94e7b03389ae3638d9a678e443bd43fbdda1bfca22c4c8`  
		Last Modified: Fri, 11 Dec 2026 02:08:20 GMT  
		Size: 18.5 MB (18498206 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:696d91cf5de417e83cbfb4999c6abdd4bbc9b293b88da11886270885458fbdf1`  
		Last Modified: Fri, 11 Dec 2026 02:08:17 GMT  
		Size: 321.7 KB (321662 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ff1d0f3de65bdc16df599bc3eebc8828881308a97c31cac8f8780c4f3aa55e7d`  
		Last Modified: Fri, 11 Dec 2026 02:08:17 GMT  
		Size: 109.9 KB (109928 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:896396b02f6386ebf0794b2b8629468eeb06306608618969341f48a0bd89f4b9`  
		Last Modified: Fri, 11 Dec 2026 02:08:17 GMT  
		Size: 1.1 KB (1072 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:38810624c3f5b996b5677f4a3f047cfeaba2a7ab5816d160302f7d826663240f`  
		Last Modified: Fri, 11 Dec 2026 02:08:16 GMT  
		Size: 1.1 KB (1065 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6b4ae1928a9ffe6a42374392e173899d697864c4785ee9a4b019454f4e60267c`  
		Last Modified: Fri, 11 Dec 2026 02:08:16 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:abde3a86a29e5f46d07d299c57031c752ec8eab1fc8e1374d8b4ade66de61936`  
		Last Modified: Fri, 11 Dec 2026 02:08:16 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7d2848645514a9cad371c58001b696f90b3faf38159d466fb62634ad5c59b8fb`  
		Last Modified: Fri, 11 Dec 2026 02:08:15 GMT  
		Size: 1.1 KB (1075 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:382e7f8846b4f0cb16afd303d720986c7c89010099e487806300bddd28132af8`  
		Last Modified: Fri, 11 Dec 2026 02:08:15 GMT  
		Size: 1.0 KB (1041 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ab75e148de79004ab81fb291254161ddb320e6ca3ca29357ca9bafd3ac07f410`  
		Last Modified: Fri, 11 Dec 2026 02:08:14 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a0a83930a22cdf02a0f0f5a71b7fba58b4a2b0c5d41d43d3f77c78a5852db3fd`  
		Last Modified: Fri, 11 Dec 2026 02:08:14 GMT  
		Size: 1.1 KB (1062 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:89fd9b4f76f0b38ddf7894476fb84fff5604ee5d862543c47d8884bbc8cc51de`  
		Last Modified: Fri, 11 Dec 2026 02:08:14 GMT  
		Size: 1.0 KB (1041 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b3f491412f2b71d60441dff3d0ad96025cb4794f729d03b5eeed328b6597bbe1`  
		Last Modified: Fri, 11 Dec 2026 02:08:14 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:656acc42cfbf5171f704825dce1338b605439ab676fdaabee4bc8f713e2c663b`  
		Last Modified: Fri, 11 Dec 2026 02:08:14 GMT  
		Size: 1.1 KB (1083 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:169d495934dbf247011b00d2f507ce1d015b50136361d113a9b5c6e717e5cfe4`  
		Last Modified: Fri, 11 Dec 2026 02:08:12 GMT  
		Size: 1.1 KB (1080 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:616e09dd83efb3364215cb5c70f0960fe1318c3a18df6b054b2426b95ef41beb`  
		Last Modified: Fri, 11 Dec 2026 02:08:12 GMT  
		Size: 1.1 KB (1076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:62e95b5d089e2a318d613f5151a426c999d71744983c7868c6d412715092d665`  
		Last Modified: Fri, 11 Dec 2026 02:08:12 GMT  
		Size: 1.1 KB (1068 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:097f8c81b290cda2dda1ccd4bfbaf721765cc5e8f0f52579ddb61da797283d9d`  
		Last Modified: Fri, 11 Dec 2026 02:08:12 GMT  
		Size: 110.4 KB (110395 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dd54ed8b04b4ef2c062e37820f277c4366d6b5868958243fceb5b2f97b31aaf7`  
		Last Modified: Fri, 11 Dec 2026 02:08:12 GMT  
		Size: 1.1 KB (1063 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
