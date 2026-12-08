## `influxdb:meta-alpine`

```console
$ docker pull influxdb@sha256:b0d320f89e58913527b9d545e74074fbabc8f636bb497b0d7fd1c2a4f390e9c8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:meta-alpine` - linux; amd64

```console
$ docker pull influxdb@sha256:57e9cf2334b8259bda178ecfcf6f8660a17a000c1c4f8788cc39b7a6ef231d6e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **31.6 MB (31550121 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b78704d1c226b5a57276a2ce2feca4105435da352ff14d3d2eba77d0e5e0e3aa`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd-meta"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 21:04:04 GMT
RUN apk add --no-cache tzdata bash ca-certificates &&     update-ca-certificates # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
ENV INFLUXDB_VERSION=1.12.5-c1.12.5
# Tue, 08 Dec 2026 21:04:08 GMT
ENV INFLUXDB_PR=
# Tue, 08 Dec 2026 21:04:08 GMT
ENV INFLUXDB_PV=1.12.5-c1.12.5
# Tue, 08 Dec 2026 21:04:08 GMT
RUN apk add --no-cache --virtual .build-deps curl gnupg tar &&     curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"         "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     tar -xvf "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz"         -C /usr/bin --strip-components 1 --wildcards             'influxdb-*/influxd-ctl'             'influxdb-*/influxd-meta' &&     rm "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"        "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     apk del .build-deps # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
COPY influxdb-meta.conf /etc/influxdb/influxdb-meta.conf # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
EXPOSE map[8091/tcp:{}]
# Tue, 08 Dec 2026 21:04:08 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:04:08 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:08 GMT
CMD ["influxd-meta"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ada7b203d02c66cb523e8d2a6ed922c14b00616d98192dda68117937f88a897e`  
		Last Modified: Tue, 08 Dec 2026 21:04:15 GMT  
		Size: 1.2 MB (1225095 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f4fa7fb8432e4dfc4ee68ee0ebadf213a53af1c8400960b9d2b1c8fc33315e9`  
		Last Modified: Tue, 08 Dec 2026 21:04:16 GMT  
		Size: 26.5 MB (26471872 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba06a88bf1e78119c294f1a08fe103f4c5b2b33ec1d623fbca98211377d14d49`  
		Last Modified: Tue, 08 Dec 2026 21:04:15 GMT  
		Size: 193.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:468af013b97601d72627acc20bdf239b6df30f03013d188430306bdfa12eea7a`  
		Last Modified: Tue, 08 Dec 2026 21:04:15 GMT  
		Size: 372.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:meta-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:72329f2f64e361dcc8e9b83969fc4dfa1b8c6610ba0f626835415cf1e1d24fbc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **682.5 KB (682513 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e131004034c452ce9aba5726242a2d704d6b17d51c3def5699bfa1a9c9cb5235`

```dockerfile
```

-	Layers:
	-	`sha256:39a7ff83e53c237f23d9f410d903d1bf98f973ed44d8e743ef46009b4b475d20`  
		Last Modified: Tue, 08 Dec 2026 21:04:15 GMT  
		Size: 668.6 KB (668581 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:993d5aff10ddc22b5d60c4c7b9afccbd1cb45b6ee9608413f4c49af9bc5c3b5e`  
		Last Modified: Tue, 08 Dec 2026 21:04:15 GMT  
		Size: 13.9 KB (13932 bytes)  
		MIME: application/vnd.in-toto+json
