## `influxdb:3-enterprise`

```console
$ docker pull influxdb@sha256:d221beef9ae181628c53fad858e7d619fc9fafd06d085f311b8c0e890d9f76b5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3-enterprise` - linux; amd64

```console
$ docker pull influxdb@sha256:84eab979bbea75fd024ed9d8f78795b2aa8016ef351eaec1f1e5e3a3172d06f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **205.4 MB (205374121 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6221bf5b63a9f724a9563698e4cdb566f1de3475bb1097106d989289a0eb7077`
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
# Thu, 17 Dec 2026 23:59:56 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Thu, 17 Dec 2026 23:59:56 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB_VERSION=3.12.4
# Fri, 18 Dec 2026 00:01:23 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:01:23 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:01:23 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:01:23 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:01:23 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:01:23 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:01:23 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0299eb122e5a944987ba8c3400f9d072728a52e7f14e28e2ad54de8923b276b`  
		Last Modified: Fri, 18 Dec 2026 00:01:04 GMT  
		Size: 6.6 MB (6621770 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b64bf72d3f4c35f5269d788367f838baccda93d691bee146155365728a5e081e`  
		Last Modified: Fri, 18 Dec 2026 00:01:03 GMT  
		Size: 3.7 KB (3651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d33519ea1463f94e778efe3212f55369d45f5a188995d53205aa52024eefdd4f`  
		Last Modified: Fri, 18 Dec 2026 00:02:16 GMT  
		Size: 169.0 MB (168952208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4779e8d6e867463d806bfd0b95f401db585addf7b43e434077d624d875303a2a`  
		Last Modified: Fri, 18 Dec 2026 00:02:13 GMT  
		Size: 518.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:658bfe03e0fb0f1ad182679947aa34d09bd6a74f01b8276b94e9fab5c147f1e4`  
		Last Modified: Fri, 18 Dec 2026 00:02:13 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:9bee8bcce9fbb9fed21d113ecc4cdcf0494b32d84ea6d38f4510a011d92cdd12
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2347161 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1984ac2e25384140d051730f6bef80748c1450fac6e136cfdf34db630b70f528`

```dockerfile
```

-	Layers:
	-	`sha256:69c1e5fce7eb433b8f38b88e4b6a371fa6217616fc10476763efae8dca4a94d1`  
		Last Modified: Fri, 18 Dec 2026 00:02:13 GMT  
		Size: 2.3 MB (2329341 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2f164afbe4a99166ec8ff16258d1a9f9ad4c139950fb06f381046e2dff6ae0ed`  
		Last Modified: Fri, 18 Dec 2026 00:02:13 GMT  
		Size: 17.8 KB (17820 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3-enterprise` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:f593de10025f08854279f548bde3fd4d1fa452f6760c46f57591947ebb0c7c45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **192.5 MB (192532300 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69a27a660bd269965e4aae7a00e76baa14c6125fb30ffd581082723147dd65bb`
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
# Fri, 18 Dec 2026 00:00:45 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Fri, 18 Dec 2026 00:00:45 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB_VERSION=3.12.4
# Fri, 18 Dec 2026 00:00:54 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:00:54 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:00:54 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:00:54 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:00:54 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:00:54 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:00:54 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:acf1a8e35b5d60d248ef99230efa2ddfaaa13f4923223518739a6b70a63d03b6`  
		Last Modified: Fri, 18 Dec 2026 00:01:42 GMT  
		Size: 6.6 MB (6633946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61b4f56b75bc7d6fe495292aee75a1204bcd1ef09bea66ca261958bb8d5f30ba`  
		Last Modified: Fri, 18 Dec 2026 00:01:42 GMT  
		Size: 3.6 KB (3646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:504492859fcf459374cc86fda521d0f9a2bbbf9b77220295b4b6b822368d7edc`  
		Last Modified: Fri, 18 Dec 2026 00:01:45 GMT  
		Size: 156.9 MB (156926322 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6ac1970c71de589418862d4d935e7197ff478aa3d340df9c8d9e80f5ea76556`  
		Last Modified: Fri, 18 Dec 2026 00:01:42 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e761422946b5b31bef1e79aa1bc4f9a45319d1866eadf828865e0e4973fb009`  
		Last Modified: Fri, 18 Dec 2026 00:01:43 GMT  
		Size: 151.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:89daf578315a294179683ffc36c903bb529b5504faaabf9c8eda021570300997
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2348393 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6d34b51b3e300707556347db091d0211abef6ce6392b04944375dd299093ad6`

```dockerfile
```

-	Layers:
	-	`sha256:ea6fe5f97e5a7aba9c2628885c37d34223ad9d70b4299df587e2cdd6e0875451`  
		Last Modified: Fri, 18 Dec 2026 00:01:42 GMT  
		Size: 2.3 MB (2330423 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a4f19c9bd96c89ab16644ebd7db1e0dc4a855f6643b95c6175352abcc04d04d5`  
		Last Modified: Fri, 18 Dec 2026 00:01:42 GMT  
		Size: 18.0 KB (17970 bytes)  
		MIME: application/vnd.in-toto+json
