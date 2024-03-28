### Context
The following is a guide to manual installation of all Companion dependencies if a new web server is to be set up without using the Docker container. These steps have been followed for all existing Companion servers (companion.gla.ac.uk, companion-build.mvls.gla.ac.uk & companion-dev.mvls.gla.ac.uk).

#### *Set up companion user*

sudo useradd companion

<table>
<colgroup>
<col style="width: 71%" />
<col style="width: 28%" />
</colgroup>
<thead>
<tr class="header">
<th>sudo passwd companion</th>
<th>XXXXX</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

sudo mkhomedir\_helper companion

<table>
<colgroup>
<col style="width: 38%" />
<col style="width: 12%" />
<col style="width: 49%" />
</colgroup>
<thead>
<tr class="header">
<th>chsh -s /bin/bash companion</th>
<th> </th>
<th># Change default shell to bash from dash.</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

sudo usermod -aG sudo companion

 

#### *Install git*

sudo apt install git

git config --global user.name "sii-companion"

git config --global user.email "sii-companion@glasgow.ac.uk"

 

#### *Cloning companion source code*

su companion

git clone <https://github.com/iii-companion/companion.git> annot-nf

sudo -s

mkdir /www

mkdir /www/companion

chown companion:companion /www/companion/

exit

cd /www/companion/

git clone <https://github.com/iii-companion/annot-web.git>

 

#### *Install Java*

sudo apt-get install openjdk-8-jre

 

#### *Install Nextflow*

sudo apt install curl

cd /home/companion

curl -fsSL get.nextflow.io | bash

 

#### *Install gffread*

sudo apt install gffread

 

#### *Install Ruby and Rails*

sudo apt install nodejs

sudo apt install libssl-dev libreadline-dev zlib1g-dev autoconf bison build-essential libyaml-dev libreadline-dev libncurses5-dev libffi-dev libgdbm-dev

curl -fsSL <https://github.com/rbenv/rbenv-installer/raw/HEAD/bin/rbenv-installer> | bash

echo 'export PATH="$HOME/.rbenv/bin:$PATH"' &gt;&gt; ~/.bashrc

echo 'eval "$(rbenv init -)"' &gt;&gt; ~/.bashrc

source ~/.bashrc

git clone <https://github.com/rbenv/ruby-build.git>

PREFIX=/usr/local sudo ./ruby-build/install.sh

rbenv install 2.7.5

rbenv global 2.7.5

echo "gem: --no-document" &gt; ~/.gemrc

gem install bundler

cd /www/companion/annot-web

<table>
<colgroup>
<col style="width: 84%" />
<col style="width: 2%" />
<col style="width: 13%" />
</colgroup>
<thead>
<tr class="header">
<th>sudo apt-get install -y sqlite3 libsqlite3-dev</th>
<th> </th>
<th># Install dependencies for sqlite3 gem</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>bundle install</td>
<td> </td>
<td># Will probably see some dependency errors due to bundler version</td>
</tr>
<tr class="even">
<td>gem install bundler:1.13.6</td>
<td> </td>
<td> </td>
</tr>
<tr class="odd">
<td>bundle _1.13.6_ install</td>
<td> </td>
<td> </td>
</tr>
</tbody>
</table>

 

#### *Install genometools*

cd ~

wget https://github.com/genometools/genometools/archive/refs/tags/v1.6.3.tar.gz genometools-1.6.3.tar.gz

tar xzf v1.6.3.tar.gz

cd genometools-1.6.3/

make cairo=no

sudo make prefix=/usr cairo=no install

cd ..

rm -f v1.6.3.tar.gz

 

#### *Set up Companion configs*

cd /www/companion/annot-web/config

cp application.example application.yml

cp companion.example companion.yml

scp companion@companion.gla.ac.uk:/www/companion/annot-web/config/initializers/mailer.rb initializers/

sed -i 's/companion.gla.ac.uk/<NEW_SERVER_HOSTNAME>/g' initializers/mailer.rb

scp companion@companion.gla.ac.uk:/www/companion/annot-web/config/secrets.yml .

 

#### *Install redis-server*

sudo apt install redis-server

