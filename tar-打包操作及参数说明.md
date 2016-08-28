##tar 打包操作及参数说明

###参数说明

**重要参数**

* z 启动GZIP压缩，结尾最好以.gz 结尾 
* c 建立新的备份文件
* x 解包存档
* v 显示整个打包/解包过程
* f 接文件名指定档案文件
* t list 列表包内的文件
* C 指定解压目录
* --exclude 排除某个文件
* p 保留原来的权限
* r 添加文件到已经存在的压缩文件 只对tar文件有效
* N 将比指定日期新的文件添加到档案文件
* u 更新压缩包中的某个文件

###打包操作###

* 打包test目录所有文件并带权限

<pre>
	tar -zcvpf /tmp/test.tar.gz test
</pre>

* 查看/tmp//tmp/etc.tar.gz里的文件列表

<pre>
	tar -ztvf /tmp/test.tar.gz
</pre>

* 将/tmp/test.tar.gz解压到指定目录

<pre>
	tar zxvf test.tar.gz -C /opt
</pre>

* 将test目录打包但test/service文件不打包

<pre>
	tar --exclude test/service -zcvf /tmp/test.tar.gz test/*
</pre>

* 只将test.tar.gz包中的service 文件解压

<pre>
	tar -zxvf test.tar.gz test/service
</pre>

* 只将 /tmp下 2016-08-26之后的文件打包

<pre>
	tar -N '2016-08-26' -zcvf tmp.tar.gz tmp
</pre>

* 将 *.txt 文件添加到 log.tar包中 (追加只适合tar带z参数压缩的无法追加)

<pre>
	tar -rf log.tar *.txt
</pre>