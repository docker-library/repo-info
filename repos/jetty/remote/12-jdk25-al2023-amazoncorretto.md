## `jetty:12-jdk25-al2023-amazoncorretto`

```console
$ docker pull jetty@sha256:188e561b21b700c6ac9604acc3018566dc561e87303ae84ff80a8c30e76deffe
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `jetty:12-jdk25-al2023-amazoncorretto` - linux; amd64

```console
$ docker pull jetty@sha256:fba5192fa420e9970fd72005b6cb4ef01c0562da84cf19acd517b715e115f333
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.8 MB (322849984 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c2382b2ab75f53edac1afc951a804cf0859448c1eaf16c94373e7087dba178b`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:45 GMT
ARG version=25.0.5.1.2-1
# Sat, 12 Dec 2026 00:10:45 GMT
ARG resource_version=25.0.5.1.2
# Sat, 12 Dec 2026 00:10:45 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:10:45 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:45 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:45 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Sat, 12 Dec 2026 00:19:40 GMT
ENV JETTY_VERSION=12.1.16
# Sat, 12 Dec 2026 00:19:40 GMT
ENV JETTY_HOME=/usr/local/jetty
# Sat, 12 Dec 2026 00:19:40 GMT
ENV JETTY_BASE=/var/lib/jetty
# Sat, 12 Dec 2026 00:19:40 GMT
ENV TMPDIR=/tmp/jetty
# Sat, 12 Dec 2026 00:19:40 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:19:40 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Sat, 12 Dec 2026 00:19:40 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Sat, 12 Dec 2026 00:19:40 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Sat, 12 Dec 2026 00:19:40 GMT
WORKDIR /var/lib/jetty
# Sat, 12 Dec 2026 00:19:40 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Sat, 12 Dec 2026 00:19:40 GMT
USER jetty
# Sat, 12 Dec 2026 00:19:40 GMT
EXPOSE map[8080/tcp:{}]
# Sat, 12 Dec 2026 00:19:40 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Sat, 12 Dec 2026 00:19:40 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d2e2190527a800f224ce40c35b24493ebd1835596a4ad0782b2a532e975d47c`  
		Last Modified: Sat, 12 Dec 2026 00:11:10 GMT  
		Size: 189.6 MB (189647542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba4dab5e374ef3b1977e766324c16b28a25ac31755527306157417f9f96167a7`  
		Last Modified: Sat, 12 Dec 2026 00:20:01 GMT  
		Size: 78.6 MB (78576675 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c94a680b91deeb681c9358596b4c1d0711ecf957c4099d8bbd3df8619b888fbc`  
		Last Modified: Sat, 12 Dec 2026 00:19:59 GMT  
		Size: 1.8 KB (1844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk25-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:532ee2897ae47cef57b780e977b34e826d1ee749533f6184b311bd07f4c25261
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 MB (8728848 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db1be6ba19e4347c36876d593d2ce75bdd688ad60846764397bef88765dc9ec7`

```dockerfile
```

-	Layers:
	-	`sha256:32150eec44b46b97de9a356fdf0dfceb2dc29bca0f146d174a958b701f13ad8d`  
		Last Modified: Sat, 12 Dec 2026 00:19:59 GMT  
		Size: 8.7 MB (8708169 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71b5e9d0dda1aa08348ecc053daec0c810e4e7cf5150bc663503d1a25d4f7dae`  
		Last Modified: Sat, 12 Dec 2026 00:19:59 GMT  
		Size: 20.7 KB (20679 bytes)  
		MIME: application/vnd.in-toto+json

### `jetty:12-jdk25-al2023-amazoncorretto` - linux; arm64 variant v8

```console
$ docker pull jetty@sha256:20a69c8280b54f273e49734ac3252b4d30e0f82de1281983b2e5d41794dc48f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **319.5 MB (319542191 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d7dd536cdcd716a1d1d39194bc5f7d2f16769c1fc2b52395c0b7bfda46c3c9d`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:48 GMT
ARG version=25.0.5.1.2-1
# Sat, 12 Dec 2026 00:11:48 GMT
ARG resource_version=25.0.5.1.2
# Sat, 12 Dec 2026 00:11:48 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:11:48 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:11:48 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Sat, 12 Dec 2026 00:20:31 GMT
ENV JETTY_VERSION=12.1.16
# Sat, 12 Dec 2026 00:20:31 GMT
ENV JETTY_HOME=/usr/local/jetty
# Sat, 12 Dec 2026 00:20:31 GMT
ENV JETTY_BASE=/var/lib/jetty
# Sat, 12 Dec 2026 00:20:31 GMT
ENV TMPDIR=/tmp/jetty
# Sat, 12 Dec 2026 00:20:31 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:20:31 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Sat, 12 Dec 2026 00:20:31 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Sat, 12 Dec 2026 00:20:31 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Sat, 12 Dec 2026 00:20:31 GMT
WORKDIR /var/lib/jetty
# Sat, 12 Dec 2026 00:20:31 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Sat, 12 Dec 2026 00:20:31 GMT
USER jetty
# Sat, 12 Dec 2026 00:20:31 GMT
EXPOSE map[8080/tcp:{}]
# Sat, 12 Dec 2026 00:20:31 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Sat, 12 Dec 2026 00:20:31 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d83a2a6e0f6f04ccabc121e0b24ed79f1a2dc33a134bb91cc3a856a698ee9ba`  
		Last Modified: Sat, 12 Dec 2026 00:12:17 GMT  
		Size: 187.5 MB (187535210 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c550abb686bc0a7c2106714b0fe69bca55c6280fbc9996822b841d9ce47e23d`  
		Last Modified: Sat, 12 Dec 2026 00:20:52 GMT  
		Size: 78.5 MB (78517311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e013f2cc249aeb825fd0e21a768b3d01e4d79da9eccf8bcb903cf6e68ba8de0e`  
		Last Modified: Sat, 12 Dec 2026 00:20:50 GMT  
		Size: 1.8 KB (1844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk25-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:cd8dc80f3bf8096fb1be360407903a50ff69532c1ad53842c1fb045ec405895d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 MB (8728101 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c26b4523643b395d1034f630bc35277612f49262db963589da1eef14c12a988b`

```dockerfile
```

-	Layers:
	-	`sha256:ea21a723e92f42774c50372453d6d66c1a666193d769ea349854f3fd864885d7`  
		Last Modified: Sat, 12 Dec 2026 00:20:50 GMT  
		Size: 8.7 MB (8707222 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d9f10af0dbeef8a3379a963410c51f86ccc4d8aa12a9cc08207cc5c34461123a`  
		Last Modified: Sat, 12 Dec 2026 00:20:50 GMT  
		Size: 20.9 KB (20879 bytes)  
		MIME: application/vnd.in-toto+json