<table>
<colgroup>
<col style="width: 65%" />
<col style="width: 34%" />
</colgroup>
<thead>
<tr class="header">
<th>sudo nano /etc/systemd/system/redis.service</th>
<th>and add the following …</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

 

> \[Unit\]
>
> Description=Redis
>
> After=syslog.target
>
>  
>
> \[Service\]
>
> ExecStart=/usr/local/bin/redis-server /etc/redis/redis.conf
>
> RestartSec=5s
>
> Restart=on-success
>
> Type=notify
>
>  
>
> \[Install\]
>
> WantedBy=multi-user.target

 

 

*From &lt;<https://gist.github.com/mkocikowski/aeca878d58d313e902bb>&gt;*

 

<table>
<colgroup>
<col style="width: 36%" />
<col style="width: 63%" />
</colgroup>
<thead>
<tr class="header">
<th>sudo nano /etc/redis/redis.conf</th>
<th>find "supervised" line and make sure this is set to following…</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

> supervised systemd

sudo systemctl enable /etc/systemd/system/redis.service

sudo systemctl start redis.service

 

#### *Install ImageMagick (dependency of simple\_captcha)*

\# install delegates

sudo apt-get install -y libfreetype6-dev

 

sudo apt-get install -y libjpeg62-dev

sudo apt-get install -y libtiff-dev

sudo apt-get install -y libpng-dev

 

*From &lt;<https://gist.github.com/nickferrando/fb0a44d707c8c3efd92dedd0f79d2911>&gt;*

 

cd ~

git clone <https://github.com/ImageMagick/ImageMagick6.git> ImageMagick-6.9.12

cd ImageMagick-6.9.12

./configure --disable-shared

make

sudo make install

sudo ldconfig /usr/local/lib

 

*From &lt;<https://legacy.imagemagick.org/script/install-source.php>&gt;*

 

sudo apt-get install -y imagemagick

 

*From &lt;<https://stackoverflow.com/questions/14833479/i-get-this-error-while-running-convert-sh-convert-command-not-found>&gt;*

 

 

 

 

#### *Install Companion dependencies*

sudo -s

apt-get install build-essential hmmer lua5.1 ncbi-blast+ blast2 snap \\

unzip mummer infernal exonerate mafft fasttree \\

circos libsvg-perl libgd-svg-perl python-setuptools \\

libc6-i386 lib32stdc++6 lib32gcc1 netcat genometools \\

last-align libboost-iostreams-dev libgslcblas0 libgsl-dev \\

libcolamd2 liblpsolve55-dev libstdc++6 aragorn tantan \\

libstorable-perl libbio-perl-perl libsqlite3-dev \\

--yes

ln -fs /usr/bin/fasttree /usr/bin/FastTree

ln -s /usr/lib/snap/snap /usr/local/bin/snap

apt-get install augustus --yes

 

*From &lt;<https://github.com/iii-companion/companion/blob/master/Dockerfile>&gt;*



#### *Install MCL*
 
wget <http://www.micans.org/mcl/src/mcl-latest.tar.gz>

tar -xf mcl-latest.tar.gz

cd mcl-\*

./configure

make

sudo make install

cd ..

rm -rf mcl\*
 

#### Get go.obo

wget <http://geneontology.org/ontology/go.obo>

 

#### get Pfam pHMMs

wget <http://ftp.ebi.ac.uk/pub/databases/Pfam/current_release/Pfam-A.hmm.gz>

gunzip Pfam-A.hmm.gz

hmmpress Pfam-A.hmm

rm -f Pfam-A.hmm

 

#### *Install Augustus*

sudo apt-get install libboost-all-dev

*From &lt;<https://stackoverflow.com/questions/7021371/boost-lib-appears-to-be-missing-hpp-files>&gt;*

 

apt-get install libmysql++-dev

apt-get install libgsl-dev

apt-get install liblpsolve55-dev

apt-get install libbamtools-dev

apt-get install samtools libhts-dev

*From &lt;<https://github.com/Gaius-Augustus/Augustus/blob/master/docs/INSTALL.md>&gt;*

 

git clone <https://github.com/Gaius-Augustus/Augustus.git>

cd Augustus

git fetch --all --tags

git checkout tags/v3.4.0 -b v3.4.0

make

sudo make install

 

#### *Install mysql*

