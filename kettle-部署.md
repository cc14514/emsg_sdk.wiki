下载
<pre>
# wget http://110.96.193.4:82/1Q2W3E4R5T6Y7U8I9O0P1Z2X3C4V5B/downloads.sourceforge.net/project/pentaho/Data%20Integration/5.1/pdi-ce-5.1.0.0-752.zip?r=http%3A%2F%2Fsourceforge.net%2Fprojects%2Fpentaho%2Ffiles%2FData%2520Integration%2F4.4.0-stable%2F&ts=1407216493&use_mirror=jaist 
</pre>

安装
<pre>
# unzip pdi-ce-5.1.0.0-752.zip -d /app
</pre>
设置环境变量
<pre>
# echo >> /etc/profile
# echo KETTLE_HOME=/app/data_integration >> /etc/profile
# source /etc/profile
</pre>

部署
拷贝文件到/app/kettle
<pre>
stat_session_sample.kjb
stat_session_sample.ktr
</pre>

创建文件～/.kettle/kettle.properties
内容如下：
<pre>
# 
# Here are a few examples of variables to set: 
#
# PRODUCTION_SERVER = hercules
# TEST_SERVER = zeus
# DEVELOPMENT_SERVER = thor
#
# Note: lines like these with a # in front of it are comments
#

mysql.db_emsg.host=113.11.194.146
mysql.db_emsg.port=3306
mysql.db_emsg.username=root
mysql.db_emsg.password=abc!@#
mysql.db_emsg.schema=db_emsg

emsg_server.url=http://192.168.1.11:4280
emsg.message.getTotalCount={"sn":"${sn}","service":"emsg_status","method":"get_total_count","params":{}}

</pre>

运行
<pre>
# nohup $KETTLE_HOME/kitchen.sh /file /app/kettle/stat_session_sample.kjb &
</pre>

