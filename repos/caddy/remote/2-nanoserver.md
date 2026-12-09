## `caddy:2-nanoserver`

```console
$ docker pull caddy@sha256:cbb3539be742fb040e9b6f5d5dd8c8d5d1bc990557be5cd725ade5405799f797
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 2
	-	windows version 10.0.26100.34029; amd64
	-	windows version 10.0.20348.6016; amd64

### `caddy:2-nanoserver` - windows version 10.0.26100.34029; amd64

```console
$ docker pull caddy@sha256:8ba0f32825fb98ecffb6e583f62424f4b31569193136a79b63592b6a96b2b9cd
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.6 MB (219606408 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9286d461ddc201a756f2bde836ca006833d21bf2c459a7550494b07d20df4747`
-	Default Command: `["caddy","run","--config","\/etc\/caddy\/Caddyfile","--adapter","caddyfile"]`

```dockerfile
# Sat, 05 Dec 2026 20:30:00 GMT
RUN Apply image 10.0.26100.34029
# Tue, 08 Dec 2026 23:16:02 GMT
RUN cmd /S /C mkdir c:\config && mkdir c:\data && mkdir c:\etc\caddy && mkdir c:\usr\share\caddy
# Tue, 08 Dec 2026 23:16:04 GMT
RUN cmd /S /C #(nop) COPY file:f6fd9f7c8bd53ad2dea712d2b3468beaa8adaf6a9b8689f2f467c74c0f14078e in c:\caddy.exe 
# Tue, 08 Dec 2026 23:16:06 GMT
RUN cmd /S /C curl -fsSL -o c:\etc\caddy\Caddyfile https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/config/Caddyfile
# Tue, 08 Dec 2026 23:16:10 GMT
RUN cmd /S /C curl -fsSL -o c:\usr\share\caddy\index.html https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/welcome/index.html
# Tue, 08 Dec 2026 23:16:10 GMT
RUN cmd /S /C #(nop)  ENV XDG_CONFIG_HOME=c:/config
# Tue, 08 Dec 2026 23:16:11 GMT
RUN cmd /S /C #(nop)  ENV XDG_DATA_HOME=c:/data
# Tue, 08 Dec 2026 23:16:11 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.version=v2.11.9
# Tue, 08 Dec 2026 23:16:12 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.title=Caddy
# Tue, 08 Dec 2026 23:16:13 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.description=a powerful, enterprise-ready, open source web server with automatic HTTPS written in Go
# Tue, 08 Dec 2026 23:16:13 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.url=https://caddyserver.com
# Tue, 08 Dec 2026 23:16:13 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.documentation=https://caddyserver.com/docs
# Tue, 08 Dec 2026 23:16:14 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.vendor=Light Code Labs
# Tue, 08 Dec 2026 23:16:14 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.licenses=Apache-2.0
# Tue, 08 Dec 2026 23:16:15 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.source=https://github.com/caddyserver/caddy-docker
# Tue, 08 Dec 2026 23:16:16 GMT
RUN cmd /S /C #(nop)  EXPOSE 80
# Tue, 08 Dec 2026 23:16:16 GMT
RUN cmd /S /C #(nop)  EXPOSE 443
# Tue, 08 Dec 2026 23:16:17 GMT
RUN cmd /S /C #(nop)  EXPOSE 443/udp
# Tue, 08 Dec 2026 23:16:17 GMT
RUN cmd /S /C #(nop)  EXPOSE 2019
# Tue, 08 Dec 2026 23:16:20 GMT
RUN caddy version
# Tue, 08 Dec 2026 23:16:21 GMT
RUN cmd /S /C #(nop)  CMD ["caddy" "run" "--config" "/etc/caddy/Caddyfile" "--adapter" "caddyfile"]
```

-	Layers:
	-	`sha256:2f4bb0f36745013d9f150cc30c193fc12282f83c776d4dbbc6dbcab73a515e60`  
		Last Modified: Tue, 08 Dec 2026 19:05:45 GMT  
		Size: 200.5 MB (200480225 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a9d38a4e9b6b8a89271ef6a97285a7254c7536e1b55e2a534b84300a6e8e59a0`  
		Last Modified: Tue, 08 Dec 2026 23:16:30 GMT  
		Size: 72.2 KB (72200 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:149b9d79b0044548b3eee7f1b3af6c87872c470bd9c1629fd6e23d93665aed9e`  
		Last Modified: Tue, 08 Dec 2026 23:16:32 GMT  
		Size: 18.5 MB (18498180 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bc1353fc9441f349cb62bee08505b5f83e962ead70414d5312968efd791c78b5`  
		Last Modified: Tue, 08 Dec 2026 23:16:30 GMT  
		Size: 319.1 KB (319066 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:084893b451c3bedab867f3281838d5502583fcfb6c8b7ef47024249a914fc460`  
		Last Modified: Tue, 08 Dec 2026 23:16:30 GMT  
		Size: 111.1 KB (111092 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:438da107fe93c6405884933410b1ab89c992b2bb4c83284f11ec7a43441a56d4`  
		Last Modified: Tue, 08 Dec 2026 23:16:30 GMT  
		Size: 1.0 KB (1041 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:41e3a384e0aac7f9d7ecd900b67e76664f7ab90b3e4ac7968c80a1000967b136`  
		Last Modified: Tue, 08 Dec 2026 23:16:29 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:086bcbff8502094962972eec1ba73f167dfc1a9ee0bb0835e114cf9db447d5e7`  
		Last Modified: Tue, 08 Dec 2026 23:16:28 GMT  
		Size: 1.0 KB (1038 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:39417b8b16b59872d7fbd81336ebb15a96bab642df8264a2775f3d4876022e4e`  
		Last Modified: Tue, 08 Dec 2026 23:16:28 GMT  
		Size: 1.1 KB (1052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e87c22d95bcf2a8d877af86fc6ba677344376b289b63f2581b411d7255edee12`  
		Last Modified: Tue, 08 Dec 2026 23:16:28 GMT  
		Size: 1.0 KB (1047 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4662b96946f7ebbb5111d85c868e599ce3bcdea871eb2e06be90dc3eda3420da`  
		Last Modified: Tue, 08 Dec 2026 23:16:28 GMT  
		Size: 1.0 KB (1038 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:138f2c2de5debf398f1e38c9d5f7de635855d5aa79f697d1ff12c4c1060c2df2`  
		Last Modified: Tue, 08 Dec 2026 23:16:27 GMT  
		Size: 1.1 KB (1095 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f1f52df0d13a69581bcaf900ea42b014460f1f2328f2d3fb331a803be6e18b71`  
		Last Modified: Tue, 08 Dec 2026 23:16:27 GMT  
		Size: 1.0 KB (1007 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:29472a5fb72a75ca814fc8c111a66d0b62ae37fbaeb7d52e67e3e8084cbeb15d`  
		Last Modified: Tue, 08 Dec 2026 23:16:27 GMT  
		Size: 1.0 KB (1012 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e34dbc887cc0f68c319a994d8d909ef9464cab8c62a60cec7335e794971b38b0`  
		Last Modified: Tue, 08 Dec 2026 23:16:26 GMT  
		Size: 1.0 KB (1009 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:997ed7dcfcbf831fea4f5b308e3d5975b9b57a5a673c358f3c0c75cf98b104f0`  
		Last Modified: Tue, 08 Dec 2026 23:16:26 GMT  
		Size: 1.0 KB (1010 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3f6370b62653ccc6d26014eaf95f5e1696e9c94883db8bf5e9c6953ce6762513`  
		Last Modified: Tue, 08 Dec 2026 23:16:25 GMT  
		Size: 1.0 KB (1009 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f1ec3166da00f87567f98f9b4b85305f11a81cba36b811a406ef05468c23314c`  
		Last Modified: Tue, 08 Dec 2026 23:16:25 GMT  
		Size: 1.0 KB (1049 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d03d6a15d8e88a3591c92a9d40e471d311d483bcf3a2c858a4571b10443132eb`  
		Last Modified: Tue, 08 Dec 2026 23:16:25 GMT  
		Size: 1.0 KB (1009 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a1d1fdf388c19ce64b1da7cf975cb801564e28aa1a01e5b6e6b6e2f5520ee086`  
		Last Modified: Tue, 08 Dec 2026 23:16:25 GMT  
		Size: 110.2 KB (110172 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fc255770d1091fa7ea7d621a19fb8d0eef9f8c23ec25e981a9b68063d0e53f67`  
		Last Modified: Tue, 08 Dec 2026 23:16:25 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `caddy:2-nanoserver` - windows version 10.0.20348.6016; amd64

```console
$ docker pull caddy@sha256:07f540c11934ad0eb4371248ce4727acd7cc2177cdfab98c8d1e2b320b3f116f
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **145.8 MB (145815440 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc63d625957323391bbbe5d698a971f7a564989ab70ba779f2adf5df186b6f5f`
-	Default Command: `["caddy","run","--config","\/etc\/caddy\/Caddyfile","--adapter","caddyfile"]`

```dockerfile
# Mon, 07 Dec 2026 01:29:53 GMT
RUN Apply image 10.0.20348.6016
# Tue, 08 Dec 2026 23:20:27 GMT
RUN cmd /S /C mkdir c:\config && mkdir c:\data && mkdir c:\etc\caddy && mkdir c:\usr\share\caddy
# Tue, 08 Dec 2026 23:20:29 GMT
RUN cmd /S /C #(nop) COPY file:f6fd9f7c8bd53ad2dea712d2b3468beaa8adaf6a9b8689f2f467c74c0f14078e in c:\caddy.exe 
# Tue, 08 Dec 2026 23:20:33 GMT
RUN cmd /S /C curl -fsSL -o c:\etc\caddy\Caddyfile https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/config/Caddyfile
# Tue, 08 Dec 2026 23:20:35 GMT
RUN cmd /S /C curl -fsSL -o c:\usr\share\caddy\index.html https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/welcome/index.html
# Tue, 08 Dec 2026 23:20:36 GMT
RUN cmd /S /C #(nop)  ENV XDG_CONFIG_HOME=c:/config
# Tue, 08 Dec 2026 23:20:36 GMT
RUN cmd /S /C #(nop)  ENV XDG_DATA_HOME=c:/data
# Tue, 08 Dec 2026 23:20:37 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.version=v2.11.9
# Tue, 08 Dec 2026 23:20:37 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.title=Caddy
# Tue, 08 Dec 2026 23:20:38 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.description=a powerful, enterprise-ready, open source web server with automatic HTTPS written in Go
# Tue, 08 Dec 2026 23:20:38 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.url=https://caddyserver.com
# Tue, 08 Dec 2026 23:20:39 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.documentation=https://caddyserver.com/docs
# Tue, 08 Dec 2026 23:20:39 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.vendor=Light Code Labs
# Tue, 08 Dec 2026 23:20:40 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.licenses=Apache-2.0
# Tue, 08 Dec 2026 23:20:40 GMT
RUN cmd /S /C #(nop)  LABEL org.opencontainers.image.source=https://github.com/caddyserver/caddy-docker
# Tue, 08 Dec 2026 23:20:41 GMT
RUN cmd /S /C #(nop)  EXPOSE 80
# Tue, 08 Dec 2026 23:20:41 GMT
RUN cmd /S /C #(nop)  EXPOSE 443
# Tue, 08 Dec 2026 23:20:42 GMT
RUN cmd /S /C #(nop)  EXPOSE 443/udp
# Tue, 08 Dec 2026 23:20:42 GMT
RUN cmd /S /C #(nop)  EXPOSE 2019
# Tue, 08 Dec 2026 23:20:45 GMT
RUN caddy version
# Tue, 08 Dec 2026 23:20:46 GMT
RUN cmd /S /C #(nop)  CMD ["caddy" "run" "--config" "/etc/caddy/Caddyfile" "--adapter" "caddyfile"]
```

-	Layers:
	-	`sha256:c30dc64c2e3bd5f7d413ae35842a94874dfe4ed5ed13e786d272e29666bba899`  
		Last Modified: Tue, 08 Dec 2026 19:05:37 GMT  
		Size: 126.7 MB (126656363 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2c7cb8d7788f6a0c7889360d5550b5eb171372b10d963714d19fe8b10a0e9faf`  
		Last Modified: Tue, 08 Dec 2026 23:20:55 GMT  
		Size: 76.8 KB (76775 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:95b96ca6ea108f94bc86157f230e1af78ba9271a3e8eade2c4b445d4baca1d03`  
		Last Modified: Tue, 08 Dec 2026 23:20:57 GMT  
		Size: 18.5 MB (18498199 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:839a4f8bc5586c2162a2b188629167bf654226ab92efe966dc0d4503f1a4bb58`  
		Last Modified: Tue, 08 Dec 2026 23:20:55 GMT  
		Size: 328.6 KB (328564 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:67223ce9352ec1c5810a3507d4d731f2fbdc3b5ccca4a1e998357463f891dd13`  
		Last Modified: Tue, 08 Dec 2026 23:20:55 GMT  
		Size: 119.5 KB (119516 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:92bafeabcbccdc4268ee7cdb27cddd309270c5bbf1e782ecbc9c697a8f177e28`  
		Last Modified: Tue, 08 Dec 2026 23:20:55 GMT  
		Size: 1.1 KB (1069 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7b54972203af518995d8cb40ff63dc4e7eb2ec6ddb7ee79072d2964cf10b51f1`  
		Last Modified: Tue, 08 Dec 2026 23:20:53 GMT  
		Size: 1.1 KB (1077 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cb6df91d53fdd4dd5134996f2a854bb508d0414fe912362e03d4b8ad43b12aba`  
		Last Modified: Tue, 08 Dec 2026 23:20:53 GMT  
		Size: 1.1 KB (1070 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:11fa52180fa6cd96aeca780f765ff806b2ef7b103b008284e65cce8f2b6d6759`  
		Last Modified: Tue, 08 Dec 2026 23:20:53 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d31b2b5099965b9c77bdbaaed35aec2b2694b9dfc84d2e6a19c0edf071afe4de`  
		Last Modified: Tue, 08 Dec 2026 23:20:53 GMT  
		Size: 1.1 KB (1071 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:715046944d3a94fe37f28d333ef9de9367f64d7beb31e0f1b7fe910c4ae56103`  
		Last Modified: Tue, 08 Dec 2026 23:20:53 GMT  
		Size: 1.0 KB (1047 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b6a85343db93b3dd5a55aef1cdc1c14ab88b7f5cb2b954aa3c725d52652c0b5c`  
		Last Modified: Tue, 08 Dec 2026 23:20:51 GMT  
		Size: 1.1 KB (1082 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f4e3c97910691fb753714995879943d3d689936f622593768b3660ce8d11a591`  
		Last Modified: Tue, 08 Dec 2026 23:20:51 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ffde4cfb0b5ba40ef429fa3774d7671af6b8cf0629d2895b525f32e51dbad08c`  
		Last Modified: Tue, 08 Dec 2026 23:20:51 GMT  
		Size: 1.1 KB (1073 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f49301ec99503342e9780c5190c998fbc59e5c644b3dc2a38cda5e15bae9ce06`  
		Last Modified: Tue, 08 Dec 2026 23:20:51 GMT  
		Size: 1.0 KB (1039 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:912e97d03d9f63cef28a21f64486a454425ab86a7a0ece896adb5b1d5a7ee911`  
		Last Modified: Tue, 08 Dec 2026 23:20:51 GMT  
		Size: 1.0 KB (1047 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:adb02902786f7951df4ef19897e5d1f74f4bc3cfbaa4a6385a38387375950744`  
		Last Modified: Tue, 08 Dec 2026 23:20:50 GMT  
		Size: 1.1 KB (1071 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d39068636706d170c67f8ae1924284db0a7943df5feeb94a758ee43a80aea14f`  
		Last Modified: Tue, 08 Dec 2026 23:20:50 GMT  
		Size: 1.0 KB (1043 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8bc8e6c3fbfc1e427e7ddaf9619b750081309123de059f85bbe82aaf9dcab236`  
		Last Modified: Tue, 08 Dec 2026 23:20:50 GMT  
		Size: 1.0 KB (1042 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c7aa4d4ca24ccbbd3567efc1d03c9ffce448e673c4e2a3f55a5764248ed7a198`  
		Last Modified: Tue, 08 Dec 2026 23:20:50 GMT  
		Size: 120.2 KB (120154 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e71a1d8e7d1aca7a6e170917039a7cda092ad64c2946c74a6fbd098ab389cc06`  
		Last Modified: Tue, 08 Dec 2026 23:20:50 GMT  
		Size: 1.0 KB (1048 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