sudo apt-get install mysql-server mysql-client libmysqlclient-dev

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 71%" />
</colgroup>
<thead>
<tr class="header">
<th>sudo mysql</th>
<th><p>ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password by 'XXXXX';</p>
<p> </p>
<p><em>From &lt;<a href="https://stackoverflow.com/questions/72103302/mysql-installation-on-ubuntu-20-04-error-when-using-mysql-secure-installation">https://stackoverflow.com/questions/72103302/mysql-installation-on-ubuntu-20-04-error-when-using-mysql-secure-installation</a>&gt;</em></p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>sudo mysql_secure_installation</td>
<td>n, y, y, y, y</td>
</tr>
<tr class="even">
<td>mysql -u root -p</td>
<td><p>CREATE USER IF NOT EXISTS 'companion'@'localhost' IDENTIFIED BY 'XXXXX';</p>
<p>CREATE USER IF NOT EXISTS 'companion'@'%' IDENTIFIED BY 'XXXXX';</p>
<p>GRANT ALL PRIVILEGES ON *.* TO 'companion'@'localhost';</p>
<p>FLUSH PRIVILEGES;</p>
<p>\q</p></td>
</tr>
</tbody>
</table>

 

*From &lt;<https://gorails.com/deploy/ubuntu/20.04#nginx>&gt;*

 

sudo -s

echo -e "\n\[mysqld\]\nlocal-infile = 1\n\n\[mysql\]\nlocal-infile = 1\nbind-address = 127.0.0.1" &gt;&gt; /etc/mysql/my.cnf

 

 

#### *Set up rails db*

cd /www/companion/annot-web/

RAILS\_ENV=production bundle exec rake load\_references

RAILS\_ENV=production bundle exec rake create\_admin\[adminuser1,admin@sanger.ac.uk,secretpassword\]

 

 

#### *Setup NGINX with Passenger*

sudo apt install nginx

sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 561F9B9CAC40B2F7

sudo sh -c 'echo deb <https://oss-binaries.phusionpassenger.com/apt/passenger> focal main &gt; /etc/apt/sources.list.d/passenger.list'

sudo apt-get update

sudo apt-get install -y nginx-extras libnginx-mod-http-passenger

if \[ ! -f /etc/nginx/modules-enabled/50-mod-http-passenger.conf \]; then sudo ln -s /usr/share/nginx/modules-available/mod-http-passenger.load /etc/nginx/modules-enabled/50-mod-http-passenger.conf ; fi

sudo ls /etc/nginx/conf.d/mod-http-passenger.conf

 

<table>
<colgroup>
<col style="width: 47%" />
<col style="width: 52%" />
</colgroup>
<thead>
<tr class="header">
<th>sudo nano /etc/nginx/conf.d/mod-http-passenger.conf</th>
<th>passenger_ruby /home/companion/.rbenv/shims/ruby;</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

 

*From &lt;<https://gorails.com/deploy/ubuntu/20.04#nginx>&gt;*

 

<table>
<colgroup>
<col style="width: 51%" />
<col style="width: 48%" />
</colgroup>
<thead>
<tr class="header">
<th>sudo nano /etc/nginx/sites-available/companion</th>
<th><p>server {</p>
<p>listen 80;</p>
<p>listen [::]:80;</p>
<p> </p>
<p>server_name companion-build.mvls.gla.ac.uk;</p>
<p>root /www/companion/annot-web/public;</p>
<p> </p>
<p>passenger_enabled on;</p>
<p>passenger_app_env production;</p>
<p> </p>
<p># Allow uploads up to 100MB in size</p>
<p>client_max_body_size 100m;</p>
<p> </p>
<p>location ~ ^/(assets|packs) {</p>
<p>expires max;</p>
<p>gzip_static on;</p>
<p>}</p>
<p>}</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

cd /etc/nginx/sites-enabled

sudo ln -s /etc/nginx/sites-available/companion

sudo systemctl restart nginx

 

 

#### *Serve static files*

RAILS\_ENV=production bundle exec rake assets:precompile

 

