## `couchbase:enterprise-8.0.5`

```console
$ docker pull couchbase@sha256:6ee462e0940817c3dfcb42a0d0145165651036517f307b4d5c01a400bddca890
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `couchbase:enterprise-8.0.5` - linux; amd64

```console
$ docker pull couchbase@sha256:ab38836d6f2b25413255c3794e634f1b64cf1d87bd8ded6e27ef0260d852b3c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **989.0 MB (988982493 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b950f1168770bbcb5f6b041681a25addcbbcc00992caff435484b5ec443f196d`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["couchbase-server"]`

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
# Sat, 26 Dec 2026 23:06:00 GMT
LABEL maintainer=docker@couchbase.com
# Sat, 26 Dec 2026 23:06:00 GMT
ARG UPDATE_COMMAND=apt-get update -y -q
# Sat, 26 Dec 2026 23:06:00 GMT
ARG CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
# Sat, 26 Dec 2026 23:06:00 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
RUN set -x     && ${UPDATE_COMMAND}     && apt-get install -y -q wget tzdata tzdata-legacy       lsof lshw sysstat net-tools numactl bzip2     && ${CLEANUP_COMMAND} # buildkit
# Sat, 26 Dec 2026 23:06:41 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
RUN set -x     && apt-get update     && apt-get install -y gcc git make     && cd /usr/src     && git clone https://github.com/couchbasedeps/runit     && cd runit     && git checkout edb631449d89d5b452a5992c6ffaa1e384fea697     && ./package/compile     && cp ./command/* /sbin/     && apt-get purge -y --autoremove gcc git make     && apt-get clean     && rm -rf /var/lib/apt/lists/* /usr/src/runit # buildkit
# Sat, 26 Dec 2026 23:06:41 GMT
ARG CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.5
# Sat, 26 Dec 2026 23:06:41 GMT
ARG CB_PACKAGE=couchbase-server-enterprise_8.0.5-linux_@@ARCH@@.deb
# Sat, 26 Dec 2026 23:06:41 GMT
ARG CB_SKIP_CHECKSUM=false
# Sat, 26 Dec 2026 23:06:41 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/couchbase/bin:/opt/couchbase/bin/tools:/opt/couchbase/bin/install
# Sat, 26 Dec 2026 23:06:42 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.5 CB_PACKAGE=couchbase-server-enterprise_8.0.5-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && if getent group 1000 >/dev/null; then           existing_group=$(getent group 1000 | cut -d: -f1);           groupmod --new-name couchbase "${existing_group}";        else           groupadd -g 1000 couchbase;        fi     && if getent passwd 1000 >/dev/null; then           existing_user=$(getent passwd 1000 | cut -d: -f1);           usermod --login couchbase -d /home/couchbase -m -g couchbase -s /bin/sh "${existing_user}";        else           useradd couchbase -u 1000 -g couchbase -M -s /bin/sh;        fi # buildkit
# Sat, 26 Dec 2026 23:07:21 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.5 CB_PACKAGE=couchbase-server-enterprise_8.0.5-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && ${UPDATE_COMMAND}     && export INSTALL_DONT_START_SERVER=1     && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch}" in          'arm64')            CB_SHA256=8e1b76432822cb5988fce160c51456b596b5f753c6e40851ca1b555019630707            ;;          'amd64')            CB_SHA256=057cfe20e93b1754e00a91c544e1506888ad1406a759f37aa6d88766d1d1b2d5            ;;        esac     && CB_PACKAGE=$(echo ${CB_PACKAGE} | sed -e "s/@@ARCH@@/${dpkgArch}/")     && wget -N --no-verbose $CB_RELEASE_URL/$CB_PACKAGE     && { ${CB_SKIP_CHECKSUM} || echo "$CB_SHA256  $CB_PACKAGE" | sha256sum -c - ; }     && apt-get install -y ./$CB_PACKAGE     && rm -f ./$CB_PACKAGE     && ${CLEANUP_COMMAND}     && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 26 Dec 2026 23:07:22 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.5 CB_PACKAGE=couchbase-server-enterprise_8.0.5-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN sed -i -e '1 s/$/\/docker/' /opt/couchbase/VARIANT.txt # buildkit
# Sat, 26 Dec 2026 23:07:22 GMT
COPY scripts/run /etc/service/couchbase-server/run # buildkit
# Sat, 26 Dec 2026 23:07:22 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.5 CB_PACKAGE=couchbase-server-enterprise_8.0.5-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && mkdir -p /etc/service/couchbase-server/supervise     && chown couchbase:couchbase /etc/service/couchbase-server/supervise # buildkit
# Sat, 26 Dec 2026 23:07:22 GMT
COPY scripts/dummy.sh /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 23:07:22 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.5 CB_PACKAGE=couchbase-server-enterprise_8.0.5-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && ln -s dummy.sh /usr/local/bin/iptables-save     && ln -s dummy.sh /usr/local/bin/lvdisplay     && ln -s dummy.sh /usr/local/bin/vgdisplay     && ln -s dummy.sh /usr/local/bin/pvdisplay # buildkit
# Sat, 26 Dec 2026 23:07:22 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.5 CB_PACKAGE=couchbase-server-enterprise_8.0.5-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -ex     &&  if [ ! -e /opt/couchbase/bin/curl.real ]; then             ${UPDATE_COMMAND};             apt-get install -y chrpath;             chrpath -r '$ORIGIN/../lib' /opt/couchbase/bin/curl;             apt-get remove -y chrpath;             apt-get autoremove -y;             ${CLEANUP_COMMAND};         fi # buildkit
# Sat, 26 Dec 2026 23:07:22 GMT
COPY scripts/entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:07:22 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:07:22 GMT
CMD ["couchbase-server"]
# Sat, 26 Dec 2026 23:07:22 GMT
EXPOSE map[11207/tcp:{} 11210/tcp:{} 11280/tcp:{} 18091/tcp:{} 18092/tcp:{} 18093/tcp:{} 18094/tcp:{} 18095/tcp:{} 18096/tcp:{} 18097/tcp:{} 8091/tcp:{} 8092/tcp:{} 8093/tcp:{} 8094/tcp:{} 8095/tcp:{} 8096/tcp:{} 8097/tcp:{} 9123/tcp:{}]
# Sat, 26 Dec 2026 23:07:22 GMT
VOLUME [/opt/couchbase/var]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f068ffd6207b99dbf241361e07fb845829f9a1203f9aaa8e93693fbd880babd`  
		Last Modified: Sat, 26 Dec 2026 23:08:36 GMT  
		Size: 44.0 MB (44013970 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f1c9aa550f1be9c46b967f665a06d6649b8890aaf4ceb01f430091cec6fe890`  
		Last Modified: Sat, 26 Dec 2026 23:08:34 GMT  
		Size: 9.8 MB (9842579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67588e69a48e52ac807ffcb06b214ef21d1392c97bde7cbbc402d9680f10ce72`  
		Last Modified: Sat, 26 Dec 2026 23:08:34 GMT  
		Size: 3.7 KB (3724 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a16735858b294b3c9ce97c4cf3dcd55614bfb19b9a0ae493624a44ded489f982`  
		Last Modified: Sat, 26 Dec 2026 23:08:53 GMT  
		Size: 905.3 MB (905323568 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:249f4503c853a84461f5e7a44d82415188920d1229c45de77e92a11706b28d4f`  
		Last Modified: Sat, 26 Dec 2026 23:08:35 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e755bb57a5cade0e0cbfe03a41575d71aa6fd303737579dce8f5b6e9b471cee`  
		Last Modified: Sat, 26 Dec 2026 23:08:36 GMT  
		Size: 817.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad61b73c44e1cb904015b3be0365d4d7009a4dd4198e95c4d2628dfb8eaac76d`  
		Last Modified: Sat, 26 Dec 2026 23:08:36 GMT  
		Size: 167.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac075cc9b7923475fb9ffd1fb65db86df8d358665a24aad8cdef3aa2b5cae3c6`  
		Last Modified: Sat, 26 Dec 2026 23:08:37 GMT  
		Size: 231.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad36ee34f2c927e23db0bec2a50b6b5f3f63bc1cda9ea9b767d683923b8b7d92`  
		Last Modified: Sat, 26 Dec 2026 23:08:37 GMT  
		Size: 217.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0ba379154937dcc6a3fc2208f01ba2cceaa5e76a2b59e0d44f1a3f63342cb8a`  
		Last Modified: Sat, 26 Dec 2026 23:08:38 GMT  
		Size: 1.2 KB (1177 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `couchbase:enterprise-8.0.5` - unknown; unknown

```console
$ docker pull couchbase@sha256:50dbc6aacc370fbd49f1a994168d090427e73fdf143a1c8b028cbab55d43339b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **38.3 KB (38289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f6f3fceb997ecf0b26a0ab548e8d9b9cd0ba319fc07b4ddc219ca2c370075af`

```dockerfile
```

-	Layers:
	-	`sha256:b4df15bae06526be5a826f1812447c6886dd5020d3dcc997f4241eea7085ab2d`  
		Last Modified: Sat, 26 Dec 2026 23:08:34 GMT  
		Size: 38.3 KB (38289 bytes)  
		MIME: application/vnd.in-toto+json

### `couchbase:enterprise-8.0.5` - linux; arm64 variant v8

```console
$ docker pull couchbase@sha256:029350cf25ae2e0ba85c0bf1a2b2c2e9b6a4c0918eba48c0bf4370cfd6fa5a8e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **939.9 MB (939850997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fede99a8219b360a593b5d261e9ce8cdc79d5c8ebc2a5689ab6ce24b2693999a`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["couchbase-server"]`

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
# Sat, 26 Dec 2026 23:08:10 GMT
LABEL maintainer=docker@couchbase.com
# Sat, 26 Dec 2026 23:08:10 GMT
ARG UPDATE_COMMAND=apt-get update -y -q
# Sat, 26 Dec 2026 23:08:10 GMT
ARG CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
# Sat, 26 Dec 2026 23:08:10 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
RUN set -x     && ${UPDATE_COMMAND}     && apt-get install -y -q wget tzdata tzdata-legacy       lsof lshw sysstat net-tools numactl bzip2     && ${CLEANUP_COMMAND} # buildkit
# Sat, 26 Dec 2026 23:09:35 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
RUN set -x     && apt-get update     && apt-get install -y gcc git make     && cd /usr/src     && git clone https://github.com/couchbasedeps/runit     && cd runit     && git checkout edb631449d89d5b452a5992c6ffaa1e384fea697     && ./package/compile     && cp ./command/* /sbin/     && apt-get purge -y --autoremove gcc git make     && apt-get clean     && rm -rf /var/lib/apt/lists/* /usr/src/runit # buildkit
# Sat, 26 Dec 2026 23:09:35 GMT
ARG CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.5
# Sat, 26 Dec 2026 23:09:35 GMT
ARG CB_PACKAGE=couchbase-server-enterprise_8.0.5-linux_@@ARCH@@.deb
# Sat, 26 Dec 2026 23:09:35 GMT
ARG CB_SKIP_CHECKSUM=false
# Sat, 26 Dec 2026 23:09:35 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/couchbase/bin:/opt/couchbase/bin/tools:/opt/couchbase/bin/install
# Sat, 26 Dec 2026 23:09:35 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.5 CB_PACKAGE=couchbase-server-enterprise_8.0.5-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && if getent group 1000 >/dev/null; then           existing_group=$(getent group 1000 | cut -d: -f1);           groupmod --new-name couchbase "${existing_group}";        else           groupadd -g 1000 couchbase;        fi     && if getent passwd 1000 >/dev/null; then           existing_user=$(getent passwd 1000 | cut -d: -f1);           usermod --login couchbase -d /home/couchbase -m -g couchbase -s /bin/sh "${existing_user}";        else           useradd couchbase -u 1000 -g couchbase -M -s /bin/sh;        fi # buildkit
# Sat, 26 Dec 2026 23:10:14 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.5 CB_PACKAGE=couchbase-server-enterprise_8.0.5-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && ${UPDATE_COMMAND}     && export INSTALL_DONT_START_SERVER=1     && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch}" in          'arm64')            CB_SHA256=8e1b76432822cb5988fce160c51456b596b5f753c6e40851ca1b555019630707            ;;          'amd64')            CB_SHA256=057cfe20e93b1754e00a91c544e1506888ad1406a759f37aa6d88766d1d1b2d5            ;;        esac     && CB_PACKAGE=$(echo ${CB_PACKAGE} | sed -e "s/@@ARCH@@/${dpkgArch}/")     && wget -N --no-verbose $CB_RELEASE_URL/$CB_PACKAGE     && { ${CB_SKIP_CHECKSUM} || echo "$CB_SHA256  $CB_PACKAGE" | sha256sum -c - ; }     && apt-get install -y ./$CB_PACKAGE     && rm -f ./$CB_PACKAGE     && ${CLEANUP_COMMAND}     && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 26 Dec 2026 23:10:14 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.5 CB_PACKAGE=couchbase-server-enterprise_8.0.5-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN sed -i -e '1 s/$/\/docker/' /opt/couchbase/VARIANT.txt # buildkit
# Sat, 26 Dec 2026 23:10:14 GMT
COPY scripts/run /etc/service/couchbase-server/run # buildkit
# Sat, 26 Dec 2026 23:10:14 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.5 CB_PACKAGE=couchbase-server-enterprise_8.0.5-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && mkdir -p /etc/service/couchbase-server/supervise     && chown couchbase:couchbase /etc/service/couchbase-server/supervise # buildkit
# Sat, 26 Dec 2026 23:10:14 GMT
COPY scripts/dummy.sh /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 23:10:14 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.5 CB_PACKAGE=couchbase-server-enterprise_8.0.5-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && ln -s dummy.sh /usr/local/bin/iptables-save     && ln -s dummy.sh /usr/local/bin/lvdisplay     && ln -s dummy.sh /usr/local/bin/vgdisplay     && ln -s dummy.sh /usr/local/bin/pvdisplay # buildkit
# Sat, 26 Dec 2026 23:10:14 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.5 CB_PACKAGE=couchbase-server-enterprise_8.0.5-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -ex     &&  if [ ! -e /opt/couchbase/bin/curl.real ]; then             ${UPDATE_COMMAND};             apt-get install -y chrpath;             chrpath -r '$ORIGIN/../lib' /opt/couchbase/bin/curl;             apt-get remove -y chrpath;             apt-get autoremove -y;             ${CLEANUP_COMMAND};         fi # buildkit
# Sat, 26 Dec 2026 23:10:14 GMT
COPY scripts/entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:10:14 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:10:14 GMT
CMD ["couchbase-server"]
# Sat, 26 Dec 2026 23:10:14 GMT
EXPOSE map[11207/tcp:{} 11210/tcp:{} 11280/tcp:{} 18091/tcp:{} 18092/tcp:{} 18093/tcp:{} 18094/tcp:{} 18095/tcp:{} 18096/tcp:{} 18097/tcp:{} 8091/tcp:{} 8092/tcp:{} 8093/tcp:{} 8094/tcp:{} 8095/tcp:{} 8096/tcp:{} 8097/tcp:{} 9123/tcp:{}]
# Sat, 26 Dec 2026 23:10:14 GMT
VOLUME [/opt/couchbase/var]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f70331f2a6acae922f570fff5c98ea53ef9457c6238239d3fd8ff03512a5b61`  
		Last Modified: Sat, 26 Dec 2026 23:11:16 GMT  
		Size: 43.8 MB (43846598 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7aaed465e597da4d7a1e5e8e4341f9a5db1c07d5aba101c83cfe67607df23457`  
		Last Modified: Sat, 26 Dec 2026 23:11:15 GMT  
		Size: 9.5 MB (9463593 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00f15252a251365e852809e794ae2b05bcee73c75ffb84f1a42b08207f62313d`  
		Last Modified: Sat, 26 Dec 2026 23:11:14 GMT  
		Size: 3.7 KB (3723 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2be8ae07cc51398ba505b2e4e35e092799291bee05a70f9fa32efe0e38a0408`  
		Last Modified: Sat, 26 Dec 2026 23:11:28 GMT  
		Size: 857.6 MB (857566538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75b84f1a51e832f6bc741d03ef37f53067aebc40668fb498a0d60ce60c2379bb`  
		Last Modified: Sat, 26 Dec 2026 23:11:15 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13a192ab24d2acd4735deedad7104a52db365f20ab30e41382517413c3a064c7`  
		Last Modified: Sat, 26 Dec 2026 23:11:16 GMT  
		Size: 818.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44b029b89345552ed1d0e6ac537d494192849e76bcf15f499c6667d4248c328a`  
		Last Modified: Sat, 26 Dec 2026 23:11:17 GMT  
		Size: 166.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86326c7ed4495f6a656bef55aeb4a89aa4e6f05b8a087aefb4b6b839dbec1d34`  
		Last Modified: Sat, 26 Dec 2026 23:11:17 GMT  
		Size: 231.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9e39cb4d7c32ad530ae6950d7a16fc192d7f44c587e80f9362b55541899c47d`  
		Last Modified: Sat, 26 Dec 2026 23:11:18 GMT  
		Size: 220.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d38d3992e514beae5ed42371ffb279dfe8b2ce9e8d87e1fb653842baba8d11eb`  
		Last Modified: Sat, 26 Dec 2026 23:11:18 GMT  
		Size: 1.2 KB (1178 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `couchbase:enterprise-8.0.5` - unknown; unknown

```console
$ docker pull couchbase@sha256:93752a6621bd3360884ce78940c521375efdd1aac3abb72fd9994a5d81df8d82
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **38.5 KB (38498 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6dfbcfa5a8fd0a91436f876fae51b386242b35ec879fd955b20d3b94d9239fe2`

```dockerfile
```

-	Layers:
	-	`sha256:7822f7aedcc01eb6fe8ffc867df4fa9bc07188cc19e6219f002cbc2729ac586e`  
		Last Modified: Sat, 26 Dec 2026 23:11:14 GMT  
		Size: 38.5 KB (38498 bytes)  
		MIME: application/vnd.in-toto+json
