Welcome to the onepay wiki!

install tutrial aws ec2 amazon linux

lamp enviromnt complete!


//phalcon install
sudo yum install php56-devel pcre-devel gcc make git 

git clone git://github.com/phalcon/cphalcon.git 

cd cphalcon/build 

sudo ./install 

sudo vim /etc/php.d/phalcon.ini 
extension=phalcon.so 

//apache restart
sudo apachectl restart

//phalcon devtool install
git clone git://github.com/phalcon/phalcon-devtools.git

sudo mv phalcon-devtools /usr/local/src

cd /usr/local/src/phalcon-devtools

. ./phalcon.sh 

export PTOOLSPATH=/usr/local/src/phalcon-devtools/

export PATH=$PATH:/usr/local/src/phalcon-devtools

//create pro 
cd /var/www/

phalcon project onepay simple

//cache permission change
chmod -R 777 onepay/cache



very rough introduction! please contact me!

mail : kodai.masuda@gmail.com