#### *Create sidekiq systemd*

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 71%" />
</colgroup>
<thead>
<tr class="header">
<th>sudo nano /etc/systemd/system/sidekiq.service</th>
<th>paste <a href="https://raw.githubusercontent.com/mperham/sidekiq/main/examples/systemd/sidekiq.service">https://raw.githubusercontent.com/mperham/sidekiq/main/examples/systemd/sidekiq.service</a></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td> </td>
<td>After=syslog.target network.target redis-server.service</td>
</tr>
<tr class="even">
<td> </td>
<td>WorkingDirectory=/www/companion/annot-web</td>
</tr>
<tr class="odd">
<td> </td>
<td>ExecStart=/bin/bash -lc 'exec /home/companion/.rbenv/shims/bundle exec sidekiq -e production'</td>
</tr>
<tr class="even">
<td> </td>
<td># ExecStart=/home/deploy/.rvm/bin/rvm in /opt/myapp/current do bundle exec sidekiq -e production</td>
</tr>
<tr class="odd">
<td> </td>
<td><p>User=companion</p>
<p>Group=companion</p>
<p>UMask=0002</p></td>
</tr>
</tbody>
</table>

sudo systemctl enable sidekiq

sudo systemctl start sidekiq

 

#### *Install Liftoff*

\# install python <https://linuxize.com/post/how-to-install-python-3-9-on-ubuntu-20-04/>

sudo apt install software-properties-common

sudo add-apt-repository ppa:deadsnakes/ppa

sudo apt install python3.9 python3.9-dev

 

\# install minimap2

curl -L <https://github.com/lh3/minimap2/releases/download/v2.17/minimap2-2.17_x64-linux.tar.bz2> | tar -jxvf -

./minimap2-2.17\_x64-linux/minimap2

sudo cp minimap2-2.17\_x64-linux/minimap2 /usr/local/bin/

 

cd ~

git clone <https://github.com/agshumate/Liftoff> liftoff

cd liftoff

sudo python3.9 setup.py install

 

 

#### *Install Braker*

