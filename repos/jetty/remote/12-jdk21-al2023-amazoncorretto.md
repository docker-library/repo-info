## `jetty:12-jdk21-al2023-amazoncorretto`

```console
$ docker pull jetty@sha256:0deb7ed4891ddcbb5fdfc026778edc828324ea9af3a171a1821737a2457da3a9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `jetty:12-jdk21-al2023-amazoncorretto` - linux; amd64

```console
$ docker pull jetty@sha256:19733c0a112e89553b2aeb57511cfb1c1b17acf6bda13c20f5fdab08ae734d00
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **303.9 MB (303870837 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b6d6cbf2af70227fc2b46b8e7c36bd2e2a1f6a36daed53ed712a212fdc9f921`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:09 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 03:11:09 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 03:11:09 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:09 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:09 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Fri, 04 Dec 2026 04:10:33 GMT
ENV JETTY_VERSION=12.1.15
# Fri, 04 Dec 2026 04:10:33 GMT
ENV JETTY_HOME=/usr/local/jetty
# Fri, 04 Dec 2026 04:10:33 GMT
ENV JETTY_BASE=/var/lib/jetty
# Fri, 04 Dec 2026 04:10:33 GMT
ENV TMPDIR=/tmp/jetty
# Fri, 04 Dec 2026 04:10:33 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 04:10:33 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.15/jetty-home-12.1.15.tar.gz
# Fri, 04 Dec 2026 04:10:33 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Fri, 04 Dec 2026 04:10:33 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Fri, 04 Dec 2026 04:10:33 GMT
WORKDIR /var/lib/jetty
# Fri, 04 Dec 2026 04:10:34 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Fri, 04 Dec 2026 04:10:34 GMT
USER jetty
# Fri, 04 Dec 2026 04:10:34 GMT
EXPOSE map[8080/tcp:{}]
# Fri, 04 Dec 2026 04:10:34 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 04 Dec 2026 04:10:34 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:254fc51d3d43860ba0fe18a6093ce8652c8c86f1cbce8b5d97ce644ec33451c6`  
		Last Modified: Fri, 04 Dec 2026 03:11:30 GMT  
		Size: 170.7 MB (170740362 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:354226516b0bfd9653a2ae587614d843b98ca401657146ea79eea99ed74e1c61`  
		Last Modified: Fri, 04 Dec 2026 04:10:52 GMT  
		Size: 78.6 MB (78562765 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6184c34d35a4f7fb405a8e5fe5d959b0bdee02df769d9a231a37e5e51ed5e251`  
		Last Modified: Fri, 04 Dec 2026 04:10:50 GMT  
		Size: 1.8 KB (1844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk21-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:8d4a75763e9fb4407d60c0a0eac4b4e4645c0056557e3a0686591cb827f9d6cd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 MB (8719854 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:239840683e0766ee60fe606a0081975cd52cab800b530dccb6f1b092688320a6`

```dockerfile
```

-	Layers:
	-	`sha256:6d7a6d54ec44a1a17522dfffe503127b2d387498ca5de80eb04789c7ba935dee`  
		Last Modified: Fri, 04 Dec 2026 04:10:50 GMT  
		Size: 8.7 MB (8701153 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:98c218e23010d0164de22cb95bcdb70bd8dc3b25a177f7875348c94e63dbacfc`  
		Last Modified: Fri, 04 Dec 2026 04:10:50 GMT  
		Size: 18.7 KB (18701 bytes)  
		MIME: application/vnd.in-toto+json

### `jetty:12-jdk21-al2023-amazoncorretto` - linux; arm64 variant v8

```console
$ docker pull jetty@sha256:99c167667cb1b41c8052dd62638479f3f7e44c073ed879ace7e24e4ebff3b897
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.0 MB (300978245 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c898313013fa5d4ae307581e541f1953554093a1898352bc64c0a8bf60009da1`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:15 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 03:11:15 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 03:11:15 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:15 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:15 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:15 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Fri, 04 Dec 2026 04:11:07 GMT
ENV JETTY_VERSION=12.1.15
# Fri, 04 Dec 2026 04:11:07 GMT
ENV JETTY_HOME=/usr/local/jetty
# Fri, 04 Dec 2026 04:11:07 GMT
ENV JETTY_BASE=/var/lib/jetty
# Fri, 04 Dec 2026 04:11:07 GMT
ENV TMPDIR=/tmp/jetty
# Fri, 04 Dec 2026 04:11:07 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 04:11:07 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.15/jetty-home-12.1.15.tar.gz
# Fri, 04 Dec 2026 04:11:07 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Fri, 04 Dec 2026 04:11:07 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Fri, 04 Dec 2026 04:11:07 GMT
WORKDIR /var/lib/jetty
# Fri, 04 Dec 2026 04:11:07 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Fri, 04 Dec 2026 04:11:07 GMT
USER jetty
# Fri, 04 Dec 2026 04:11:07 GMT
EXPOSE map[8080/tcp:{}]
# Fri, 04 Dec 2026 04:11:07 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 04 Dec 2026 04:11:07 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:804fe1afe7dc591db4c9944817b35386a299c7f38cf7d7f9b4d4222de5a8d84b`  
		Last Modified: Fri, 04 Dec 2026 03:11:38 GMT  
		Size: 169.0 MB (169031789 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e858f421cbd4bd9144468b8e438034b62916e21d797bf96cfd3fba7ad61899c5`  
		Last Modified: Fri, 04 Dec 2026 04:11:29 GMT  
		Size: 78.5 MB (78495210 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12850f9f9d3d78bfb9ea2fd4741fd2f60a153d551586373d3859c1557e76dcd9`  
		Last Modified: Fri, 04 Dec 2026 04:11:27 GMT  
		Size: 1.8 KB (1845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk21-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:50863aae41c24a56f3d937d1e5dad474e9f18f003f758feebaba0eb47e2fb94c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 MB (8718952 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a5a8bc037ed1d4f9b48bf4378e21c6f58bc0861371089c0315f80ca60d7b5d4`

```dockerfile
```

-	Layers:
	-	`sha256:f5ef8c4b924c10a73278477e00514b27e29dca141388e32a77537b0f917f9826`  
		Last Modified: Fri, 04 Dec 2026 04:11:27 GMT  
		Size: 8.7 MB (8700123 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0170b9fb802208c331eb365c3c4e9eda8bfdc26495d48bb305db7fc6a9a97831`  
		Last Modified: Fri, 04 Dec 2026 04:11:26 GMT  
		Size: 18.8 KB (18829 bytes)  
		MIME: application/vnd.in-toto+json
