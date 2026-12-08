## `influxdb:data-alpine`

```console
$ docker pull influxdb@sha256:c60d7821f359eb2bece86a373c841689762a22e44b20b719e9626fb74be7f769
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:data-alpine` - linux; amd64

```console
$ docker pull influxdb@sha256:ad9836bc4789dfd1534a07b3572c13586a822a5ebc6b30a75627e1452e0cfb7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **62.0 MB (61992781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2426c5e66db2dbb89e37c753a09bcd8fa60b39f1051b46abd6a4ea9afd1e462c`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 21:03:44 GMT
RUN apk add --no-cache tzdata bash ca-certificates &&     update-ca-certificates # buildkit
# Tue, 08 Dec 2026 21:03:49 GMT
ENV INFLUXDB_VERSION=1.12.5-c1.12.5
# Tue, 08 Dec 2026 21:03:49 GMT
ENV INFLUXDB_PR=
# Tue, 08 Dec 2026 21:03:49 GMT
ENV INFLUXDB_PV=1.12.5-c1.12.5
# Tue, 08 Dec 2026 21:03:49 GMT
RUN apk add --no-cache --virtual .build-deps curl gnupg tar &&     curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"         "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     tar -xvf "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz"         -C /usr/bin --strip-components 1 --wildcards             'influxdb-*/influx'             'influxdb-*/influx_inspect'             'influxdb-*/influxd' &&     rm "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"        "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     apk del .build-deps # buildkit
# Tue, 08 Dec 2026 21:03:49 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 08 Dec 2026 21:03:49 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:03:49 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:03:49 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:03:49 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 08 Dec 2026 21:03:49 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:03:49 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a066a7e1f3d00856fabb579f52757d19dd63678e898f5d885bd1fd775a5be13`  
		Last Modified: Tue, 08 Dec 2026 21:04:01 GMT  
		Size: 1.2 MB (1225124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7472dcde958b571f589ba8b5c40cefe6f7e7868748cca459ca273d8b984767f8`  
		Last Modified: Tue, 08 Dec 2026 21:04:03 GMT  
		Size: 56.9 MB (56913295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e5908eb9c6aaf3f822867326909b4205fe059bb0bfc20b195e0de50c9762f31`  
		Last Modified: Tue, 08 Dec 2026 21:04:01 GMT  
		Size: 241.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:beb5f4571b3cf4096c3c337595c9f911041b029b2b139702eeea0efe69b67c3e`  
		Last Modified: Tue, 08 Dec 2026 21:04:01 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:993860be2c6d57aacb10dc1f6835f2eb7d51891a1ac38f847cb3e85dfdf601f5`  
		Last Modified: Tue, 08 Dec 2026 21:04:02 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:data-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:434a3629aad9b86a2bf4d303b67063dbf03e2ff83a6c744f46e3502efbf87e6d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **790.3 KB (790273 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:600975f3607926a57ff650e6817c662fa2bbeed4c5081733a4c9765215262ee0`

```dockerfile
```

-	Layers:
	-	`sha256:fb14e33628ae3a587bbc47de00b2e795357468b88cb9b65a1aa9f8e48056db54`  
		Last Modified: Tue, 08 Dec 2026 21:04:01 GMT  
		Size: 774.7 KB (774743 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e445b4f54e3caa791261e18ff714dec227a8bc51f8893623fe4c775c5af35121`  
		Last Modified: Tue, 08 Dec 2026 21:04:01 GMT  
		Size: 15.5 KB (15530 bytes)  
		MIME: application/vnd.in-toto+json
