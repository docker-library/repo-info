## `influxdb:3-core`

```console
$ docker pull influxdb@sha256:99894fb21b9e988f24194a33801e375d94cd1c2fd9611ec248e76493eaed028f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3-core` - linux; amd64

```console
$ docker pull influxdb@sha256:54f7f3ea3d99dd56ebdbae05346dcfb2c9a7c551d74262cbfd67a2c18b0652aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **156.7 MB (156741286 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41c697ab1383f4ba18dc9d929f284e773982340c3963489019680e9043287d19`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Fri, 18 Dec 2026 00:00:35 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Fri, 18 Dec 2026 00:00:35 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB_VERSION=3.12.4
# Fri, 18 Dec 2026 00:00:42 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:00:42 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:00:42 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:00:42 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:00:42 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35da7355b19c1a40d7ea8a2ae6b0b432672e501227c83a28bfb22b4fb177a336`  
		Last Modified: Fri, 18 Dec 2026 00:01:29 GMT  
		Size: 6.6 MB (6621817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9bfc4816ab6ac4bb05cde174cb8bc39abce587b4c3c32811137a70f3256de42`  
		Last Modified: Fri, 18 Dec 2026 00:01:29 GMT  
		Size: 3.6 KB (3650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d064dc51115128d84a650296bc543d0591579a91ca7e98eb3c0ffb468788e4e0`  
		Last Modified: Fri, 18 Dec 2026 00:01:32 GMT  
		Size: 120.3 MB (120319326 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:770f10276132b2b81f9de4e63bbc1078ebab4352cf7392e773da3583590a1f91`  
		Last Modified: Fri, 18 Dec 2026 00:01:29 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec524016024e5531bcf4dd46ec857bd965599287b3648327b684eb139fd3bb8f`  
		Last Modified: Fri, 18 Dec 2026 00:01:30 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:722a24cce178e7cb5de1aa2272fa8411444c9c54e2910f5353e5de90715a442f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2346934 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ed7f9780b97839d7f1d7c39d140f4df3ca717a3b5f0873283e61b20cba6418a`

```dockerfile
```

-	Layers:
	-	`sha256:4af014a403da20341d476d6c44cf73189d99ed08d354b16f490380a566aed195`  
		Last Modified: Fri, 18 Dec 2026 00:01:29 GMT  
		Size: 2.3 MB (2329293 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1a7a981e8d193ef53d5072a765b6a3a61bf5b1b870987decbf5a6ee3372ef7ec`  
		Last Modified: Fri, 18 Dec 2026 00:01:29 GMT  
		Size: 17.6 KB (17641 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3-core` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:d7f84d19ffb97dde74ed50e1671d1fe91113e7163f4bcee361dffdb207d80a29
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **146.3 MB (146274557 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c4e83dcb5bff10549cd821f2db4e9df7e8698a7d3b4d58d327fdadef9631822`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Fri, 18 Dec 2026 00:00:35 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Fri, 18 Dec 2026 00:00:35 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB_VERSION=3.12.4
# Fri, 18 Dec 2026 00:00:42 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:00:43 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:00:43 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:00:43 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:00:43 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:00:43 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:00:43 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:00:43 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:00:43 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:00:43 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75a49c3e3e62db16fc6bb89ec9895798644640cfd9e0d2568ccbc456fc62437a`  
		Last Modified: Fri, 18 Dec 2026 00:01:37 GMT  
		Size: 6.6 MB (6634010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c25d0a958f949d9dd3facc516ac97e223522a16e0bc22649e55aa0ce954eea35`  
		Last Modified: Fri, 18 Dec 2026 00:01:36 GMT  
		Size: 3.7 KB (3651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:814d2035fa03e014d9d0e50457dfb6bbae811ee9699fd02172eb12723106814c`  
		Last Modified: Fri, 18 Dec 2026 00:01:39 GMT  
		Size: 110.7 MB (110668512 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c51cbbc9a47ea3c7f725b209acc41ef4da9b870ae2ac958a5e0acc1deba51f9`  
		Last Modified: Fri, 18 Dec 2026 00:01:36 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec524016024e5531bcf4dd46ec857bd965599287b3648327b684eb139fd3bb8f`  
		Last Modified: Fri, 18 Dec 2026 00:01:30 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:9c34dfcc7f352cfc11cf90c1ef8654f3335b624381146117b511f3fd07961510
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2348165 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0949f8c7be10d60f080877cfbeb077646948788ae974ed12e959ce07e7dd2bdf`

```dockerfile
```

-	Layers:
	-	`sha256:22a5ccc264281c75e7673b137018a67122b40cd0c5fdeed29ea6863307526945`  
		Last Modified: Fri, 18 Dec 2026 00:01:36 GMT  
		Size: 2.3 MB (2330375 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4d6f8d45216b1858eb7ba2ae02262d68fadbcf0709d10c3e2d45b79eb95c34ee`  
		Last Modified: Fri, 18 Dec 2026 00:01:36 GMT  
		Size: 17.8 KB (17790 bytes)  
		MIME: application/vnd.in-toto+json