[Gaius-Augustus/BRAKER: BRAKER is a pipeline for fully automated prediction of protein coding gene structures with GeneMark-ES/ET and AUGUSTUS in novel eukaryotic genomes (github.com)](https://github.com/Gaius-Augustus/BRAKER/#installation=)

\## Perl pipeline dependencies

sudo -s

apt-get -y install cpanminus

cpanm [File::Spec::Functions](File://:Spec::Functions)

cpanm Hash::Merge

cpanm List::Util

cpanm MCE::Mutex

cpanm Module::Load::Conditional

cpanm Parallel::ForkManager

cpanm POSIX

cpanm Scalar::Util::Numeric

cpanm YAML

cpanm Math::Utils

cpanm [File::HomeDir](File://:HomeDir)

cpanm threads

 

\## BRAKER components

su companion

cd ~

git clone <https://github.com/Gaius-Augustus/BRAKER.git>

cd BRAKER/scripts

<table>
<colgroup>
<col style="width: 29%" />
<col style="width: 70%" />
</colgroup>
<thead>
<tr class="header">
<th>ls -l *.pl *.py</th>
<th>check that 'x' is present for all scripts</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

echo "# BRAKER" &gt;&gt; ~/.bashrc

echo "export PATH=/home/companion/BRAKER/scripts/:\\PATH" &gt;&gt; ~/.bashrc

 

\## Bioinformatics software dependencies

\# GeneMark-ETP

cd ~

wget <http://topaz.gatech.edu/GeneMark/etp.for_braker.tar.gz>

tar -xzvf etp.for\_braker.tar.gz

echo "export GENEMARK\_PATH=/home/companion/etp.for\_braker/bin/gmes" &gt;&gt; ~/.bashrc

rm etp.for\_braker.tar.gz

<table>
<colgroup>
<col style="width: 63%" />
<col style="width: 36%" />
</colgroup>
<thead>
<tr class="header">
<th>etp.for\_braker/bin/gmes/check_install.bash</th>
<th>check all installed ok</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

 

\# Augustus

echo "export AUGUSTUS\_CONFIG\_PATH=/home/companion/Augustus/config/" &gt;&gt; ~/.bashrc

echo "export PATH=/home/companion/Augustus/bin/:/home/companion/Augustus/scripts/:\\PATH" &gt;&gt; ~/.bashrc

 

\# Python3

echo "export PYTHON3\_PATH=/usr/bin/" &gt;&gt; ~/.bashrc

 

\# Bamtools

sudo apt install cmake

git clone <https://github.com/pezmaster31/bamtools.git>

cd bamtools

mkdir build

cd build

cmake ..

make

echo "export BAMTOOLS\_PATH=/home/companion/bamtools/build/src/" &gt;&gt; ~/.bashrc

cd ~

 

\# DIAMOND

wget <http://github.com/bbuchfink/diamond/releases/download/v0.9.24/diamond-linux64.tar.gz>

tar xzf diamond-linux64.tar.gz

echo "export DIAMOND\_PATH=/home/companion/" &gt;&gt; ~/.bashrc

rm diamond-linux64.tar.gz

 

\# ProtHint

git clone <https://github.com/gatech-genemark/ProtHint.git>

echo "export PROTHINT\_PATH=/home/companion/ProtHint/bin" &gt;&gt; ~/.bashrc

 

\# Biopython

sudo apt-get install python3-pip

sudo pip3 install biopython

 

\# cdbfasta

sudo apt-get install cdbfasta

 

\# GenomeThreader

wget <https://genomethreader.org/distributions/gth-1.7.3-Linux_x86_64-64bit.tar.gz>

tar xzf gth-1.7.3-Linux\_x86\_64-64bit.tar.gz

echo "export PATH=/home/companion/gth-1.7.3-Linux\_x86\_64-64bit/bin/:\\PATH" &gt;&gt; ~/.bashrc

echo "export BSSMDIR=/home/companion/gth-1.7.3-Linux\_x86\_64-64bit/bin/bssm" &gt;&gt; ~/.bashrc

echo "export GTHDATADIR=/home/companion/gth-1.7.3-Linux\_x86\_64-64bit/bin/gthdata" &gt;&gt; ~/.bashrc

echo "export ALIGNMENT\_TOOL\_PATH=/home/companion/gth-1.7.3-Linux\_x86\_64-64bit/bin/" &gt;&gt; ~/.bashrc

rm gth-1.7.3-Linux\_x86\_64-64bit.tar.gz



\# TSEBRA

cd ~

git clone https://github.com/Gaius-Augustus/TSEBRA

echo "export TSEBRA\_PATH=/home/companion/TSEBRA/bin" &gt;&gt; ~/.bashrc
 


#### *Install nucmer v4*

cd ~

wget <https://github.com/mummer4/mummer/releases/download/v4.0.0rc1/mummer-4.0.0rc1.tar.gz>

tar xzf mummer-4.0.0rc1.tar.gz

cd mummer-4.0.0rc1/

./configure --prefix=/usr

make

sudo make install

cd ..

rm mummer-4.0.0rc1.tar.gz

 

#### *Install prinseq-lite*

cd ~

wget <https://sourceforge.net/projects/prinseq/files/standalone/prinseq-lite-0.20.4.tar.gz>

tar xzf prinseq-lite-0.20.4.tar.gz

cd prinseq-lite-0.20.4

chmod +x prinseq-lite.pl

sudo cp prinseq-lite.pl /usr/local/bin/

cd ..

rm -rf prinseq-lite\*

 

#### *Install sendmail*

sudo apt install sendmail

 

#### *Install tabix for bgzip*

sudo apt install tabix

 

#### *Install OrthoFinder*

cd ~

wget <https://github.com/davidemms/OrthoFinder/releases/download/2.5.4/OrthoFinder_source.tar.gz>

tar xzf OrthoFinder\_source.tar.gz

cd OrthoFinder\_source

chmod +x orthofinder.py

sudo pip3 install scipy

 

#### *Schedule weekly expire\_old task*

cd /www/companion/annot-web

bundle exec whenever --update-crontab

 

#### *Install wkhtmltopdf for IMGKit*

sudo apt install wkhtmltopdf

wget <https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6-1/wkhtmltox_0.12.6-1.focal_amd64.deb>

sudo dpkg -i wkhtmltox\_0.12.6-1.focal\_amd64.deb

 

#### *Deploy with capistrano??*

[Deploy Ruby On Rails to Ubuntu 20.04 Focal Fossa (2022 Update) | GoRails](https://gorails.com/deploy/ubuntu/20.04#capistrano)
