## `influxdb:3-enterprise`

```console
$ docker pull influxdb@sha256:46dda3b294c341507c3de1e1d57561bcf82722bf2dfaab60ba6dbd2a67d7d60e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3-enterprise` - linux; amd64

```console
$ docker pull influxdb@sha256:13c59ca9bbb89350d747077ba9d400e1af494cd8842712b25f9b0cd5280e419f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **204.7 MB (204660923 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:60fc3f7592b94f1e075e88aae5a44ea2a9ddc25c99c17bc7669274e31f8771e8`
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
# Wed, 16 Dec 2026 02:44:02 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 16 Dec 2026 02:44:02 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 16 Dec 2026 02:44:13 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 16 Dec 2026 02:44:13 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 16 Dec 2026 02:44:13 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:44:13 GMT
USER influxdb3
# Wed, 16 Dec 2026 02:44:13 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 16 Dec 2026 02:44:13 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 16 Dec 2026 02:44:13 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 16 Dec 2026 02:44:13 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 16 Dec 2026 02:44:13 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 16 Dec 2026 02:44:13 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 16 Dec 2026 02:44:13 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 16 Dec 2026 02:44:13 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 16 Dec 2026 02:44:13 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93271f2a584ed88422b0d4b094bdc70d0c7dbc8235f495789d1fd7b2dee4c273`  
		Last Modified: Wed, 16 Dec 2026 02:45:06 GMT  
		Size: 6.6 MB (6621801 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d35b104931b6cee5a0740a4362a273ef7ecc961a2a60d34a88472e50886be6f8`  
		Last Modified: Wed, 16 Dec 2026 02:45:05 GMT  
		Size: 3.7 KB (3651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:534252f02d2e9bc9b7428f4b55d058226ae5b6906c3dd6c68a95389d673f88e2`  
		Last Modified: Wed, 16 Dec 2026 02:45:09 GMT  
		Size: 168.2 MB (168238976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0a9384c3e41213f9d9f1b6343b0c816dd567512d4d60f130ef952454ecebc40`  
		Last Modified: Wed, 16 Dec 2026 02:45:06 GMT  
		Size: 520.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5846d07d04c36407129f559a9f38f8c022b4304bbf73ba9a1fd3440af7afa433`  
		Last Modified: Wed, 16 Dec 2026 02:45:07 GMT  
		Size: 150.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:7a17ff00ca09e5038459561db5209655a727efd2a82ca4c50070df67cbdc9b0e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2347171 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d26d750945e729968daa2867872f405047a2a097f1a974fd16eea7c6ba1eeda1`

```dockerfile
```

-	Layers:
	-	`sha256:05bc4b48f24657286b67d9eaac6c78f6d9c6af6a96f8af852b9d77e1770ee7c9`  
		Last Modified: Wed, 16 Dec 2026 02:45:06 GMT  
		Size: 2.3 MB (2329351 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bc3c2b1a6405fa86f1bddba44f1acfad5b5a8e931963fc9f0c63586a41021062`  
		Last Modified: Wed, 16 Dec 2026 02:45:05 GMT  
		Size: 17.8 KB (17820 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3-enterprise` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:37dd7ee6d75bca32eb26dbcd60f58127abcedf4ceb8b37d79d7067df193cca9f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **192.0 MB (192028463 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35a2e861481321381c05fb4e56821c020190ab22088fec9ed75d0fc2f2a03bd7`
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
# Wed, 16 Dec 2026 02:44:07 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 16 Dec 2026 02:44:07 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 16 Dec 2026 02:45:23 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 16 Dec 2026 02:45:23 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 16 Dec 2026 02:45:23 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:45:23 GMT
USER influxdb3
# Wed, 16 Dec 2026 02:45:23 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 16 Dec 2026 02:45:23 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 16 Dec 2026 02:45:23 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 16 Dec 2026 02:45:23 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 16 Dec 2026 02:45:23 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 16 Dec 2026 02:45:23 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 16 Dec 2026 02:45:23 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 16 Dec 2026 02:45:23 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 16 Dec 2026 02:45:23 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a4f5691c028ddc4e317955753655d79c79194e047f62c78945382ac5de02e15`  
		Last Modified: Wed, 16 Dec 2026 02:45:05 GMT  
		Size: 6.6 MB (6633976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b83100eb766438ab320d1dd645a69d6c3ddb564db8bff46e7a07c98dcd80f6a`  
		Last Modified: Wed, 16 Dec 2026 02:45:05 GMT  
		Size: 3.6 KB (3647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50010d1ccacd0d0359aad70c62098a3f1b375e62585b1091130723edf353621a`  
		Last Modified: Wed, 16 Dec 2026 02:46:16 GMT  
		Size: 156.4 MB (156422456 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4bd5c69a0a7c69b43d996b1fbb9e0e3b7083acb7f55e41786a914c8e6ca04bd`  
		Last Modified: Wed, 16 Dec 2026 02:46:12 GMT  
		Size: 518.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f0d1960f2238c6eb4eda40e1184426c0d357ccb3784e631000007c7897d3ec3`  
		Last Modified: Wed, 16 Dec 2026 02:46:12 GMT  
		Size: 150.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:9593c6cd7e13a3fb12fb26e3a11eb07ed27539b4eea9ccee95acc26f54428a83
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2348403 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ecadff889c430ff912c51a9df912d5cd0f0eb3851cb88017b178d7ba9f5ee21c`

```dockerfile
```

-	Layers:
	-	`sha256:b378425adac53c1310c179e74865e8563403a430f1ad6b0725e321e13b68d244`  
		Last Modified: Wed, 16 Dec 2026 02:46:12 GMT  
		Size: 2.3 MB (2330433 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d2af1f9dfde926c08e82117f68e037878662012516f1d2ea95ad0699d8718c44`  
		Last Modified: Wed, 16 Dec 2026 02:46:12 GMT  
		Size: 18.0 KB (17970 bytes)  
		MIME: application/vnd.in-toto+json
