## `mysql:lts-oraclelinux9`

```console
$ docker pull mysql@sha256:b0007ee20ed1ad58819dda860ec0c5959bb649f2bcfaf5f772ba568a7b950afb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:lts-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:a3d176f8d194d58e7e71184b48a9a4b1ad879932322986c77cac5b72251caa11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.0 MB (262991063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f694d8831dfe69b0b30a680a84f4cb877769427417ef046edc5cba631bd1850`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:14 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:15 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:15 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:00 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:10:01 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:10:01 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:49 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:49 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:49 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8342df833b3b8c5d2471df6116d9e4f821e2b71053bcc53a43bc0624655e118e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eff44ee9b68f551b51441499251f389618f220a1649dcd3a2645ee26e0070836`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74b79743b55bbef66f793af7126bbc4b9b04f0c7cfd464fd33b1e7870690f9cc`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 6.2 MB (6183826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:905554a5915267b1db56fa2dba83bafa46d43d0ba08cacbcc0e6d85c0c1664ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dba51476b298ba5314fd9b22c93ba83bdfcecfe51f1711d5394a82271920c5e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae038bf7bfb2239b68269cf49ce836a75ddaebf62e87ca7fc2548dcf01ff236`  
		Last Modified: Mon, 07 Dec 2026 23:12:27 GMT  
		Size: 57.2 MB (57154363 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f65e4d9da147a13a3825bba296b56cc348d1ffaf469138d10b24b916942763da`  
		Last Modified: Mon, 07 Dec 2026 23:12:25 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00fad4012dd6bf17678df21edc434044c8f6ff2f0377c4b1c1820b22f7ec8f93`  
		Last Modified: Mon, 07 Dec 2026 23:12:29 GMT  
		Size: 158.9 MB (158908011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10f1f8d1f7b423012169070b715ef5fc73c3e8c1bc16c3b24b2c1b70d11c8eff`  
		Last Modified: Mon, 07 Dec 2026 23:12:26 GMT  
		Size: 5.2 KB (5228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:78fb91d7309f726157f1181ba2ee790f5fa826f0f779203e90a9744ee93f099b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16817581 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bea151f21b43d18395dd41e84ee118453c9af26be8daaf5eaf79d2630e7ee03`

```dockerfile
```

-	Layers:
	-	`sha256:3e3a3c42d4b35bd1bd2107415a86a134d7c20fce2e577f3117ee3dc45932c23e`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 16.8 MB (16782427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fa3d841473949d7916ec4db2590f0ac7b5fb2473b0cfc7203989caa84121160`  
		Last Modified: Mon, 07 Dec 2026 23:12:24 GMT  
		Size: 35.2 KB (35154 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:lts-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:e2807467e5349c3cd7eccca7fa38d6da9c87930eee285890672e8b48b88f971f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 MB (259388639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1055fd3dbe5cacb1384beb9912b89b1c79d626644546de1e208e1cc96b3c531a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:08:50 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:08:52 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:08:52 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:38 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_MAJOR=9.7
# Mon, 07 Dec 2026 23:09:39 GMT
ENV MYSQL_VERSION=9.7.4.1-1.el9
# Mon, 07 Dec 2026 23:09:39 GMT
RUN set -eu; 	{ 		echo '[mysql9.7-server-minimal]'; 		echo 'name=MySQL 9.7 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-9.7-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-9.7-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:32 GMT
ENV MYSQL_SHELL_VERSION=9.7.1-1.el9
# Mon, 07 Dec 2026 23:11:34 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:34 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:35 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:35 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:975bf8f2fc7d2fbc6dcef91571914a9ed57fefe9ad791bcf5d02b895d2f30621`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 884.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae335c0997306a2575798fa979df3d5ecddc3af013956c347908169d0c50eaff`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 737.5 KB (737525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93a0f8e709716375476cca2cc2b521d76860e4341b223a7fd9274fdd32b8b757`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 5.8 MB (5801126 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20ed69b39773065776a9c49b603aa794af08660af231db7a9b728b21230ea86f`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36d7c98436d844d041e59a964d4da01efc364eb755f970086d5f19337816488d`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:052eeea1c4d415d2266018adb8f67eb4491d985688caffb5ee41e611357c4fb9`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 57.2 MB (57168199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede8f9e93dc1f004f4c9d1e17d5ea3c9852d74393b21d01c4c29d9db3e912495`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc12f0b11944ab18b01c30b548fba3d3ae6ca8f42998b841d6d21f2a6ad20f83`  
		Last Modified: Mon, 07 Dec 2026 23:12:15 GMT  
		Size: 157.2 MB (157184894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bff6be00dfbeb52918463b9e2f6beea548f18208b82734ceef903d6d47df5bbd`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 5.2 KB (5227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:lts-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:1d4b7160d6ff50ba7b313693e24ffce968b484149db02ec56980de763debf5d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.8 MB (16816394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c79750dbf5c6b26dd08da84502a0a55c7c9fbc46cd92d69466ab30a434c912f3`

```dockerfile
```

-	Layers:
	-	`sha256:b47a73fce99801abd44816d6f5e978eba7d31ef6c63d59ab4720937e1f1788e6`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 16.8 MB (16780899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:394c47f03e1d30c1882ee6fd856b2f9ee882674975b7d8fe7d48013884bcc7e7`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 35.5 KB (35495 bytes)  
		MIME: application/vnd.in-toto+json
