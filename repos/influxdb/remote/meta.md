## `influxdb:meta`

```console
$ docker pull influxdb@sha256:e351aeb7eaf47245987f01e2a6c4752cfe2b0c711ae49e0609467fc355684f97
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:meta` - linux; amd64

```console
$ docker pull influxdb@sha256:0ed4bff7d211dc5a96434df818d4c5a7bdce7b8407ee06797214f8de4a676ea7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **96.0 MB (96029192 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac61283f64125c82ad085c21996b97fee0dde2a7eb19f3cc61011c358dcc2e66`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd-meta"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:33:12 GMT
ENV INFLUXDB_VERSION=1.12.5-c1.12.5
# Sat, 19 Dec 2026 03:33:12 GMT
ENV INFLUXDB_PR=
# Sat, 19 Dec 2026 03:33:12 GMT
ENV INFLUXDB_PV=1.12.5-c1.12.5
# Sat, 19 Dec 2026 03:33:12 GMT
RUN curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"         "influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     rm -r "influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"           "influxdb-meta_${INFLUXDB_PV}_amd64.deb"           /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:33:12 GMT
COPY influxdb-meta.conf /etc/influxdb/influxdb-meta.conf # buildkit
# Sat, 19 Dec 2026 03:33:12 GMT
EXPOSE map[8091/tcp:{}]
# Sat, 19 Dec 2026 03:33:12 GMT
VOLUME [/var/lib/influxdb]
# Sat, 19 Dec 2026 03:33:12 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:33:12 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 03:33:12 GMT
CMD ["influxd-meta"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcb5545b0627b3b5f7cfdb75f24a30a9151b562e528228165cd9da5378672096`  
		Last Modified: Sat, 19 Dec 2026 03:33:22 GMT  
		Size: 23.6 MB (23621530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef2c68918cc6e31333e54aa2755a247756e4f304ea5ac54dd4d289ee519fc422`  
		Last Modified: Sat, 19 Dec 2026 03:33:21 GMT  
		Size: 199.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe518994059cd2568e030484587d279950833d4d066fe37767ff7f7e8e38f823`  
		Last Modified: Sat, 19 Dec 2026 03:33:21 GMT  
		Size: 373.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:meta` - unknown; unknown

```console
$ docker pull influxdb@sha256:1f860ec916e7ccc5756e985c9c889c674b84f9b108e8744f7f3b293df155ca17
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4829495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f0a348ca93e88e7e38ea5e858719dd8fe1ebcec03e491b65f68d84febbbc27e8`

```dockerfile
```

-	Layers:
	-	`sha256:969a0325e6788b2e97dd30ff8c436fde3c0365ec650efab6e484e524520a52d6`  
		Last Modified: Sat, 19 Dec 2026 03:33:21 GMT  
		Size: 4.8 MB (4816831 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:69e4b63fc91cf4427fecbfb06b1c387ddddd6a764f4cc2d8c6bb63b32354b009`  
		Last Modified: Sat, 19 Dec 2026 03:33:22 GMT  
		Size: 12.7 KB (12664 bytes)  
		MIME: application/vnd.in-toto+json
