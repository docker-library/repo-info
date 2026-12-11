## `caddy:2-nanoserver`

```console
$ docker pull caddy@sha256:959da1824bc281ca4ea8e2ccb2a10a3d4993f020029a5ab1494768eea318160b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `caddy:2-nanoserver` - windows version 10.0.26100.34034; amd64

```console
$ docker pull caddy@sha256:b53fb1121c66b373bbcb1e5a319baa36728e1630a8a010fd28cf0f6a5080cbd0
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.6 MB (219620613 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:057e21a1319808a18771a18884c75f329bd404b27d7778f3df4ff7926711a64b`
-	Default Command: `["caddy","run","--config","\/etc\/caddy\/Caddyfile","--adapter","caddyfile"]`

```dockerfile
# Wed, 09 Dec 2026 20:17:49 GMT
RUN Apply image 10.0.26100.34034
# Fri, 11 Dec 2026 01:39:24 GMT
RUN cmd /S /C mkdir c:\config && mkdir c:\data && mkdir c:\etc\caddy && mkdir c:\usr\share\caddy
# Fri, 11 Dec 2026 01:39:26 GMT
RUN cmd /S /C #(nop) COPY file:f6fd9f7c8bd53ad2dea712d2b3468beaa8adaf6a9b8689f2f467c74c0f14078e in c:\caddy.exe 
# Fri, 11 Dec 2026 01:39:29 GMT
RUN cmd /S /C curl -fsSL -o c:\etc\caddy\Caddyfile https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/config/Caddyfile
# Fri, 11 Dec 2026 01:39:33 GMT
RUN cmd /S /C curl -fsSL -o c:\usr\share\caddy\index.html https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/welcome/index.html
# Fri, 11 Dec 2026 01:39:33 GMT
RUN cmd /S /C #(nop)  ENV XDG_CONFIG_HOME=c:/config
# Fri, 11 Dec 2026 01:39:34 GMT
RUN cmd /S /C #(nop)  ENV XDG_DATA_HOME=c:/data
# Fri, 11 Dec 2026 01:39:35 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.version=v2.11.9
# Fri, 11 Dec 2026 01:39:36 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.title=Caddy
# Fri, 11 Dec 2026 01:39:36 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.description=a powerful, enterprise-ready, open source web server with automatic HTTPS written in Go
# Fri, 11 Dec 2026 01:39:37 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.url=https://caddyserver.com
# Fri, 11 Dec 2026 01:39:37 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.documentation=https://caddyserver.com/docs
# Fri, 11 Dec 2026 01:39:38 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.vendor=Light Code Labs
# Fri, 11 Dec 2026 01:39:38 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.licenses=Apache-2.0
# Fri, 11 Dec 2026 01:39:39 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.source=https://github.com/caddyserver/caddy-docker
# Fri, 11 Dec 2026 01:39:40 GMT
RUN cmd /S /C #(nop)  EXPOSE 80
# Fri, 11 Dec 2026 01:39:40 GMT
RUN cmd /S /C #(nop)  EXPOSE 443
# Fri, 11 Dec 2026 01:39:41 GMT
RUN cmd /S /C #(nop)  EXPOSE 443/udp
# Fri, 11 Dec 2026 01:39:41 GMT
RUN cmd /S /C #(nop)  EXPOSE 2019
# Fri, 11 Dec 2026 01:39:47 GMT
RUN caddy version
# Fri, 11 Dec 2026 01:39:48 GMT
RUN cmd /S /C #(nop)  CMD ["caddy" "run" "--config" "/etc/caddy/Caddyfile" "--adapter" "caddyfile"]
```

-	Layers:
	-	`sha256:c3a87e995b04a1c9a14d50d9ca3dad05d570e0f645c39141879cf0b2dd38c868`  
		Last Modified: Thu, 10 Dec 2026 19:05:24 GMT  
		Size: 200.5 MB (200494499 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4b48ea4841a9a3ca0a56b7fa5d4286e9153046a595975ea950514c1ff50cec9e`  
		Last Modified: Fri, 11 Dec 2026 01:39:57 GMT  
		Size: 71.5 KB (71491 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:63b23af6eba9c39b8e312f615d06a357ecc1ef4782cdd6684931c130f7831f25`  
		Last Modified: Fri, 11 Dec 2026 01:39:59 GMT  
		Size: 18.5 MB (18498171 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:be2685372e9a82daad444346429e21d335ba8b0297d1f05e0e31ff55511b9442`  
		Last Modified: Fri, 11 Dec 2026 01:39:57 GMT  
		Size: 320.1 KB (320056 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:aec57b36fa9c6a5607df9bbc10578181a7337ba9d0f132ee62a3180e32f5ae78`  
		Last Modified: Fri, 11 Dec 2026 01:39:57 GMT  
		Size: 110.3 KB (110318 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1eb4c24ec0f399184afe3d7d817412ca7933c72f235fb8452d03a63fda859c0c`  
		Last Modified: Fri, 11 Dec 2026 01:39:57 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:af46959710fe4c52714722f2866fd80767f1fad0bb56e6aa7adf0740ec10c58b`  
		Last Modified: Fri, 11 Dec 2026 01:39:55 GMT  
		Size: 1.0 KB (1034 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bd721ddadd44401d82a00fe09a82ad8989f0304b3cbb19b00d56bc720774b326`  
		Last Modified: Fri, 11 Dec 2026 01:39:55 GMT  
		Size: 1.1 KB (1053 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:779aff1d48a07d65a7e51cc1886a4d744ee157c67554655ce83a3d86c889b176`  
		Last Modified: Fri, 11 Dec 2026 01:39:55 GMT  
		Size: 1.0 KB (1035 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fc2fb93114079f4adddb4862815a2e8127ffe83c5fb8b78731f61601644deca0`  
		Last Modified: Fri, 11 Dec 2026 01:39:55 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1484ae6d33cfbe50d3f151dd99a9c9f411b16d0c850d7ec4d09ebd12133f644a`  
		Last Modified: Fri, 11 Dec 2026 01:39:55 GMT  
		Size: 1.0 KB (1012 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5e61b8e7c5da9710c2a332b08f9ca7ce28cc2dfc44fa68c05416e1062700a789`  
		Last Modified: Fri, 11 Dec 2026 01:39:54 GMT  
		Size: 1.0 KB (1037 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7d75387b4cd4886aa24561176656ae89aee29d343c2fa5e8f6e5cd74745000f6`  
		Last Modified: Fri, 11 Dec 2026 01:39:53 GMT  
		Size: 1.0 KB (1034 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bff2558e4f12a4f2854fdaf91f616510d776003ec7117758f7576df971d836ec`  
		Last Modified: Fri, 11 Dec 2026 01:39:53 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:81fc6f8452420cfb1aa40934d091bdea92f24cbd649951a3dcce73f819d867a4`  
		Last Modified: Fri, 11 Dec 2026 01:39:53 GMT  
		Size: 1.0 KB (1039 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2417385d460add8af8841582386f7b6bcd1773cb6ef7684ad60108e7856e2eee`  
		Last Modified: Fri, 11 Dec 2026 01:39:53 GMT  
		Size: 1.0 KB (1034 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dee15c9289691b33cb2af7f3a8050a9429b799979e4db0fcceff5c060ecc516c`  
		Last Modified: Fri, 11 Dec 2026 01:39:52 GMT  
		Size: 1.0 KB (1032 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:31b61ab7f56f1fe0eac32a5bdf679b8ba15bf9b174860388ccce063597a74089`  
		Last Modified: Fri, 11 Dec 2026 01:39:52 GMT  
		Size: 1.0 KB (1035 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b6adb4752fef0fe8ea6f1199f854aa6bf53b87d45b309357c9f299e5a6844009`  
		Last Modified: Fri, 11 Dec 2026 01:39:52 GMT  
		Size: 1.0 KB (1010 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:232e17cab74f0bebe3e87200319f91ee5f3eabe14b29e015aeaa03af54316ff9`  
		Last Modified: Fri, 11 Dec 2026 01:39:52 GMT  
		Size: 110.6 KB (110584 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:769fabad29fad6325badfd3b436dbcc15f52ebd186f29ca43c5bbb5c9454fe65`  
		Last Modified: Fri, 11 Dec 2026 01:39:52 GMT  
		Size: 1.0 KB (1037 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `caddy:2-nanoserver` - windows version 10.0.20348.6019; amd64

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
