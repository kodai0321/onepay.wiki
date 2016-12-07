Welcome to the onepay wiki!<br>

install tutrial aws ec2 amazon linux<br>

lamp enviromnt complete!<br>

//phalcon install<br>
sudo yum install php56-devel pcre-devel gcc make git <br>
git clone git://github.com/phalcon/cphalcon.git <br>
cd cphalcon/build <br>
sudo ./install <br>
sudo vim /etc/php.d/phalcon.ini <br>
````extension=phalcon.so ````<br>

//apache restart<br>
sudo apachectl restart<br>

//phalcon devtool install<br>
git clone git://github.com/phalcon/phalcon-devtools.git<br>
sudo mv phalcon-devtools /usr/local/src<br>
cd /usr/local/src/phalcon-devtools<br>
. ./phalcon.sh <br>
export PTOOLSPATH=/usr/local/src/phalcon-devtools/<br>
export PATH=$PATH:/usr/local/src/phalcon-devtools<br>

//create pro <br>
cd /var/www/<br>
phalcon project onepay simple<br>

//cache permission change<br>
chmod -R 777 onepay/cache<br>



very rough introduction! please contact me!<br>

mail : kodai.masuda@gmail.com<br>