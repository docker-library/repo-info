## `couchbase:enterprise-8.0.4`

```console
$ docker pull couchbase@sha256:458c39dd06de30e4053b9812423fdb7398f4c937effc130fd4cb03320e917bd2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `couchbase:enterprise-8.0.4` - linux; amd64

```console
$ docker pull couchbase@sha256:12e0dfb1783b3eb73b323e511f32ed91a0e35dd04876d114f0bdddc375f26e94
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **989.3 MB (989270193 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9136a3a2f930ab68ca1e00b2a0e6dae92326f5e916d59906317e34f16d7ec5f6`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["couchbase-server"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 21:26:34 GMT
LABEL maintainer=docker@couchbase.com
# Tue, 08 Dec 2026 21:26:34 GMT
ARG UPDATE_COMMAND=apt-get update -y -q
# Tue, 08 Dec 2026 21:26:34 GMT
ARG CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
# Tue, 08 Dec 2026 21:26:34 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
RUN set -x     && ${UPDATE_COMMAND}     && apt-get install -y -q wget tzdata tzdata-legacy       lsof lshw sysstat net-tools numactl bzip2     && ${CLEANUP_COMMAND} # buildkit
# Tue, 08 Dec 2026 21:28:06 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
RUN set -x     && apt-get update     && apt-get install -y gcc git make     && cd /usr/src     && git clone https://github.com/couchbasedeps/runit     && cd runit     && git checkout edb631449d89d5b452a5992c6ffaa1e384fea697     && ./package/compile     && cp ./command/* /sbin/     && apt-get purge -y --autoremove gcc git make     && apt-get clean     && rm -rf /var/lib/apt/lists/* /usr/src/runit # buildkit
# Tue, 08 Dec 2026 21:28:06 GMT
ARG CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.4
# Tue, 08 Dec 2026 21:28:06 GMT
ARG CB_PACKAGE=couchbase-server-enterprise_8.0.4-linux_@@ARCH@@.deb
# Tue, 08 Dec 2026 21:28:06 GMT
ARG CB_SKIP_CHECKSUM=false
# Tue, 08 Dec 2026 21:28:06 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/couchbase/bin:/opt/couchbase/bin/tools:/opt/couchbase/bin/install
# Tue, 08 Dec 2026 21:28:06 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.4 CB_PACKAGE=couchbase-server-enterprise_8.0.4-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && if getent group 1000 >/dev/null; then           existing_group=$(getent group 1000 | cut -d: -f1);           groupmod --new-name couchbase "${existing_group}";        else           groupadd -g 1000 couchbase;        fi     && if getent passwd 1000 >/dev/null; then           existing_user=$(getent passwd 1000 | cut -d: -f1);           usermod --login couchbase -d /home/couchbase -m -g couchbase -s /bin/sh "${existing_user}";        else           useradd couchbase -u 1000 -g couchbase -M -s /bin/sh;        fi # buildkit
# Tue, 08 Dec 2026 21:28:34 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.4 CB_PACKAGE=couchbase-server-enterprise_8.0.4-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && ${UPDATE_COMMAND}     && export INSTALL_DONT_START_SERVER=1     && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch}" in          'arm64')            CB_SHA256=5d8df231b4902ddf2a6579c732e04ae38a1eec08031b037ccfaa949043ce3e75            ;;          'amd64')            CB_SHA256=3f0ecf9751004d83a053c9d3ba8fd01ccdb8ccba0128aeb29ac92a361ff54dde            ;;        esac     && CB_PACKAGE=$(echo ${CB_PACKAGE} | sed -e "s/@@ARCH@@/${dpkgArch}/")     && wget -N --no-verbose $CB_RELEASE_URL/$CB_PACKAGE     && { ${CB_SKIP_CHECKSUM} || echo "$CB_SHA256  $CB_PACKAGE" | sha256sum -c - ; }     && apt-get install -y ./$CB_PACKAGE     && rm -f ./$CB_PACKAGE     && ${CLEANUP_COMMAND}     && rm -rf /tmp/* /var/tmp/* # buildkit
# Tue, 08 Dec 2026 21:28:34 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.4 CB_PACKAGE=couchbase-server-enterprise_8.0.4-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN sed -i -e '1 s/$/\/docker/' /opt/couchbase/VARIANT.txt # buildkit
# Tue, 08 Dec 2026 21:28:34 GMT
COPY scripts/run /etc/service/couchbase-server/run # buildkit
# Tue, 08 Dec 2026 21:28:35 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.4 CB_PACKAGE=couchbase-server-enterprise_8.0.4-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && mkdir -p /etc/service/couchbase-server/supervise     && chown -R couchbase:couchbase                 /etc/service                 /etc/service/couchbase-server/supervise # buildkit
# Tue, 08 Dec 2026 21:28:35 GMT
COPY scripts/dummy.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 21:28:35 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.4 CB_PACKAGE=couchbase-server-enterprise_8.0.4-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && ln -s dummy.sh /usr/local/bin/iptables-save     && ln -s dummy.sh /usr/local/bin/lvdisplay     && ln -s dummy.sh /usr/local/bin/vgdisplay     && ln -s dummy.sh /usr/local/bin/pvdisplay # buildkit
# Tue, 08 Dec 2026 21:28:35 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.4 CB_PACKAGE=couchbase-server-enterprise_8.0.4-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -ex     &&  if [ ! -e /opt/couchbase/bin/curl.real ]; then             ${UPDATE_COMMAND};             apt-get install -y chrpath;             chrpath -r '$ORIGIN/../lib' /opt/couchbase/bin/curl;             apt-get remove -y chrpath;             apt-get autoremove -y;             ${CLEANUP_COMMAND};         fi # buildkit
# Tue, 08 Dec 2026 21:28:35 GMT
COPY scripts/entrypoint.sh / # buildkit
# Tue, 08 Dec 2026 21:28:35 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:28:35 GMT
CMD ["couchbase-server"]
# Tue, 08 Dec 2026 21:28:35 GMT
EXPOSE map[11207/tcp:{} 11210/tcp:{} 11280/tcp:{} 18091/tcp:{} 18092/tcp:{} 18093/tcp:{} 18094/tcp:{} 18095/tcp:{} 18096/tcp:{} 18097/tcp:{} 8091/tcp:{} 8092/tcp:{} 8093/tcp:{} 8094/tcp:{} 8095/tcp:{} 8096/tcp:{} 8097/tcp:{} 9123/tcp:{}]
# Tue, 08 Dec 2026 21:28:35 GMT
VOLUME [/opt/couchbase/var]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98773b44fbddba3d9a9fc97d9e7a6ff6a4b4fa7cc40f46b1f1b92df3184020d3`  
		Last Modified: Tue, 08 Dec 2026 21:29:48 GMT  
		Size: 47.9 MB (47910148 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28775179a44c3cd02e003f6adbe4523aac63d2cc41e4d99284c1a2299033b387`  
		Last Modified: Tue, 08 Dec 2026 21:29:47 GMT  
		Size: 7.4 MB (7411050 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b134a53a7c3087e8fad1a03a6e4308ea2ef7659ac1178d9818555e2df91adba9`  
		Last Modified: Tue, 08 Dec 2026 21:29:46 GMT  
		Size: 3.7 KB (3726 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd8ee53e7475fbbcca9ea5d5761770de2c75dd51ab8c0f500eb97b1e352b9079`  
		Last Modified: Tue, 08 Dec 2026 21:30:02 GMT  
		Size: 904.1 MB (904148183 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:350c5b849188ab3ccab7bd0a1490e080c86f25de39ed10b5465f95ec87877ac8`  
		Last Modified: Tue, 08 Dec 2026 21:29:48 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e809a6c1288f44a89e8c75038f16ebfc86894ffd45333b30b449fa02f598f521`  
		Last Modified: Tue, 08 Dec 2026 21:29:48 GMT  
		Size: 819.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd563670c445cb6edfacb2e77e0cf2251b6edd4072635b851b5375adff27be65`  
		Last Modified: Tue, 08 Dec 2026 21:29:49 GMT  
		Size: 848.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a27b2d8cbc93562fbc3adc4a607dd8f6c4f3a25879f6d40eb342a6e4aa9c550`  
		Last Modified: Tue, 08 Dec 2026 21:29:49 GMT  
		Size: 232.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:edc117c2e27e791963d05ecbde9a553bda66a4d3f6f414fff1f53bee1af555d5`  
		Last Modified: Tue, 08 Dec 2026 21:29:50 GMT  
		Size: 217.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e41f73e59f0bea742fe15c8fce788c4bf82b543cbeff68dc45a93d2ff7d2f4c`  
		Last Modified: Tue, 08 Dec 2026 21:29:50 GMT  
		Size: 931.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `couchbase:enterprise-8.0.4` - unknown; unknown

```console
$ docker pull couchbase@sha256:a32edb9498073c35992e64e5e5f4d563a56ee49a6fdf8e70c285cd532af99421
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **38.2 KB (38182 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7908a914bb99b156d4c84e49a4b898d2f46b3c278a24c10cf2e08dc49eacee74`

```dockerfile
```

-	Layers:
	-	`sha256:767083bf112b72baee691f2d5e9ea08044b23fdcc4a448981ae2a0d97ad1ed57`  
		Last Modified: Tue, 08 Dec 2026 21:29:46 GMT  
		Size: 38.2 KB (38182 bytes)  
		MIME: application/vnd.in-toto+json

### `couchbase:enterprise-8.0.4` - linux; arm64 variant v8

```console
$ docker pull couchbase@sha256:0edd8583edf27fbc1d940d3f1f3e5bbc7f93f2f1c549e86d86134f70b3af419d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **930.0 MB (930022058 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8189d253883cca3d71a8c5cd6e1f69b1fa4c3a71cb57106ae6090c3e93c84a11`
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
# Wed, 16 Dec 2026 02:27:38 GMT
LABEL maintainer=docker@couchbase.com
# Wed, 16 Dec 2026 02:27:38 GMT
ARG UPDATE_COMMAND=apt-get update -y -q
# Wed, 16 Dec 2026 02:27:38 GMT
ARG CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
# Wed, 16 Dec 2026 02:27:38 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
RUN set -x     && ${UPDATE_COMMAND}     && apt-get install -y -q wget tzdata tzdata-legacy       lsof lshw sysstat net-tools numactl bzip2     && ${CLEANUP_COMMAND} # buildkit
# Wed, 16 Dec 2026 02:29:00 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
RUN set -x     && apt-get update     && apt-get install -y gcc git make     && cd /usr/src     && git clone https://github.com/couchbasedeps/runit     && cd runit     && git checkout edb631449d89d5b452a5992c6ffaa1e384fea697     && ./package/compile     && cp ./command/* /sbin/     && apt-get purge -y --autoremove gcc git make     && apt-get clean     && rm -rf /var/lib/apt/lists/* /usr/src/runit # buildkit
# Wed, 16 Dec 2026 02:29:00 GMT
ARG CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.4
# Wed, 16 Dec 2026 02:29:00 GMT
ARG CB_PACKAGE=couchbase-server-enterprise_8.0.4-linux_@@ARCH@@.deb
# Wed, 16 Dec 2026 02:29:00 GMT
ARG CB_SKIP_CHECKSUM=false
# Wed, 16 Dec 2026 02:29:00 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/couchbase/bin:/opt/couchbase/bin/tools:/opt/couchbase/bin/install
# Wed, 16 Dec 2026 02:29:01 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.4 CB_PACKAGE=couchbase-server-enterprise_8.0.4-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && if getent group 1000 >/dev/null; then           existing_group=$(getent group 1000 | cut -d: -f1);           groupmod --new-name couchbase "${existing_group}";        else           groupadd -g 1000 couchbase;        fi     && if getent passwd 1000 >/dev/null; then           existing_user=$(getent passwd 1000 | cut -d: -f1);           usermod --login couchbase -d /home/couchbase -m -g couchbase -s /bin/sh "${existing_user}";        else           useradd couchbase -u 1000 -g couchbase -M -s /bin/sh;        fi # buildkit
# Wed, 16 Dec 2026 02:30:30 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.4 CB_PACKAGE=couchbase-server-enterprise_8.0.4-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && ${UPDATE_COMMAND}     && export INSTALL_DONT_START_SERVER=1     && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch}" in          'arm64')            CB_SHA256=5d8df231b4902ddf2a6579c732e04ae38a1eec08031b037ccfaa949043ce3e75            ;;          'amd64')            CB_SHA256=3f0ecf9751004d83a053c9d3ba8fd01ccdb8ccba0128aeb29ac92a361ff54dde            ;;        esac     && CB_PACKAGE=$(echo ${CB_PACKAGE} | sed -e "s/@@ARCH@@/${dpkgArch}/")     && wget -N --no-verbose $CB_RELEASE_URL/$CB_PACKAGE     && { ${CB_SKIP_CHECKSUM} || echo "$CB_SHA256  $CB_PACKAGE" | sha256sum -c - ; }     && apt-get install -y ./$CB_PACKAGE     && rm -f ./$CB_PACKAGE     && ${CLEANUP_COMMAND}     && rm -rf /tmp/* /var/tmp/* # buildkit
# Wed, 16 Dec 2026 02:30:31 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.4 CB_PACKAGE=couchbase-server-enterprise_8.0.4-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN sed -i -e '1 s/$/\/docker/' /opt/couchbase/VARIANT.txt # buildkit
# Wed, 16 Dec 2026 02:30:31 GMT
COPY scripts/run /etc/service/couchbase-server/run # buildkit
# Wed, 16 Dec 2026 02:30:31 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.4 CB_PACKAGE=couchbase-server-enterprise_8.0.4-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && mkdir -p /etc/service/couchbase-server/supervise     && chown -R couchbase:couchbase                 /etc/service                 /etc/service/couchbase-server/supervise # buildkit
# Wed, 16 Dec 2026 02:30:31 GMT
COPY scripts/dummy.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:30:31 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.4 CB_PACKAGE=couchbase-server-enterprise_8.0.4-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && ln -s dummy.sh /usr/local/bin/iptables-save     && ln -s dummy.sh /usr/local/bin/lvdisplay     && ln -s dummy.sh /usr/local/bin/vgdisplay     && ln -s dummy.sh /usr/local/bin/pvdisplay # buildkit
# Wed, 16 Dec 2026 02:30:31 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/8.0.4 CB_PACKAGE=couchbase-server-enterprise_8.0.4-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -ex     &&  if [ ! -e /opt/couchbase/bin/curl.real ]; then             ${UPDATE_COMMAND};             apt-get install -y chrpath;             chrpath -r '$ORIGIN/../lib' /opt/couchbase/bin/curl;             apt-get remove -y chrpath;             apt-get autoremove -y;             ${CLEANUP_COMMAND};         fi # buildkit
# Wed, 16 Dec 2026 02:30:31 GMT
COPY scripts/entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:30:31 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:30:31 GMT
CMD ["couchbase-server"]
# Wed, 16 Dec 2026 02:30:31 GMT
EXPOSE map[11207/tcp:{} 11210/tcp:{} 11280/tcp:{} 18091/tcp:{} 18092/tcp:{} 18093/tcp:{} 18094/tcp:{} 18095/tcp:{} 18096/tcp:{} 18097/tcp:{} 8091/tcp:{} 8092/tcp:{} 8093/tcp:{} 8094/tcp:{} 8095/tcp:{} 8096/tcp:{} 8097/tcp:{} 9123/tcp:{}]
# Wed, 16 Dec 2026 02:30:31 GMT
VOLUME [/opt/couchbase/var]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1498b10d480e0d4a87521758f3dfb8c12eb0999d9f1ae79f312d6e6b8552915c`  
		Last Modified: Wed, 16 Dec 2026 02:31:34 GMT  
		Size: 43.8 MB (43823288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:600513732d4d1f56cdd467ddc9ea2d9ac74ba8b8dfb1fe93f0b678968621be5f`  
		Last Modified: Wed, 16 Dec 2026 02:31:32 GMT  
		Size: 766.1 KB (766068 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9022f042427d312fa27dd13c84a77a7a8a3a0b561e3ea2dc26cbf22a8cbbcb9e`  
		Last Modified: Wed, 16 Dec 2026 02:31:32 GMT  
		Size: 3.7 KB (3721 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4b3287b3b5300f55f7deb228fc2c56ce948f494aab7856e0e3c0546f8293761`  
		Last Modified: Wed, 16 Dec 2026 02:31:47 GMT  
		Size: 856.5 MB (856458004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7492446e4808a0e72d4918d279787837d93d57c5d4ef447d8b631176ebccdae0`  
		Last Modified: Wed, 16 Dec 2026 02:31:33 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61f3feeaf79ac121156f4cbc630167a164c10bbd59ceb1b8b2549e6eebb878d8`  
		Last Modified: Wed, 16 Dec 2026 02:31:33 GMT  
		Size: 818.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:090c9b2fe963b9dc1f48501444120031f09cdc2d66a244669d8ee82b5df2f94d`  
		Last Modified: Wed, 16 Dec 2026 02:31:34 GMT  
		Size: 848.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:755b3283583c7f88e921c814a24c5b1f5f40860dd11463a8218fe82187c21074`  
		Last Modified: Wed, 16 Dec 2026 02:31:34 GMT  
		Size: 231.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4527ea8ee4d1a01023d27999f617add8e8d9eb33dfd12a086816f5517c61ae8`  
		Last Modified: Wed, 16 Dec 2026 02:31:35 GMT  
		Size: 215.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:095127bc3827d3a94a150e9104e62b9beb54e0e13d344bfe447613f37c8ec182`  
		Last Modified: Wed, 16 Dec 2026 02:31:36 GMT  
		Size: 931.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `couchbase:enterprise-8.0.4` - unknown; unknown

```console
$ docker pull couchbase@sha256:cc216eb0204ef10f64c37947cbdd5bf0c490930860e4d33ae2ac0ad75c5a432d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **38.4 KB (38381 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dfd202ad076c8ce855def1f709a4218645e34dfb09ff8e650426d96ae3042b71`

```dockerfile
```

-	Layers:
	-	`sha256:51ead3997abcdb67493fdf70935c1cc4513b3f6a14966142e521b0f2d55cf136`  
		Last Modified: Wed, 16 Dec 2026 02:31:31 GMT  
		Size: 38.4 KB (38381 bytes)  
		MIME: application/vnd.in-toto+json
