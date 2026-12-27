## `couchbase:enterprise-7.6.14`

```console
$ docker pull couchbase@sha256:73b045e1cffc6048d9a07f39e7459d383ca1870cc9dc027d8d19af5872367913
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `couchbase:enterprise-7.6.14` - linux; amd64

```console
$ docker pull couchbase@sha256:b31d6c25ca63d04085da9eed479e7f4ff1a556fbf1f414b785f0036be12520f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **874.5 MB (874450293 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8433efe3e9cad52a8c9ca4f018b67ee28d9d237650cd3ec3fad4139a40a18d61`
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
# Sat, 26 Dec 2026 23:05:59 GMT
LABEL maintainer=docker@couchbase.com
# Sat, 26 Dec 2026 23:05:59 GMT
ARG UPDATE_COMMAND=apt-get update -y -q
# Sat, 26 Dec 2026 23:05:59 GMT
ARG CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
# Sat, 26 Dec 2026 23:05:59 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
RUN set -x     && ${UPDATE_COMMAND}     && apt-get install -y -q wget tzdata tzdata-legacy       lsof lshw sysstat net-tools numactl bzip2     && ${CLEANUP_COMMAND} # buildkit
# Sat, 26 Dec 2026 23:06:38 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
RUN set -x     && apt-get update     && apt-get install -y gcc git make     && cd /usr/src     && git clone https://github.com/couchbasedeps/runit     && cd runit     && git checkout edb631449d89d5b452a5992c6ffaa1e384fea697     && ./package/compile     && cp ./command/* /sbin/     && apt-get purge -y --autoremove gcc git make     && apt-get clean     && rm -rf /var/lib/apt/lists/* /usr/src/runit # buildkit
# Sat, 26 Dec 2026 23:06:38 GMT
ARG CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.14
# Sat, 26 Dec 2026 23:06:38 GMT
ARG CB_PACKAGE=couchbase-server-enterprise_7.6.14-linux_@@ARCH@@.deb
# Sat, 26 Dec 2026 23:06:38 GMT
ARG CB_SKIP_CHECKSUM=false
# Sat, 26 Dec 2026 23:06:38 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/couchbase/bin:/opt/couchbase/bin/tools:/opt/couchbase/bin/install
# Sat, 26 Dec 2026 23:06:38 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.14 CB_PACKAGE=couchbase-server-enterprise_7.6.14-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && if getent group 1000 >/dev/null; then           existing_group=$(getent group 1000 | cut -d: -f1);           groupmod --new-name couchbase "${existing_group}";        else           groupadd -g 1000 couchbase;        fi     && if getent passwd 1000 >/dev/null; then           existing_user=$(getent passwd 1000 | cut -d: -f1);           usermod --login couchbase -d /home/couchbase -m -g couchbase -s /bin/sh "${existing_user}";        else           useradd couchbase -u 1000 -g couchbase -M -s /bin/sh;        fi # buildkit
# Sat, 26 Dec 2026 23:07:02 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.14 CB_PACKAGE=couchbase-server-enterprise_7.6.14-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && ${UPDATE_COMMAND}     && export INSTALL_DONT_START_SERVER=1     && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch}" in          'arm64')            CB_SHA256=c203aaf5c8f82e1553204d5e6cb3ad07c668517f21f7f8124984b24e9ba27e9d            ;;          'amd64')            CB_SHA256=573e41ebf25d1d88b58b20c24313c41781d3f8e7b46638f41ee468c0b5422629            ;;        esac     && CB_PACKAGE=$(echo ${CB_PACKAGE} | sed -e "s/@@ARCH@@/${dpkgArch}/")     && wget -N --no-verbose $CB_RELEASE_URL/$CB_PACKAGE     && { ${CB_SKIP_CHECKSUM} || echo "$CB_SHA256  $CB_PACKAGE" | sha256sum -c - ; }     && apt-get install -y ./$CB_PACKAGE     && rm -f ./$CB_PACKAGE     && ${CLEANUP_COMMAND}     && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 26 Dec 2026 23:07:03 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.14 CB_PACKAGE=couchbase-server-enterprise_7.6.14-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN sed -i -e '1 s/$/\/docker/' /opt/couchbase/VARIANT.txt # buildkit
# Sat, 26 Dec 2026 23:07:03 GMT
COPY scripts/run /etc/service/couchbase-server/run # buildkit
# Sat, 26 Dec 2026 23:07:03 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.14 CB_PACKAGE=couchbase-server-enterprise_7.6.14-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && mkdir -p /etc/service/couchbase-server/supervise     && chown couchbase:couchbase /etc/service/couchbase-server/supervise # buildkit
# Sat, 26 Dec 2026 23:07:03 GMT
COPY scripts/dummy.sh /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 23:07:03 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.14 CB_PACKAGE=couchbase-server-enterprise_7.6.14-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && ln -s dummy.sh /usr/local/bin/iptables-save     && ln -s dummy.sh /usr/local/bin/lvdisplay     && ln -s dummy.sh /usr/local/bin/vgdisplay     && ln -s dummy.sh /usr/local/bin/pvdisplay # buildkit
# Sat, 26 Dec 2026 23:07:03 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.14 CB_PACKAGE=couchbase-server-enterprise_7.6.14-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -ex     &&  if [ ! -e /opt/couchbase/bin/curl.real ]; then             ${UPDATE_COMMAND};             apt-get install -y chrpath;             chrpath -r '$ORIGIN/../lib' /opt/couchbase/bin/curl;             apt-get remove -y chrpath;             apt-get autoremove -y;             ${CLEANUP_COMMAND};         fi # buildkit
# Sat, 26 Dec 2026 23:07:03 GMT
COPY scripts/entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:07:03 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:07:03 GMT
CMD ["couchbase-server"]
# Sat, 26 Dec 2026 23:07:03 GMT
EXPOSE map[11207/tcp:{} 11210/tcp:{} 11280/tcp:{} 18091/tcp:{} 18092/tcp:{} 18093/tcp:{} 18094/tcp:{} 18095/tcp:{} 18096/tcp:{} 18097/tcp:{} 8091/tcp:{} 8092/tcp:{} 8093/tcp:{} 8094/tcp:{} 8095/tcp:{} 8096/tcp:{} 8097/tcp:{} 9123/tcp:{}]
# Sat, 26 Dec 2026 23:07:03 GMT
VOLUME [/opt/couchbase/var]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d79c98e9a38ba8e2e69227883622833f29cd9a0c57297fc8dbdd81b47c166a9d`  
		Last Modified: Sat, 26 Dec 2026 23:07:56 GMT  
		Size: 44.0 MB (44013869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93b1ad308cd8993e5d8dd3e63830f387480b2044995f1045eeb7c64ec1a94202`  
		Last Modified: Sat, 26 Dec 2026 23:07:55 GMT  
		Size: 9.8 MB (9842622 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:765488749d4c9edebe43c3c4c922517502c3489742e07f9cc4cb65d0d15aba98`  
		Last Modified: Sat, 26 Dec 2026 23:07:54 GMT  
		Size: 3.7 KB (3724 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56c9cd9698dd8b8d7442570b3feda7baa332f378d88978fef66cfe19cfeaa375`  
		Last Modified: Sat, 26 Dec 2026 23:08:08 GMT  
		Size: 790.8 MB (790791425 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51fd7c8ab992510ab083a7379b22d63c345f19d8caacd256858ca54cc06f7e4f`  
		Last Modified: Sat, 26 Dec 2026 23:07:55 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3657147c6cd9b186539524f03003a35cc14171e2e007ee6c82edcc4cfbcd878`  
		Last Modified: Sat, 26 Dec 2026 23:07:56 GMT  
		Size: 818.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5bfe4300bf333dd06b5e938304b8e74aaa49796e95b54db55fcad43d09bc861`  
		Last Modified: Sat, 26 Dec 2026 23:07:56 GMT  
		Size: 166.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:793fcba9209f66ca5efb407bf9cb525c7c279d4a7cd3140b6537eb0823ae6c4a`  
		Last Modified: Sat, 26 Dec 2026 23:07:57 GMT  
		Size: 231.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eea999dd66f1a209f0ecd04e2964dbeb4d2cfc3bdf819f17a76774b3bfb48354`  
		Last Modified: Sat, 26 Dec 2026 23:07:57 GMT  
		Size: 216.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7cc5361ae8edc77db74f07615b61c4124b852531901c0844a06e20785368c8b`  
		Last Modified: Sat, 26 Dec 2026 23:07:58 GMT  
		Size: 1.2 KB (1179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `couchbase:enterprise-7.6.14` - unknown; unknown

```console
$ docker pull couchbase@sha256:e0f403e1876a04cb9c23c88d589318d4350247cb7d89a47b929ffd3d5cb19cd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.7 KB (37696 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:92605b0ba95c579656b582e62e56dbc55b4b4b1cabc2a0c3193f7237fcee7c5e`

```dockerfile
```

-	Layers:
	-	`sha256:84bb1237e7805d9e6a3acd2e7a226a965335ac30da41ee78810f6cb5cc614c0a`  
		Last Modified: Sat, 26 Dec 2026 23:07:54 GMT  
		Size: 37.7 KB (37696 bytes)  
		MIME: application/vnd.in-toto+json

### `couchbase:enterprise-7.6.14` - linux; arm64 variant v8

```console
$ docker pull couchbase@sha256:0ff488dd2353486c26fa9f6f1fcfe76c40723422d19243e8d16197780c8a6c60
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **830.6 MB (830613215 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:287b2de50801d84c56228785dcb925dfeebbed5ae3569b6f6e9be8b4be30ed64`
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
# Sat, 26 Dec 2026 23:09:34 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
RUN set -x     && apt-get update     && apt-get install -y gcc git make     && cd /usr/src     && git clone https://github.com/couchbasedeps/runit     && cd runit     && git checkout edb631449d89d5b452a5992c6ffaa1e384fea697     && ./package/compile     && cp ./command/* /sbin/     && apt-get purge -y --autoremove gcc git make     && apt-get clean     && rm -rf /var/lib/apt/lists/* /usr/src/runit # buildkit
# Sat, 26 Dec 2026 23:09:34 GMT
ARG CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.14
# Sat, 26 Dec 2026 23:09:34 GMT
ARG CB_PACKAGE=couchbase-server-enterprise_7.6.14-linux_@@ARCH@@.deb
# Sat, 26 Dec 2026 23:09:34 GMT
ARG CB_SKIP_CHECKSUM=false
# Sat, 26 Dec 2026 23:09:34 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/couchbase/bin:/opt/couchbase/bin/tools:/opt/couchbase/bin/install
# Sat, 26 Dec 2026 23:09:34 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.14 CB_PACKAGE=couchbase-server-enterprise_7.6.14-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && if getent group 1000 >/dev/null; then           existing_group=$(getent group 1000 | cut -d: -f1);           groupmod --new-name couchbase "${existing_group}";        else           groupadd -g 1000 couchbase;        fi     && if getent passwd 1000 >/dev/null; then           existing_user=$(getent passwd 1000 | cut -d: -f1);           usermod --login couchbase -d /home/couchbase -m -g couchbase -s /bin/sh "${existing_user}";        else           useradd couchbase -u 1000 -g couchbase -M -s /bin/sh;        fi # buildkit
# Sat, 26 Dec 2026 23:09:59 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.14 CB_PACKAGE=couchbase-server-enterprise_7.6.14-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && ${UPDATE_COMMAND}     && export INSTALL_DONT_START_SERVER=1     && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch}" in          'arm64')            CB_SHA256=c203aaf5c8f82e1553204d5e6cb3ad07c668517f21f7f8124984b24e9ba27e9d            ;;          'amd64')            CB_SHA256=573e41ebf25d1d88b58b20c24313c41781d3f8e7b46638f41ee468c0b5422629            ;;        esac     && CB_PACKAGE=$(echo ${CB_PACKAGE} | sed -e "s/@@ARCH@@/${dpkgArch}/")     && wget -N --no-verbose $CB_RELEASE_URL/$CB_PACKAGE     && { ${CB_SKIP_CHECKSUM} || echo "$CB_SHA256  $CB_PACKAGE" | sha256sum -c - ; }     && apt-get install -y ./$CB_PACKAGE     && rm -f ./$CB_PACKAGE     && ${CLEANUP_COMMAND}     && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 26 Dec 2026 23:09:59 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.14 CB_PACKAGE=couchbase-server-enterprise_7.6.14-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN sed -i -e '1 s/$/\/docker/' /opt/couchbase/VARIANT.txt # buildkit
# Sat, 26 Dec 2026 23:09:59 GMT
COPY scripts/run /etc/service/couchbase-server/run # buildkit
# Sat, 26 Dec 2026 23:09:59 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.14 CB_PACKAGE=couchbase-server-enterprise_7.6.14-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && mkdir -p /etc/service/couchbase-server/supervise     && chown couchbase:couchbase /etc/service/couchbase-server/supervise # buildkit
# Sat, 26 Dec 2026 23:09:59 GMT
COPY scripts/dummy.sh /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 23:09:59 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.14 CB_PACKAGE=couchbase-server-enterprise_7.6.14-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && ln -s dummy.sh /usr/local/bin/iptables-save     && ln -s dummy.sh /usr/local/bin/lvdisplay     && ln -s dummy.sh /usr/local/bin/vgdisplay     && ln -s dummy.sh /usr/local/bin/pvdisplay # buildkit
# Sat, 26 Dec 2026 23:09:59 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.14 CB_PACKAGE=couchbase-server-enterprise_7.6.14-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -ex     &&  if [ ! -e /opt/couchbase/bin/curl.real ]; then             ${UPDATE_COMMAND};             apt-get install -y chrpath;             chrpath -r '$ORIGIN/../lib' /opt/couchbase/bin/curl;             apt-get remove -y chrpath;             apt-get autoremove -y;             ${CLEANUP_COMMAND};         fi # buildkit
# Sat, 26 Dec 2026 23:09:59 GMT
COPY scripts/entrypoint.sh / # buildkit
# Sat, 26 Dec 2026 23:09:59 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 26 Dec 2026 23:09:59 GMT
CMD ["couchbase-server"]
# Sat, 26 Dec 2026 23:09:59 GMT
EXPOSE map[11207/tcp:{} 11210/tcp:{} 11280/tcp:{} 18091/tcp:{} 18092/tcp:{} 18093/tcp:{} 18094/tcp:{} 18095/tcp:{} 18096/tcp:{} 18097/tcp:{} 8091/tcp:{} 8092/tcp:{} 8093/tcp:{} 8094/tcp:{} 8095/tcp:{} 8096/tcp:{} 8097/tcp:{} 9123/tcp:{}]
# Sat, 26 Dec 2026 23:09:59 GMT
VOLUME [/opt/couchbase/var]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c00a3f0946ea6668505441238171434a3817f0723b4e57bfd94c071d5e16981`  
		Last Modified: Sat, 26 Dec 2026 23:10:53 GMT  
		Size: 43.8 MB (43846583 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0843243a9b817748b30eadfe1bb0f4d14b326079d0962d32b9a97a767038efdb`  
		Last Modified: Sat, 26 Dec 2026 23:10:51 GMT  
		Size: 9.5 MB (9463528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2acef6e37e5dd32037207396df8d00ef5f3ae417f386dc234c6ab65fa3507454`  
		Last Modified: Sat, 26 Dec 2026 23:10:50 GMT  
		Size: 3.7 KB (3726 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ced809a55838671c5699eda59a5ef9fffd8870b766bf929501068c0768a378ab`  
		Last Modified: Sat, 26 Dec 2026 23:11:05 GMT  
		Size: 748.3 MB (748328835 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee427d439992d7e83c57b909593dd4ddf9965eb2a4f00bcf406c5b4ad0cee3ea`  
		Last Modified: Sat, 26 Dec 2026 23:10:52 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3cc2b97be3f27cd24e6f6143aa6ce2c538b1454b6cbd4a09ad1eeffd32330b7`  
		Last Modified: Sat, 26 Dec 2026 23:10:52 GMT  
		Size: 818.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9277469f3a48f561fbadae393e13c1faefdabde2562d464c1a1d37272c0288c`  
		Last Modified: Sat, 26 Dec 2026 23:10:53 GMT  
		Size: 165.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34937574a126363c86c8f5ffa302c3cce0d19865890a0195a0d1f30cf328b5a1`  
		Last Modified: Sat, 26 Dec 2026 23:10:54 GMT  
		Size: 231.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc660cff33f29c637acf4d7e5869ed0e7d62e7506385fb272e6d087af83862c6`  
		Last Modified: Sat, 26 Dec 2026 23:10:54 GMT  
		Size: 217.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34289c49662c1c6e233cdb559174d7389c893f7f811a7935976cb23cc2819883`  
		Last Modified: Sat, 26 Dec 2026 23:10:54 GMT  
		Size: 1.2 KB (1179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `couchbase:enterprise-7.6.14` - unknown; unknown

```console
$ docker pull couchbase@sha256:de6d5209d57d4d9d84eb9e25b1599d15c2b7b4171284993604a3a4c2e2168053
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.9 KB (37881 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7542fbf0e162f987a8294d88b6788faff89d8f3a8d7be509c3d8dbdb1ae074f3`

```dockerfile
```

-	Layers:
	-	`sha256:52ecc9b2e15a27a3ac14d712a53becc59b6ef93faf6d076c1b78e0053444393d`  
		Last Modified: Sat, 26 Dec 2026 23:10:50 GMT  
		Size: 37.9 KB (37881 bytes)  
		MIME: application/vnd.in-toto+json
