Download [Eclipse 4.5.1](http://download.eclipse.org/eclipse/downloads/drops4/R-4.5.1-201509040015/)

Change directory to [ECLIPSE_WORKSPACE_PATH]

<pre>
#git clone git://git.eclipse.org/gitroot/tracecompass/org.eclipse.tracecompass.git
</pre>

Change directory to [TRACECOMPASS_REPO_PATH]

Optional, checkout tag as branch, sometimes master build fails

<pre>
git checkout -b b1.1.0 v1.1.0
</pre>

Do a clean install w/o test, we just need the plugins

<pre>
mvn clean install -Dmaven.test.skip=true
</pre>

![](https://raw.githubusercontent.com/rhchen/etrakr/master/wiki/images/home_01.jpg)

![](https://raw.githubusercontent.com/rhchen/etrakr.wiki/master/Build-From-Sources-images/01.gif)
