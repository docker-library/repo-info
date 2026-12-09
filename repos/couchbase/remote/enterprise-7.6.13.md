## `couchbase:enterprise-7.6.13`

```console
$ docker pull couchbase@sha256:08e0a91794d3006d382e3f6711251fd94eeace6b4c2517192f3c7a38473371ca
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `couchbase:enterprise-7.6.13` - linux; amd64

```console
$ docker pull couchbase@sha256:4626197fe5ac2b9d4a90e88e2376e8a8534ac6ad2940e5d6d94d35ec4ffca3e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **874.9 MB (874881648 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:044f8f62d434fdafe54821554e79e7d2624286cae86acd908a244a63ac34dbbb`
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
# Tue, 08 Dec 2026 21:28:16 GMT
LABEL maintainer=docker@couchbase.com
# Tue, 08 Dec 2026 21:28:16 GMT
ARG UPDATE_COMMAND=apt-get update -y -q
# Tue, 08 Dec 2026 21:28:16 GMT
ARG CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
# Tue, 08 Dec 2026 21:28:16 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
RUN set -x     && ${UPDATE_COMMAND}     && apt-get install -y -q wget tzdata tzdata-legacy       lsof lshw sysstat net-tools numactl bzip2     && ${CLEANUP_COMMAND} # buildkit
# Tue, 08 Dec 2026 21:28:42 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
RUN set -x     && apt-get update     && apt-get install -y gcc git make     && cd /usr/src     && git clone https://github.com/couchbasedeps/runit     && cd runit     && git checkout edb631449d89d5b452a5992c6ffaa1e384fea697     && ./package/compile     && cp ./command/* /sbin/     && apt-get purge -y --autoremove gcc git make     && apt-get clean     && rm -rf /var/lib/apt/lists/* /usr/src/runit # buildkit
# Tue, 08 Dec 2026 21:28:42 GMT
ARG CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.13
# Tue, 08 Dec 2026 21:28:42 GMT
ARG CB_PACKAGE=couchbase-server-enterprise_7.6.13-linux_@@ARCH@@.deb
# Tue, 08 Dec 2026 21:28:42 GMT
ARG CB_SKIP_CHECKSUM=false
# Tue, 08 Dec 2026 21:28:42 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/couchbase/bin:/opt/couchbase/bin/tools:/opt/couchbase/bin/install
# Tue, 08 Dec 2026 21:28:42 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.13 CB_PACKAGE=couchbase-server-enterprise_7.6.13-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && if getent group 1000 >/dev/null; then           existing_group=$(getent group 1000 | cut -d: -f1);           groupmod --new-name couchbase "${existing_group}";        else           groupadd -g 1000 couchbase;        fi     && if getent passwd 1000 >/dev/null; then           existing_user=$(getent passwd 1000 | cut -d: -f1);           usermod --login couchbase -d /home/couchbase -m -g couchbase -s /bin/sh "${existing_user}";        else           useradd couchbase -u 1000 -g couchbase -M -s /bin/sh;        fi # buildkit
# Tue, 08 Dec 2026 21:29:08 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.13 CB_PACKAGE=couchbase-server-enterprise_7.6.13-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && ${UPDATE_COMMAND}     && export INSTALL_DONT_START_SERVER=1     && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch}" in          'arm64')            CB_SHA256=f06567f572f21626a34b68a22d82076b4b2cd80fcdb0e2d8fb350e0342df563f            ;;          'amd64')            CB_SHA256=65757cfd3e262956ebbaee9cb9eea7db3a7dde4aa84f64a08495ffad8123a6b1            ;;        esac     && CB_PACKAGE=$(echo ${CB_PACKAGE} | sed -e "s/@@ARCH@@/${dpkgArch}/")     && wget -N --no-verbose $CB_RELEASE_URL/$CB_PACKAGE     && { ${CB_SKIP_CHECKSUM} || echo "$CB_SHA256  $CB_PACKAGE" | sha256sum -c - ; }     && apt-get install -y ./$CB_PACKAGE     && rm -f ./$CB_PACKAGE     && ${CLEANUP_COMMAND}     && rm -rf /tmp/* /var/tmp/* # buildkit
# Tue, 08 Dec 2026 21:29:08 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.13 CB_PACKAGE=couchbase-server-enterprise_7.6.13-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN sed -i -e '1 s/$/\/docker/' /opt/couchbase/VARIANT.txt # buildkit
# Tue, 08 Dec 2026 21:29:08 GMT
COPY scripts/run /etc/service/couchbase-server/run # buildkit
# Tue, 08 Dec 2026 21:29:08 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.13 CB_PACKAGE=couchbase-server-enterprise_7.6.13-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && mkdir -p /etc/service/couchbase-server/supervise     && chown -R couchbase:couchbase                 /etc/service                 /etc/service/couchbase-server/supervise # buildkit
# Tue, 08 Dec 2026 21:29:08 GMT
COPY scripts/dummy.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 21:29:08 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.13 CB_PACKAGE=couchbase-server-enterprise_7.6.13-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && ln -s dummy.sh /usr/local/bin/iptables-save     && ln -s dummy.sh /usr/local/bin/lvdisplay     && ln -s dummy.sh /usr/local/bin/vgdisplay     && ln -s dummy.sh /usr/local/bin/pvdisplay # buildkit
# Tue, 08 Dec 2026 21:29:09 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.13 CB_PACKAGE=couchbase-server-enterprise_7.6.13-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -ex     &&  if [ ! -e /opt/couchbase/bin/curl.real ]; then             ${UPDATE_COMMAND};             apt-get install -y chrpath;             chrpath -r '$ORIGIN/../lib' /opt/couchbase/bin/curl;             apt-get remove -y chrpath;             apt-get autoremove -y;             ${CLEANUP_COMMAND};         fi # buildkit
# Tue, 08 Dec 2026 21:29:09 GMT
COPY scripts/entrypoint.sh / # buildkit
# Tue, 08 Dec 2026 21:29:09 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:29:09 GMT
CMD ["couchbase-server"]
# Tue, 08 Dec 2026 21:29:09 GMT
EXPOSE map[11207/tcp:{} 11210/tcp:{} 11280/tcp:{} 18091/tcp:{} 18092/tcp:{} 18093/tcp:{} 18094/tcp:{} 18095/tcp:{} 18096/tcp:{} 18097/tcp:{} 8091/tcp:{} 8092/tcp:{} 8093/tcp:{} 8094/tcp:{} 8095/tcp:{} 8096/tcp:{} 8097/tcp:{} 9123/tcp:{}]
# Tue, 08 Dec 2026 21:29:09 GMT
VOLUME [/opt/couchbase/var]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31d2cd5fe57eeb80e2af3f6809ea287fe9a16dbd38a0590a042c884e24d4ed8a`  
		Last Modified: Tue, 08 Dec 2026 21:30:11 GMT  
		Size: 47.9 MB (47909759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e299356bd386ca86235f95ee8eef5a69496264fb8e2765eabec84f7fbfca939c`  
		Last Modified: Tue, 08 Dec 2026 21:30:10 GMT  
		Size: 7.4 MB (7411035 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85310f06feb4971249d6d2eb8140086ff08322bdb490b207fb4770db48696c94`  
		Last Modified: Tue, 08 Dec 2026 21:30:09 GMT  
		Size: 3.7 KB (3725 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fa7383543315ce0cc56172cd729ec10c1cf314bba4ab9e89a81fd551640a224`  
		Last Modified: Tue, 08 Dec 2026 21:30:32 GMT  
		Size: 789.8 MB (789760047 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aadb80651a4880dbebabe8e8448dc12a56023fb59e0af071dfca4d388975c224`  
		Last Modified: Tue, 08 Dec 2026 21:30:10 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd97125779c0742a2f327e9e9bef3404c78f16b8a084c82c56203bf527145d91`  
		Last Modified: Tue, 08 Dec 2026 21:30:11 GMT  
		Size: 817.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdd969d800044264bf4a196c33a4b86bf1597ecb10075d9130293f2e6618d8d1`  
		Last Modified: Tue, 08 Dec 2026 21:30:12 GMT  
		Size: 848.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b21cbfdcbf1cfbcf1b96e2ee6741cf76198177ba12d36676a25c971e6dc3f790`  
		Last Modified: Tue, 08 Dec 2026 21:30:13 GMT  
		Size: 231.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3683ab0ce24ba10ce43464f3a865f1f2346833996d31ba47da4611bbc48e5502`  
		Last Modified: Tue, 08 Dec 2026 21:30:13 GMT  
		Size: 217.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5a3656dd33f449e8a9ca3cb1174279a98767916ee79ec1206fd1d0c40252b46`  
		Last Modified: Tue, 08 Dec 2026 21:30:13 GMT  
		Size: 931.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `couchbase:enterprise-7.6.13` - unknown; unknown

```console
$ docker pull couchbase@sha256:d373c89a51a2ed620e034ddee589827c15ccda9cd6061855c086bc5f4e0d7520
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.6 KB (37589 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cca7bde115ad3e13a518a54ba663a7017767bbe68bb8ec79570d91baeace9333`

```dockerfile
```

-	Layers:
	-	`sha256:978e60de984ea1d956aede8bd9c8186b7ef68e868e5a398d8917eb49b02467dc`  
		Last Modified: Tue, 08 Dec 2026 21:30:09 GMT  
		Size: 37.6 KB (37589 bytes)  
		MIME: application/vnd.in-toto+json

### `couchbase:enterprise-7.6.13` - linux; arm64 variant v8

```console
$ docker pull couchbase@sha256:1943c776afb78c9a4f97af810580806be87d33436fb8995fdecc553df4b18f11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **831.1 MB (831087015 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7451e4ebe3a67a24b316e62e2d4a9e791c8397748c401007b1ce0c80d0da2147`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["couchbase-server"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 21:28:03 GMT
LABEL maintainer=docker@couchbase.com
# Tue, 08 Dec 2026 21:28:03 GMT
ARG UPDATE_COMMAND=apt-get update -y -q
# Tue, 08 Dec 2026 21:28:03 GMT
ARG CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
# Tue, 08 Dec 2026 21:28:03 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
RUN set -x     && ${UPDATE_COMMAND}     && apt-get install -y -q wget tzdata tzdata-legacy       lsof lshw sysstat net-tools numactl bzip2     && ${CLEANUP_COMMAND} # buildkit
# Tue, 08 Dec 2026 21:28:29 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
RUN set -x     && apt-get update     && apt-get install -y gcc git make     && cd /usr/src     && git clone https://github.com/couchbasedeps/runit     && cd runit     && git checkout edb631449d89d5b452a5992c6ffaa1e384fea697     && ./package/compile     && cp ./command/* /sbin/     && apt-get purge -y --autoremove gcc git make     && apt-get clean     && rm -rf /var/lib/apt/lists/* /usr/src/runit # buildkit
# Tue, 08 Dec 2026 21:28:29 GMT
ARG CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.13
# Tue, 08 Dec 2026 21:28:29 GMT
ARG CB_PACKAGE=couchbase-server-enterprise_7.6.13-linux_@@ARCH@@.deb
# Tue, 08 Dec 2026 21:28:29 GMT
ARG CB_SKIP_CHECKSUM=false
# Tue, 08 Dec 2026 21:28:29 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/couchbase/bin:/opt/couchbase/bin/tools:/opt/couchbase/bin/install
# Tue, 08 Dec 2026 21:28:29 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.13 CB_PACKAGE=couchbase-server-enterprise_7.6.13-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && if getent group 1000 >/dev/null; then           existing_group=$(getent group 1000 | cut -d: -f1);           groupmod --new-name couchbase "${existing_group}";        else           groupadd -g 1000 couchbase;        fi     && if getent passwd 1000 >/dev/null; then           existing_user=$(getent passwd 1000 | cut -d: -f1);           usermod --login couchbase -d /home/couchbase -m -g couchbase -s /bin/sh "${existing_user}";        else           useradd couchbase -u 1000 -g couchbase -M -s /bin/sh;        fi # buildkit
# Tue, 08 Dec 2026 21:29:06 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.13 CB_PACKAGE=couchbase-server-enterprise_7.6.13-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && ${UPDATE_COMMAND}     && export INSTALL_DONT_START_SERVER=1     && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch}" in          'arm64')            CB_SHA256=f06567f572f21626a34b68a22d82076b4b2cd80fcdb0e2d8fb350e0342df563f            ;;          'amd64')            CB_SHA256=65757cfd3e262956ebbaee9cb9eea7db3a7dde4aa84f64a08495ffad8123a6b1            ;;        esac     && CB_PACKAGE=$(echo ${CB_PACKAGE} | sed -e "s/@@ARCH@@/${dpkgArch}/")     && wget -N --no-verbose $CB_RELEASE_URL/$CB_PACKAGE     && { ${CB_SKIP_CHECKSUM} || echo "$CB_SHA256  $CB_PACKAGE" | sha256sum -c - ; }     && apt-get install -y ./$CB_PACKAGE     && rm -f ./$CB_PACKAGE     && ${CLEANUP_COMMAND}     && rm -rf /tmp/* /var/tmp/* # buildkit
# Tue, 08 Dec 2026 21:29:06 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.13 CB_PACKAGE=couchbase-server-enterprise_7.6.13-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN sed -i -e '1 s/$/\/docker/' /opt/couchbase/VARIANT.txt # buildkit
# Tue, 08 Dec 2026 21:29:06 GMT
COPY scripts/run /etc/service/couchbase-server/run # buildkit
# Tue, 08 Dec 2026 21:29:06 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.13 CB_PACKAGE=couchbase-server-enterprise_7.6.13-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && mkdir -p /etc/service/couchbase-server/supervise     && chown -R couchbase:couchbase                 /etc/service                 /etc/service/couchbase-server/supervise # buildkit
# Tue, 08 Dec 2026 21:29:06 GMT
COPY scripts/dummy.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 21:29:06 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.13 CB_PACKAGE=couchbase-server-enterprise_7.6.13-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -x     && ln -s dummy.sh /usr/local/bin/iptables-save     && ln -s dummy.sh /usr/local/bin/lvdisplay     && ln -s dummy.sh /usr/local/bin/vgdisplay     && ln -s dummy.sh /usr/local/bin/pvdisplay # buildkit
# Tue, 08 Dec 2026 21:29:06 GMT
# ARGS: UPDATE_COMMAND=apt-get update -y -q CLEANUP_COMMAND=rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* CB_RELEASE_URL=https://packages.couchbase.com/releases/7.6.13 CB_PACKAGE=couchbase-server-enterprise_7.6.13-linux_@@ARCH@@.deb CB_SKIP_CHECKSUM=false
RUN set -ex     &&  if [ ! -e /opt/couchbase/bin/curl.real ]; then             ${UPDATE_COMMAND};             apt-get install -y chrpath;             chrpath -r '$ORIGIN/../lib' /opt/couchbase/bin/curl;             apt-get remove -y chrpath;             apt-get autoremove -y;             ${CLEANUP_COMMAND};         fi # buildkit
# Tue, 08 Dec 2026 21:29:06 GMT
COPY scripts/entrypoint.sh / # buildkit
# Tue, 08 Dec 2026 21:29:06 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:29:06 GMT
CMD ["couchbase-server"]
# Tue, 08 Dec 2026 21:29:06 GMT
EXPOSE map[11207/tcp:{} 11210/tcp:{} 11280/tcp:{} 18091/tcp:{} 18092/tcp:{} 18093/tcp:{} 18094/tcp:{} 18095/tcp:{} 18096/tcp:{} 18097/tcp:{} 8091/tcp:{} 8092/tcp:{} 8093/tcp:{} 8094/tcp:{} 8095/tcp:{} 8096/tcp:{} 8097/tcp:{} 9123/tcp:{}]
# Tue, 08 Dec 2026 21:29:06 GMT
VOLUME [/opt/couchbase/var]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b284e658527cead75f3644ad5d57cd4a2d26cdfa5028d54ed18a724da0ef6436`  
		Last Modified: Tue, 08 Dec 2026 21:30:09 GMT  
		Size: 47.7 MB (47657448 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5257bc2cf3492ae99120c558a10471bcf9e255e60bd3d80fd538bb1feb5b2a43`  
		Last Modified: Tue, 08 Dec 2026 21:30:07 GMT  
		Size: 7.1 MB (7062000 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3af70ffbeb3674f209bfee5d85282bad369b37852d07f79403f05e406b54f90`  
		Last Modified: Tue, 08 Dec 2026 21:30:07 GMT  
		Size: 3.7 KB (3724 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f621cf72cce307f32004780a169bad59002ea4fcf465c3ddb74a18336560ea1`  
		Last Modified: Tue, 08 Dec 2026 21:30:21 GMT  
		Size: 747.4 MB (747396203 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f0d07f09db7560b8c529e1433e94acb39514b0d556640c887c10a488fe152bc`  
		Last Modified: Tue, 08 Dec 2026 21:30:08 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d79c4fec9be4fca8a06f6dc952b77b1a733c0ab11473f453986096e7190dd2b6`  
		Last Modified: Tue, 08 Dec 2026 21:30:09 GMT  
		Size: 818.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31c93f016454021b3b6fbebddb06c09c1b0260b5b432fe6a96d0774dd141531d`  
		Last Modified: Tue, 08 Dec 2026 21:30:09 GMT  
		Size: 847.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8613440a95469211233114513f3e131932ebcb61309d1a6f91f91556811adf7`  
		Last Modified: Tue, 08 Dec 2026 21:30:10 GMT  
		Size: 231.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19b448d4a724ecfadf765cd3ad9a05e6c9f761806eee7f669b89311524525bc2`  
		Last Modified: Tue, 08 Dec 2026 21:30:11 GMT  
		Size: 217.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b82faa15c0152ace04941480c80fba31cca3fcd90b3fc6726201533d4055401`  
		Last Modified: Tue, 08 Dec 2026 21:30:11 GMT  
		Size: 931.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `couchbase:enterprise-7.6.13` - unknown; unknown

```console
$ docker pull couchbase@sha256:c2d5258cb22692ca2cc608a5586012d3939fdbe8d0a7e6fec448b6f77e018b4a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.8 KB (37774 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3f12c3400fad2a0bc054f1bb4ca51094acf7c7fcc61030c7974dc75c7b8a045`

```dockerfile
```

-	Layers:
	-	`sha256:c835d6ca894ff65001dc1c69ad45b64dedf18fb79069fc14cd73b2d6d8c36522`  
		Last Modified: Tue, 08 Dec 2026 21:30:07 GMT  
		Size: 37.8 KB (37774 bytes)  
		MIME: application/vnd.in-toto+json
