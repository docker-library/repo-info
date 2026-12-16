## `influxdb:3-core`

```console
$ docker pull influxdb@sha256:6fd07d89ea46a63709c16eb79cb7ec264292373c1437bb1432c6a880700a16de
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3-core` - linux; amd64

```console
$ docker pull influxdb@sha256:4afece8cc79113c9710b00c236ff6c4746cd6cea0de9849bfa9f113464c4eeff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **156.3 MB (156343975 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:94f925da4076cf08c95b64dc1392c84721a78bd0f8f8fa090689335140bc0987`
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
# Wed, 16 Dec 2026 02:43:59 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 16 Dec 2026 02:43:59 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 16 Dec 2026 02:44:06 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 16 Dec 2026 02:44:06 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 16 Dec 2026 02:44:06 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:44:06 GMT
USER influxdb3
# Wed, 16 Dec 2026 02:44:06 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 16 Dec 2026 02:44:06 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 16 Dec 2026 02:44:06 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 16 Dec 2026 02:44:06 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 16 Dec 2026 02:44:06 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 16 Dec 2026 02:44:06 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 16 Dec 2026 02:44:06 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 16 Dec 2026 02:44:06 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 16 Dec 2026 02:44:06 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cf791217b915cf1d5a96ad09b479ad60903e857aa0a9a45b62d042bf600b819`  
		Last Modified: Wed, 16 Dec 2026 02:44:51 GMT  
		Size: 6.6 MB (6621803 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d251daa706f5ded3ebf11f23f8525025bbf81a7bed9ae386eced0f954ecc6202`  
		Last Modified: Wed, 16 Dec 2026 02:44:50 GMT  
		Size: 3.6 KB (3647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4ad23061c470c3eb491c242e5f190ceced00ccb816cfa6d38ae0b66d5629cfd`  
		Last Modified: Wed, 16 Dec 2026 02:44:53 GMT  
		Size: 119.9 MB (119922032 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8c69a5f8a7abd92c89636ec77bec10f2942fa03edcca9c7f9676f79766967ba`  
		Last Modified: Wed, 16 Dec 2026 02:44:51 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bbd394e30ffe6519e9195b70eb05f26ccca339b96e665f75db64e9afbc99086d`  
		Last Modified: Wed, 16 Dec 2026 02:44:52 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:c6d39aa92fa1756ccc5685f1f7e12add77b0c63405d01d2ddfa0425c1e845751
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2346944 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6acdd99fb4903832b5d031b5382b70b746b0963085c382592d618f1264bfe7b2`

```dockerfile
```

-	Layers:
	-	`sha256:e39796107eae25236a6b6ef593fa1186ad6d8dc1affd8e7d51c5f68ed657357f`  
		Last Modified: Wed, 16 Dec 2026 02:44:51 GMT  
		Size: 2.3 MB (2329303 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bb98aef32f836f2c20976e54d3dbb7f2b405b47f919fb2a8e11d77d397df6cfa`  
		Last Modified: Wed, 16 Dec 2026 02:44:50 GMT  
		Size: 17.6 KB (17641 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3-core` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:c71a9c14bcfb6a6a08164126a4bf458903083a3b7dbe082a480fdb230f043662
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **145.9 MB (145949415 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb7dfc3b0ace764b78774a0ab594bf33fbb2626b6ae1bc0be25f5f7f6d7e33c6`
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
# Wed, 16 Dec 2026 02:43:59 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 16 Dec 2026 02:43:59 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 16 Dec 2026 02:45:06 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 16 Dec 2026 02:45:06 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 16 Dec 2026 02:45:06 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:45:06 GMT
USER influxdb3
# Wed, 16 Dec 2026 02:45:06 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 16 Dec 2026 02:45:06 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 16 Dec 2026 02:45:06 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 16 Dec 2026 02:45:06 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 16 Dec 2026 02:45:06 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 16 Dec 2026 02:45:06 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 16 Dec 2026 02:45:06 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 16 Dec 2026 02:45:06 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 16 Dec 2026 02:45:06 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2d286738286288435f25dc25e5f7948db2b9d90673cc42a0ea98bed0cab9b5f`  
		Last Modified: Wed, 16 Dec 2026 02:44:51 GMT  
		Size: 6.6 MB (6633910 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7709c3b5bd0a0312b2b90879e38953de5067f9eb02125f8f99063db1c3fca240`  
		Last Modified: Wed, 16 Dec 2026 02:44:50 GMT  
		Size: 3.6 KB (3646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:453440a0a63ca41971eaab5902bca90816b2a30372e5a425599476e6671b1005`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 110.3 MB (110343475 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5995bb7ef3921e33d79b8e0f0a92d47c3d15f52f1b15f82b898d4e6ebe7f05e6`  
		Last Modified: Wed, 16 Dec 2026 02:46:06 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dee7e032c4fbf5a8950f53144d43e8e86351278c855e12534352764f402f061`  
		Last Modified: Wed, 16 Dec 2026 02:46:06 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:6024996ad1aa58ce093f0626012771bd50a2d10f683e76f8beab701cc44bfe44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2348175 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fca52b1cfec9212c76c2bf8d3dc77c689ff96e75e1358b3934d6969cae77306b`

```dockerfile
```

-	Layers:
	-	`sha256:16d208b32a5f6198ce985a729089da8a89d0ab4e4679440397a8d4211b167e9a`  
		Last Modified: Wed, 16 Dec 2026 02:46:06 GMT  
		Size: 2.3 MB (2330385 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a9d27dc44fcf1a09eb9b48e37c489092b2e22c27bdadcdf9ee1cdd6be8ee4a5d`  
		Last Modified: Wed, 16 Dec 2026 02:46:06 GMT  
		Size: 17.8 KB (17790 bytes)  
		MIME: application/vnd.in-toto+json
