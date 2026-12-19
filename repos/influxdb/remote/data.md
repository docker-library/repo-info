## `influxdb:data`

```console
$ docker pull influxdb@sha256:7928d307eff9201bd3c86915466eb3577f4272417640fac229302f0b5e5e9564
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:data` - linux; amd64

```console
$ docker pull influxdb@sha256:775e3286100c63a88bbd43cba23953c269f265954f29973fb820eb51a7cf359a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.5 MB (126481444 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88e212356ddc0d10d5c9ccae977bb95fd0cd83c9280def754b651fb999d03d05`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:33:00 GMT
ENV INFLUXDB_VERSION=1.12.5-c1.12.5
# Sat, 19 Dec 2026 03:33:00 GMT
ENV INFLUXDB_PR=
# Sat, 19 Dec 2026 03:33:00 GMT
ENV INFLUXDB_PV=1.12.5-c1.12.5
# Sat, 19 Dec 2026 03:33:00 GMT
RUN curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"         "influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     rm -r "influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"           "influxdb-data_${INFLUXDB_PV}_amd64.deb"           /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:33:00 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Sat, 19 Dec 2026 03:33:00 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 03:33:00 GMT
VOLUME [/var/lib/influxdb]
# Sat, 19 Dec 2026 03:33:00 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:33:00 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Sat, 19 Dec 2026 03:33:00 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 03:33:00 GMT
CMD ["influxd"]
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
	-	`sha256:b5d0bf554aae594cb164f8bdbe786f08d998ed9d347a3cdc63918bb308805ae0`  
		Last Modified: Sat, 19 Dec 2026 03:33:15 GMT  
		Size: 54.1 MB (54072579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3de87a24f3b1a643e86d6375c98d9ca6483c30d6d65138154bf8ef477597c1bf`  
		Last Modified: Sat, 19 Dec 2026 03:33:14 GMT  
		Size: 242.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f21f5cc47e5ad785dd1290fe79aaa0c8954bfa74931c8c2509fa37cdb8a2012d`  
		Last Modified: Sat, 19 Dec 2026 03:33:14 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7edf2e7de14a72fad7c9c3b9824fda60ad3c50ece6bb9c9b46d817f96dcc109`  
		Last Modified: Sat, 19 Dec 2026 03:33:14 GMT  
		Size: 1.3 KB (1282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:data` - unknown; unknown

```console
$ docker pull influxdb@sha256:99cd15206bd1ef37d46904dd82ca636ede4215504a9e010e6a6bdfac249636cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5150160 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:380309d09e99eb32a73c68a3b5a0ee886a29d1abf0f91f48b0544edfb0a9f02a`

```dockerfile
```

-	Layers:
	-	`sha256:6a4acb8af0cbb10994a8a29fb045967ecff092ac26f8f9a435998c53c569f4da`  
		Last Modified: Sat, 19 Dec 2026 03:33:14 GMT  
		Size: 5.1 MB (5136006 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9840d5fdb4b4f76c2378ef357042d9a0d2c3c2558c14aacf8935937da7f9362c`  
		Last Modified: Sat, 19 Dec 2026 03:33:14 GMT  
		Size: 14.2 KB (14154 bytes)  
		MIME: application/vnd.in-toto+json
