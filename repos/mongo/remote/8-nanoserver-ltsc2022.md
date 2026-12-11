## `mongo:8-nanoserver-ltsc2022`

```console
$ docker pull mongo@sha256:849769b604bd021d8bc85f4acc50512028c229a7ae5fa927b676286f095dfb01
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.list.v2+json`
-	Platforms: 1
	-	windows version 10.0.20348.6019; amd64

### `mongo:8-nanoserver-ltsc2022` - windows version 10.0.20348.6019; amd64

```console
$ docker pull mongo@sha256:4ade1687459509d5dc3ef6cb2753ee6610c869cfae4d3ffb7365b48aea515fb9
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 GB (1050682231 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90bedc3e6992879ebdb70c8c5991768b3644c6cfb448c80c18678ef6708a248e`
-	Default Command: `["mongod","--bind_ip_all"]`
-	`SHELL`: `["cmd","\/S","\/C"]`

```dockerfile
# Wed, 09 Dec 2026 16:15:48 GMT
RUN Apply image 10.0.20348.6019
# Fri, 11 Dec 2026 01:34:08 GMT
SHELL [cmd /S /C]
# Fri, 11 Dec 2026 01:34:09 GMT
USER ContainerAdministrator
# Fri, 11 Dec 2026 01:34:13 GMT
RUN setx /m PATH "C:\mongodb\bin;%PATH%"
# Fri, 11 Dec 2026 01:34:15 GMT
USER ContainerUser
# Fri, 11 Dec 2026 01:34:17 GMT
COPY multi:edf1670f741f0c0f034ec218dc51015484becee19afd9d4d712d1a864fd379ff in C:\Windows\System32\ 
# Fri, 11 Dec 2026 01:34:18 GMT
ENV MONGO_VERSION=8.3.18
# Fri, 11 Dec 2026 01:35:01 GMT
COPY dir:08d9cbe6baeb1a2287ffbaa2305dec461a70794da4e6239fc802cf6ab2ba9677 in C:\mongodb 
# Fri, 11 Dec 2026 01:35:33 GMT
RUN mongod --version
# Fri, 11 Dec 2026 01:35:33 GMT
VOLUME [C:\data\db C:\data\configdb]
# Fri, 11 Dec 2026 01:35:34 GMT
EXPOSE 27017
# Fri, 11 Dec 2026 01:35:34 GMT
CMD ["mongod" "--bind_ip_all"]
```

-	Layers:
	-	`sha256:19d474e8e07a14abf46c7d65a8961be5526ae676cfbb43ebf0ac2c3c71b7a3f9`  
		Last Modified: Fri, 11 Dec 2026 00:33:55 GMT  
		Size: 126.7 MB (126655052 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:115cec26bc5b1757338f2e58bad9de71c17bfd1fb4cc6ccecf28f8a491df3e8f`  
		Last Modified: Fri, 11 Dec 2026 01:35:47 GMT  
		Size: 1.1 KB (1081 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:552a328405f6da341bf4a178e4cf24f51201f1922f2c8f4ca11e3bd14ea8c1ef`  
		Last Modified: Fri, 11 Dec 2026 01:35:46 GMT  
		Size: 1.0 KB (1045 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:64401444c918d87e27791ce563e19c51b75ab80e725d23e2175dd26f79644a56`  
		Last Modified: Fri, 11 Dec 2026 01:35:46 GMT  
		Size: 78.8 KB (78827 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a0a899c0522571f4823e2adbf9e4a9ecd0ef4ef58339756134c3a03f54aeb85a`  
		Last Modified: Fri, 11 Dec 2026 01:35:45 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ccd475be304f9b4f47572b2930a698af70365cca4464bad5a3b6687b0fb21ab4`  
		Last Modified: Fri, 11 Dec 2026 01:35:45 GMT  
		Size: 300.4 KB (300395 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:96118cc9dbdc9525c78df0dbdbcd353fd82f79089422763995e51d386affe3e9`  
		Last Modified: Fri, 11 Dec 2026 01:35:45 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2a01667efac4cbfbb02b71388a2079760eccce496b93cfa3ec881ff4e762344e`  
		Last Modified: Fri, 11 Dec 2026 01:36:54 GMT  
		Size: 923.6 MB (923553794 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fd147bd373ee16573dfe0193d878024e81af786ee56dcd052dade3e2206f4513`  
		Last Modified: Fri, 11 Dec 2026 01:35:43 GMT  
		Size: 86.7 KB (86738 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d6e164f5b51bcebea05973650c8f40104e0f0e50d0308f4cec52e3c9f644ba10`  
		Last Modified: Fri, 11 Dec 2026 01:35:43 GMT  
		Size: 1.1 KB (1071 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0fa96e6b057cb2aa00986bb4add458aeae0b54a5c7b2c19b03586a69f5df1c94`  
		Last Modified: Fri, 11 Dec 2026 01:35:44 GMT  
		Size: 1.1 KB (1071 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c6bb5cc85d2a096f362c195e50f4d3e15f97204f0bb5f5011fbe392af6098bc9`  
		Last Modified: Fri, 11 Dec 2026 01:35:43 GMT  
		Size: 1.1 KB (1069 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
